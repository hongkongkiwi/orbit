# Sync Protocol Optimizations Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

Production-grade sync protocol with single-flight transitions, heartbeats, backpressure handling, and query journals.

## Overview

The sync protocol optimizations ensure efficient, reliable real-time updates between server and clients with minimal latency and resource usage.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Sync Protocol Optimizations                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Client                              Server                                 │
│   ──────                              ──────                                 │
│                                                                              │
│   ┌──────────────┐                    ┌──────────────┐                      │
│   │  WebSocket   │◄───── Heartbeat ──▶│ Sync Worker  │                      │
│   │   Manager    │   (every 15s)      │              │                      │
│   │              │                    │ - Transitions│                      │
│   │ - Reconnect  │◄──── Transitions ─▶│ - Single-flt │                      │
│   │ - Backoff    │    (compressed)    │ - Backpress  │                      │
│   └──────────────┘                    └──────────────┘                      │
│          │                                   │                               │
│          ▼                                   ▼                               │
│   ┌──────────────┐                    ┌──────────────┐                      │
│   │ Query Journal│                    │ Subscription │                      │
│   │              │                    │ Registry     │                      │
│   │ - End cursor │                    │              │                      │
│   │ - Gapless    │                    │ - Query hash │                      │
│   │   pagination │                    │ - Args hash  │                      │
│   └──────────────┘                    └──────────────┘                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Single-Flight Transitions

### Problem

When multiple database changes occur rapidly, the server might queue many transitions, causing:
- Client lag
- Memory pressure
- Unnecessary network traffic

### Solution

Single-flight transitions skip intermediate states when the client is backlogged.

```rust
/// Sync worker configuration
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct SyncWorkerConfig {
    /// Heartbeat interval
    pub heartbeat_interval: Duration,
    /// Transition buffer size
    pub transition_buffer_size: usize,
    /// Skip threshold (transitions in buffer)
    pub skip_threshold: usize,
    /// Max transition size before chunking
    pub max_transition_size: usize,
}

impl Default for SyncWorkerConfig {
    fn default() -> Self {
        Self {
            heartbeat_interval: Duration::from_secs(15),
            transition_buffer_size: 1000,
            skip_threshold: 100,
            max_transition_size: 1024 * 1024, // 1MB
        }
    }
}

/// Single-flight transition sender
pub struct SingleFlightSender {
    /// Client connection
    client: Arc<dyn SyncClient>,
    /// Transition buffer
    buffer: ArrayQueue<Transition>,
    /// Transition counter for skip detection
    pending_count: AtomicUsize,
    /// Config
    config: SyncWorkerConfig,
}

impl SingleFlightSender {
    pub fn new(client: Arc<dyn SyncClient>, config: SyncWorkerConfig) -> Self {
        Self {
            client,
            buffer: ArrayQueue::new(config.transition_buffer_size),
            pending_count: AtomicUsize::new(0),
            config,
        }
    }

    /// Send or buffer a transition
    pub async fn send_transition(&self, transition: Transition) -> Result<(), SyncError> {
        let pending = self.pending_count.load(Ordering::SeqCst);

        // Check if client is backlogged
        if pending >= self.config.skip_threshold {
            // Skip this transition - client will get full state on reconnect
            tracing::debug!(
                "Skipping transition {} - client backlogged ({} pending)",
                transition.id,
                pending
            );
            return Ok(());
        }

        // Try to send immediately
        match self.client.send(transition.clone()).await {
            Ok(()) => {
                self.pending_count.fetch_add(1, Ordering::SeqCst);
                Ok(())
            }
            Err(SyncError::WouldBlock) => {
                // Client busy, buffer it
                if let Err(_) = self.buffer.push(transition) {
                    // Buffer full, skip
                    tracing::warn!("Transition buffer full, skipping");
                }
                Ok(())
            }
            Err(e) => Err(e),
        }
    }

    /// Process buffered transitions
    pub async fn flush_buffer(&self) -> Result<usize, SyncError> {
        let mut sent = 0;

        while let Some(transition) = self.buffer.pop() {
            // Check size and chunk if needed
            let size = transition.estimated_size();

            if size > self.config.max_transition_size {
                // Send as chunks
                self.send_chunked(transition).await?;
            } else {
                self.client.send(transition).await?;
            }

            sent += 1;
            self.pending_count.fetch_add(1, Ordering::SeqCst);
        }

        Ok(sent)
    }

    /// Send large transition in chunks
    async fn send_chunked(&self, transition: Transition) -> Result<(), SyncError> {
        let chunks = transition.chunk(self.config.max_transition_size);

        for (i, chunk) in chunks.iter().enumerate() {
            let chunk_msg = TransitionChunk {
                transition_id: transition.id.clone(),
                chunk_index: i,
                total_chunks: chunks.len(),
                data: chunk.clone(),
            };

            self.client.send_chunk(chunk_msg).await?;
        }

        Ok(())
    }

    /// Acknowledge received transition
    pub fn ack_transition(&self, transition_id: &str) {
        self.pending_count.fetch_sub(1, Ordering::SeqCst);
    }
}

/// Transition message
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Transition {
    /// Unique transition ID
    pub id: String,
    /// Version range covered
    pub start_version: u64,
    pub end_version: u64,
    /// Timestamp
    pub timestamp: DateTime<Utc>,
    /// Query result updates
    pub updates: Vec<QueryUpdate>,
}

impl Transition {
    /// Estimate serialized size
    pub fn estimated_size(&self) -> usize {
        // Approximation based on JSON encoding
        serde_json::to_vec(self)
            .map(|v| v.len())
            .unwrap_or(0)
    }

    /// Split into chunks
    pub fn chunk(&self, max_size: usize) -> Vec<Vec<u8>> {
        let data = serde_json::to_vec(self).unwrap_or_default();

        data.chunks(max_size)
            .map(|c| c.to_vec())
            .collect()
    }
}

/// Chunked transition message
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct TransitionChunk {
    pub transition_id: String,
    pub chunk_index: usize,
    pub total_chunks: usize,
    pub data: Vec<u8>,
}
```

## Heartbeat Mechanism

```rust
/// Heartbeat manager
pub struct HeartbeatManager {
    /// Last activity timestamp
    last_activity: Arc<RwLock<Instant>>,
    /// Heartbeat interval
    interval: Duration,
    /// Timeout threshold (3x interval)
    timeout: Duration,
}

impl HeartbeatManager {
    pub fn new(interval: Duration) -> Self {
        Self {
            last_activity: Arc::new(RwLock::new(Instant::now())),
            interval,
            timeout: interval * 3,
        }
    }

    /// Update activity timestamp
    pub fn activity(&self) {
        if let Ok(mut last) = self.last_activity.write() {
            *last = Instant::now();
        }
    }

    /// Check if connection is alive
    pub fn is_alive(&self) -> bool {
        self.last_activity
            .read()
            .map(|last| last.elapsed() < self.timeout)
            .unwrap_or(false)
    }

    /// Get time since last activity
    pub fn idle_duration(&self) -> Duration {
        self.last_activity
            .read()
            .map(|last| last.elapsed())
            .unwrap_or(Duration::MAX)
    }

    /// Start heartbeat task
    pub fn start_heartbeat_task<C: SyncClient>(
        &self,
        client: Arc<C>,
    ) -> JoinHandle<()> {
        let interval = self.interval;
        let last_activity = self.last_activity.clone();

        tokio::spawn(async move {
            let mut ticker = tokio::time::interval(interval);

            loop {
                ticker.tick().await;

                // Send heartbeat
                let heartbeat = HeartbeatMessage {
                    timestamp: Utc::now(),
                    server_time_ms: Utc::now().timestamp_millis() as u64,
                };

                if let Err(e) = client.send_heartbeat(heartbeat).await {
                    tracing::error!("Failed to send heartbeat: {}", e);
                    break;
                }

                // Check for client timeout
                let idle = last_activity.read()
                    .map(|l| l.elapsed())
                    .unwrap_or(Duration::MAX);

                if idle > interval * 3 {
                    tracing::warn!("Client timeout - no response in {:?}", idle);
                    break;
                }
            }
        })
    }
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct HeartbeatMessage {
    pub timestamp: DateTime<Utc>,
    pub server_time_ms: u64,
}
```

## Query Journals

### Problem

Reactive pagination must ensure gapless, consistent results even as data changes.

### Solution

Query journals store pagination cursors ensuring no gaps between pages.

```rust
/// Query journal for reactive pagination
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct QueryJournal {
    /// Query identifier (hash of query + args)
    pub query_hash: String,
    /// Pagination end cursor for each page
    pub page_cursors: Vec<Cursor>,
    /// Current page number
    pub current_page: usize,
    /// Total pages known
    pub total_pages: Option<usize>,
    /// Version at which journal was created
    pub version: u64,
}

/// Cursor for pagination
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Cursor {
    /// Cursor token (opaque)
    pub token: String,
    /// Items before this cursor
    pub items_before: u64,
    /// Items after this cursor
    pub items_after: u64,
}

/// Journal manager
pub struct QueryJournalManager {
    /// Active journals by query hash
    journals: Arc<RwLock<HashMap<String, QueryJournal>>>,
    /// TTL for journals
    ttl: Duration,
}

impl QueryJournalManager {
    pub fn new(ttl: Duration) -> Self {
        let manager = Self {
            journals: Arc::new(RwLock::new(HashMap::new())),
            ttl,
        };

        // Start cleanup task
        manager.start_cleanup_task();

        manager
    }

    /// Create or get journal for query
    pub async fn get_or_create_journal(
        &self,
        query_hash: String,
        version: u64,
    ) -> QueryJournal {
        let mut journals = self.journals.write().await;

        if let Some(journal) = journals.get(&query_hash) {
            if journal.version == version {
                return journal.clone();
            }
        }

        // Create new journal
        let journal = QueryJournal {
            query_hash: query_hash.clone(),
            page_cursors: Vec::new(),
            current_page: 0,
            total_pages: None,
            version,
        };

        journals.insert(query_hash, journal.clone());
        journal
    }

    /// Record page cursor
    pub async fn record_page_cursor(
        &self,
        query_hash: &str,
        page: usize,
        cursor: Cursor,
    ) -> Result<(), JournalError> {
        let mut journals = self.journals.write().await;

        let journal = journals
            .get_mut(query_hash)
            .ok_or(JournalError::JournalNotFound)?;

        // Ensure page_cursors has enough entries
        while journal.page_cursors.len() <= page {
            journal.page_cursors.push(Cursor {
                token: String::new(),
                items_before: 0,
                items_after: 0,
            });
        }

        journal.page_cursors[page] = cursor;
        journal.current_page = page;

        Ok(())
    }

    /// Get cursor for page
    pub async fn get_page_cursor(
        &self,
        query_hash: &str,
        page: usize,
    ) -> Result<Option<Cursor>, JournalError> {
        let journals = self.journals.read().await;

        let journal = journals
            .get(query_hash)
            .ok_or(JournalError::JournalNotFound)?;

        Ok(journal.page_cursors.get(page).cloned())
    }

    /// Invalidate journal on major version change
    pub async fn invalidate_on_version_change(
        &self,
        old_version: u64,
        new_version: u64,
    ) {
        let mut journals = self.journals.write().await;

        journals.retain(|_, journal| {
            journal.version == new_version || journal.version > old_version
        });
    }

    /// Start cleanup task for expired journals
    fn start_cleanup_task(&self) {
        let journals = self.journals.clone();
        let ttl = self.ttl;

        tokio::spawn(async move {
            let mut interval = tokio::time::interval(Duration::from_secs(300));

            loop {
                interval.tick().await;

                // In real impl, would track last access time
                // and remove journals idle longer than TTL
            }
        });
    }
}

#[derive(Debug, thiserror::Error)]
pub enum JournalError {
    #[error("Journal not found")]
    JournalNotFound,
}
```

## Connection Resilience

```rust
/// WebSocket connection manager
pub struct WebSocketManager {
    /// Connection state
    state: Arc<RwLock<ConnectionState>>,
    /// Reconnect configuration
    reconnect_config: ReconnectConfig,
    /// Current connection (if any)
    connection: Arc<RwLock<Option<WebSocketConnection>>>,
}

#[derive(Clone, Debug)]
pub enum ConnectionState {
    /// Initial state
    Disconnected,
    /// Attempting to connect
    Connecting { attempt: u32 },
    /// Connected and active
    Connected { since: Instant },
    /// Connection lost, will retry
    Reconnecting { attempt: u32, next_retry: Instant },
    /// Permanently failed
    Failed { reason: String },
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ReconnectConfig {
    /// Max reconnection attempts (0 = infinite)
    pub max_attempts: u32,
    /// Base delay between retries
    pub base_delay_ms: u64,
    /// Max delay between retries
    pub max_delay_ms: u64,
    /// Exponential backoff multiplier
    pub backoff_multiplier: f64,
    /// Random jitter factor (0-1)
    pub jitter_factor: f64,
}

impl Default for ReconnectConfig {
    fn default() -> Self {
        Self {
            max_attempts: 0, // Infinite
            base_delay_ms: 1000,
            max_delay_ms: 30000,
            backoff_multiplier: 2.0,
            jitter_factor: 0.1,
        }
    }
}

impl WebSocketManager {
    pub fn new(reconnect_config: ReconnectConfig) -> Self {
        Self {
            state: Arc::new(RwLock::new(ConnectionState::Disconnected)),
            reconnect_config,
            connection: Arc::new(RwLock::new(None)),
        }
    }

    /// Connect with automatic retry
    pub async fn connect(&self, url: &str) -> Result<(), ConnectionError> {
        let mut attempt = 0;

        loop {
            attempt += 1;

            // Check max attempts
            if self.reconnect_config.max_attempts > 0
                && attempt > self.reconnect_config.max_attempts
            {
                let mut state = self.state.write().await;
                *state = ConnectionState::Failed {
                    reason: "Max reconnection attempts exceeded".to_string(),
                };
                return Err(ConnectionError::MaxRetriesExceeded);
            }

            // Set connecting state
            {
                let mut state = self.state.write().await;
                *state = ConnectionState::Connecting { attempt };
            }

            // Attempt connection
            match self.try_connect(url).await {
                Ok(conn) => {
                    // Success
                    let mut state = self.state.write().await;
                    *state = ConnectionState::Connected {
                        since: Instant::now(),
                    };

                    let mut connection = self.connection.write().await;
                    *connection = Some(conn);

                    return Ok(());
                }
                Err(e) => {
                    tracing::warn!("Connection attempt {} failed: {}", attempt, e);

                    // Calculate retry delay with exponential backoff
                    let delay_ms = self.calculate_retry_delay(attempt);

                    // Set reconnecting state
                    {
                        let mut state = self.state.write().await;
                        *state = ConnectionState::Reconnecting {
                            attempt,
                            next_retry: Instant::now() + Duration::from_millis(delay_ms),
                        };
                    }

                    // Wait before retry
                    tokio::time::sleep(Duration::from_millis(delay_ms)).await;
                }
            }
        }
    }

    async fn try_connect(&self, url: &str) -> Result<WebSocketConnection, ConnectionError> {
        // In real impl, would create WebSocket connection
        todo!()
    }

    fn calculate_retry_delay(&self, attempt: u32) -> u64 {
        let base = self.reconnect_config.base_delay_ms as f64;
        let multiplier = self.reconnect_config.backoff_multiplier.powi(attempt as i32 - 1);
        let delay = base * multiplier;

        // Apply max delay cap
        let delay = delay.min(self.reconnect_config.max_delay_ms as f64);

        // Add jitter
        let jitter = delay * self.reconnect_config.jitter_factor * rand::random::<f64>();
        let delay = delay + jitter;

        delay as u64
    }

    /// Handle connection close
    pub async fn on_close(&self) {
        let mut state = self.state.write().await;

        match *state {
            ConnectionState::Connected { .. } => {
                // Unexpected close, trigger reconnect
                *state = ConnectionState::Reconnecting {
                    attempt: 1,
                    next_retry: Instant::now(),
                };
            }
            _ => {}
        }
    }
}

#[derive(Debug, thiserror::Error)]
pub enum ConnectionError {
    #[error("Max reconnection attempts exceeded")]
    MaxRetriesExceeded,

    #[error("Connection refused")]
    ConnectionRefused,

    #[error("WebSocket error: {0}")]
    WebSocket(String),
}
```

## Args Hash Canonicalization

```rust
/// Canonicalize query arguments for consistent hashing
pub fn canonicalize_args(args: &serde_json::Value) -> Result<String, CanonicalizationError> {
    // RFC 8785 JSON Canonicalization Scheme (JCS)
    let canonical = json_canon::to_string(args)?;

    // Hash with SHA-256
    let hash = sha2::Sha256::digest(canonical.as_bytes());

    Ok(hex::encode(hash))
}

/// Compute args hash including pagination journal
pub fn compute_query_hash(
    query_name: &str,
    args: &serde_json::Value,
    journal: Option<&QueryJournal>,
) -> Result<String, CanonicalizationError> {
    let mut hasher = sha2::Sha256::new();

    // Hash query name
    hasher.update(query_name.as_bytes());

    // Hash canonicalized args
    let canonical_args = json_canon::to_string(args)?;
    hasher.update(canonical_args.as_bytes());

    // Hash journal if present
    if let Some(journal) = journal {
        let journal_json = serde_json::to_string(&journal.page_cursors)?;
        hasher.update(journal_json.as_bytes());
    }

    Ok(hex::encode(hasher.finalize()))
}
```

## Configuration

```toml
# icing.toml - Sync protocol configuration

[sync]
# Heartbeat interval in seconds
heartbeat_interval_secs = 15

# Transition buffer size
transition_buffer_size = 1000

# Skip threshold (transitions in buffer before skipping)
skip_threshold = 100

# Max transition size before chunking (bytes)
max_transition_size = 1048576

# Reconnection settings
[sync.reconnect]
max_attempts = 0  # 0 = infinite
base_delay_ms = 1000
max_delay_ms = 30000
backoff_multiplier = 2.0
jitter_factor = 0.1

# Query journal settings
[sync.journal]
ttl_secs = 300  # 5 minutes
```

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum SyncError {
    #[error("Client would block")]
    WouldBlock,

    #[error("Client disconnected")]
    Disconnected,

    #[error("Buffer full")]
    BufferFull,

    #[error("Transition too large")]
    TransitionTooLarge,

    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),
}
```
