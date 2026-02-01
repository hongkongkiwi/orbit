# Connection Lifecycle Specification

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Sync protocol, runtime

This document specifies WebSocket connection lifecycle management, including backpressure, limits, retention policies, and resource management.

## Overview

Connection lifecycle management ensures stable, fair resource allocation across all connected clients. It handles connection establishment, maintenance, graceful degradation, and cleanup.

## Connection States

```rust
/// Connection state machine
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum ConnectionState {
    /// Initial connection handshake
    Handshaking,
    /// Authenticating
    Authenticating,
    /// Active and processing
    Active,
    /// Backpressure - client is slow
    Backpressured,
    /// Draining - preparing to close
    Draining,
    /// Closed
    Closed,
    /// Error state
    Error { reason: CloseReason },
}

/// Reasons for connection closure
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum CloseReason {
    /// Normal closure
    Normal,
    /// Client initiated
    ClientClose,
    /// Server initiated
    ServerClose,
    /// Protocol error
    ProtocolError(String),
    /// Authentication failure
    AuthFailure,
    /// Rate limit exceeded
    RateLimited,
    /// Connection timeout
    Timeout,
    /// Server shutting down
    ServerShutdown,
    /// Too many connections
    ConnectionLimit,
    /// Resource limit exceeded
    ResourceLimit,
    /// Internal error
    InternalError(String),
}
```

## Connection Limits

### Global Limits

```rust
/// Connection limit configuration
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ConnectionLimits {
    /// Maximum concurrent connections per deployment
    pub max_connections: usize,
    /// Maximum connections per IP address
    pub max_per_ip: usize,
    /// Maximum connections per user
    pub max_per_user: usize,
    /// Maximum connections per organization
    pub max_per_org: usize,
    /// Connection accept rate limit (per second)
    pub accept_rate_limit: u32,
    /// Handshake timeout
    pub handshake_timeout: Duration,
    /// Idle timeout
    pub idle_timeout: Duration,
    /// Absolute maximum connection duration
    pub max_duration: Duration,
}

impl Default for ConnectionLimits {
    fn default() -> Self {
        Self {
            max_connections: 100_000,
            max_per_ip: 10,
            max_per_user: 5,
            max_per_org: 10_000,
            accept_rate_limit: 1000,
            handshake_timeout: Duration::from_secs(10),
            idle_timeout: Duration::from_secs(300),
            max_duration: Duration::from_secs(86400), // 24 hours
        }
    }
}

/// Per-connection resource limits
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct PerConnectionLimits {
    /// Maximum pending outbound messages
    pub max_pending_messages: usize,
    /// Maximum outbound buffer size (bytes)
    pub max_buffer_size: usize,
    /// Maximum subscriptions per connection
    pub max_subscriptions: usize,
    /// Maximum message size (bytes)
    pub max_message_size: usize,
    /// Maximum queries in query set
    pub max_queries: usize,
    /// Rate limit for mutations (per minute)
    pub mutation_rate_limit: u32,
    /// Rate limit for subscriptions (per minute)
    pub subscription_rate_limit: u32,
}

impl Default for PerConnectionLimits {
    fn default() -> Self {
        Self {
            max_pending_messages: 1000,
            max_buffer_size: 16 * 1024 * 1024, // 16 MB
            max_subscriptions: 100,
            max_message_size: 64 * 1024 * 1024, // 64 MB
            max_queries: 50,
            mutation_rate_limit: 60,
            subscription_rate_limit: 120,
        }
    }
}
```

### Limit Enforcement

```rust
/// Connection limiter
pub struct ConnectionLimiter {
    limits: ConnectionLimits,
    // Connection counters
    total_connections: AtomicUsize,
    connections_by_ip: DashMap<IpAddr, AtomicUsize>,
    connections_by_user: DashMap<String, AtomicUsize>,
    connections_by_org: DashMap<String, AtomicUsize>,
    // Rate limiter for accepts
    accept_rate_limiter: RateLimiter,
}

impl ConnectionLimiter {
    /// Attempt to accept a new connection
    pub fn try_accept(
        &self,
        ip: IpAddr,
        user_id: Option<&str>,
        org_id: Option<&str>,
    ) -> Result<ConnectionToken, LimitError> {
        // Check global rate limit
        if !self.accept_rate_limiter.allow() {
            return Err(LimitError::AcceptRateLimited);
        }

        // Check total connections
        let total = self.total_connections.load(Ordering::Relaxed);
        if total >= self.limits.max_connections {
            return Err(LimitError::MaxConnections);
        }

        // Check per-IP limit
        let ip_count = self
            .connections_by_ip
            .entry(ip)
            .or_insert_with(|| AtomicUsize::new(0));
        if ip_count.load(Ordering::Relaxed) >= self.limits.max_per_ip {
            return Err(LimitError::MaxPerIp);
        }

        // Check per-user limit
        if let Some(uid) = user_id {
            let user_count = self
                .connections_by_user
                .entry(uid.to_string())
                .or_insert_with(|| AtomicUsize::new(0));
            if user_count.load(Ordering::Relaxed) >= self.limits.max_per_user {
                return Err(LimitError::MaxPerUser);
            }
        }

        // Check per-org limit
        if let Some(oid) = org_id {
            let org_count = self
                .connections_by_org
                .entry(oid.to_string())
                .or_insert_with(|| AtomicUsize::new(0));
            if org_count.load(Ordering::Relaxed) >= self.limits.max_per_org {
                return Err(LimitError::MaxPerOrg);
            }
        }

        // Reserve slot
        self.total_connections.fetch_add(1, Ordering::Relaxed);
        ip_count.fetch_add(1, Ordering::Relaxed);
        if let Some(uid) = user_id {
            self.connections_by_user
                .get(uid)
                .unwrap()
                .fetch_add(1, Ordering::Relaxed);
        }
        if let Some(oid) = org_id {
            self.connections_by_org
                .get(oid)
                .unwrap()
                .fetch_add(1, Ordering::Relaxed);
        }

        Ok(ConnectionToken {
            ip,
            user_id: user_id.map(String::from),
            org_id: org_id.map(String::from),
        })
    }

    /// Release connection slot
    pub fn release(&self, token: ConnectionToken) {
        self.total_connections.fetch_sub(1, Ordering::Relaxed);

        if let Some(count) = self.connections_by_ip.get(&token.ip) {
            count.fetch_sub(1, Ordering::Relaxed);
        }

        if let Some(uid) = token.user_id {
            if let Some(count) = self.connections_by_user.get(&uid) {
                count.fetch_sub(1, Ordering::Relaxed);
            }
        }

        if let Some(oid) = token.org_id {
            if let Some(count) = self.connections_by_org.get(&oid) {
                count.fetch_sub(1, Ordering::Relaxed);
            }
        }
    }
}

/// Token representing a reserved connection slot
pub struct ConnectionToken {
    ip: IpAddr,
    user_id: Option<String>,
    org_id: Option<String>,
}
```

## Connection Manager

```rust
/// Manages all active connections
pub struct ConnectionManager {
    limits: ConnectionLimits,
    per_conn_limits: PerConnectionLimits,
    connections: Arc<RwLock<HashMap<ConnectionId, Arc<RwLock<Connection>>>>>>,
    limiter: Arc<ConnectionLimiter>,
    shutdown_tx: broadcast::Sender<()>,
}

/// Individual connection handle
pub struct Connection {
    pub id: ConnectionId,
    pub state: ConnectionState,
    pub metadata: ConnectionMetadata,
    pub resources: ConnectionResources,
    pub stats: ConnectionStats,
    pub created_at: Instant,
    pub last_activity: AtomicInstant,
}

pub struct ConnectionMetadata {
    pub ip: IpAddr,
    pub user_id: Option<String>,
    pub org_id: Option<String>,
    pub deployment_id: String,
    pub auth_method: AuthMethod,
    pub user_agent: Option<String>,
}

pub struct ConnectionResources {
    /// Pending outbound messages
    pub pending_messages: Arc<AsyncSemaphore>,
    /// Current buffer usage
    pub buffer_usage: AtomicUsize,
    /// Active subscriptions
    pub subscriptions: DashSet<SubscriptionId>,
    /// Query set
    pub queries: DashMap<QueryId, QueryState>,
}

pub struct ConnectionStats {
    pub messages_sent: AtomicU64,
    pub messages_received: AtomicU64,
    pub bytes_sent: AtomicU64,
    pub bytes_received: AtomicU64,
    pub mutations_executed: AtomicU64,
    pub subscription_updates: AtomicU64,
}
```

## Backpressure Handling

### Backpressure Detection

```rust
/// Backpressure controller
pub struct BackpressureController {
    /// High watermark - enter backpressure
    high_watermark: usize,
    /// Low watermark - resume normal operation
    low_watermark: usize,
    /// Current pending message count
    pending: AtomicUsize,
    /// Current buffer usage (bytes)
    buffer_usage: AtomicUsize,
}

impl BackpressureController {
    pub fn new(high_watermark: usize, low_watermark: usize) -> Self {
        Self {
            high_watermark,
            low_watermark,
            pending: AtomicUsize::new(0),
            buffer_usage: AtomicUsize::new(0),
        }
    }

    /// Check if we should apply backpressure
    pub fn check_backpressure(&self) -> BackpressureState {
        let pending = self.pending.load(Ordering::Relaxed);
        let buffer = self.buffer_usage.load(Ordering::Relaxed);

        if pending >= self.high_watermark || buffer >= self.high_watermark {
            BackpressureState::Apply
        } else if pending <= self.low_watermark && buffer <= self.low_watermark {
            BackpressureState::Release
        } else {
            BackpressureState::Hold
        }
    }

    /// Reserve capacity for a message
    pub fn try_reserve(&self, message_size: usize) -> Result<Reservation, BackpressureError> {
        let state = self.check_backpressure();

        match state {
            BackpressureState::Apply => Err(BackpressureError::BufferFull),
            _ => {
                self.pending.fetch_add(1, Ordering::Relaxed);
                self.buffer_usage
                    .fetch_add(message_size, Ordering::Relaxed);
                Ok(Reservation {
                    controller: self,
                    message_size,
                })
            }
        }
    }

    pub fn release(&self, message_size: usize) {
        self.pending.fetch_sub(1, Ordering::Relaxed);
        self.buffer_usage.fetch_sub(message_size, Ordering::Relaxed);
    }
}

/// Represents a reserved buffer slot
pub struct Reservation<'a> {
    controller: &'a BackpressureController,
    message_size: usize,
}

impl<'a> Drop for Reservation<'a> {
    fn drop(&mut self) {
        self.controller.release(self.message_size);
    }
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum BackpressureState {
    Apply,
    Hold,
    Release,
}
```

### Slow Consumer Handling

```rust
/// Handles slow consumers by dropping or buffering
pub enum SlowConsumerPolicy {
    /// Drop newest messages
    DropNewest,
    /// Drop oldest messages
    DropOldest,
    /// Close connection
    Close,
    /// Block (not recommended)
    Block { timeout: Duration },
}

impl Connection {
    /// Send message with backpressure handling
    pub async fn send_message(
        &self,
        message: Message,
        policy: SlowConsumerPolicy,
    ) -> Result<(), SendError> {
        let message_size = message.size();

        // Try to reserve buffer space
        match self.resources.pending_messages.try_acquire() {
            Ok(permit) => {
                // Send immediately
                self.send(message).await?;
                drop(permit);
                Ok(())
            }
            Err(_) => {
                // Buffer full - apply policy
                match policy {
                    SlowConsumerPolicy::DropNewest => {
                        // Simply drop this message
                        tracing::warn!(
                            "Dropping message to slow consumer: {}",
                            self.id
                        );
                        Err(SendError::Dropped)
                    }
                    SlowConsumerPolicy::DropOldest => {
                        // Drop oldest pending message, then send this one
                        self.drop_oldest_message().await?;
                        self.send(message).await
                    }
                    SlowConsumerPolicy::Close => {
                        // Close the connection
                        self.close(CloseReason::ResourceLimit).await?;
                        Err(SendError::ConnectionClosed)
                    }
                    SlowConsumerPolicy::Block { timeout } => {
                        // Wait for capacity
                        match tokio::time::timeout(
                            timeout,
                            self.resources.pending_messages.acquire(),
                        )
                        .await
                        {
                            Ok(permit) => {
                                self.send(message).await?;
                                drop(permit);
                                Ok(())
                            }
                            Err(_) => Err(SendError::Timeout),
                        }
                    }
                }
            }
        }
    }

    async fn drop_oldest_message(&self) -> Result<(), SendError> {
        // Implementation depends on message queue structure
        todo!("Drop oldest message from queue")
    }
}
```

## Heartbeat and Health Checks

```rust
/// Heartbeat manager
pub struct HeartbeatManager {
    interval: Duration,
    timeout: Duration,
    last_pong: Arc<RwLock<Instant>>,
}

impl HeartbeatManager {
    pub fn new(interval: Duration) -> Self {
        Self {
            interval,
            timeout: interval * 3,
            last_pong: Arc::new(RwLock::new(Instant::now())),
        }
    }

    /// Start heartbeat task
    pub fn start(&self, connection: Arc<RwLock<Connection>>) -> JoinHandle<()> {
        let interval = self.interval;
        let timeout = self.timeout;
        let last_pong = self.last_pong.clone();

        tokio::spawn(async move {
            let mut ticker = tokio::time::interval(interval);

            loop {
                ticker.tick().await;

                // Send ping
                {
                    let conn = connection.read().await;
                    if let Err(e) = conn.send(Message::Ping).await {
                        tracing::error!("Failed to send ping: {}", e);
                        break;
                    }
                }

                // Check for pong timeout
                let last = *last_pong.read().await;
                if last.elapsed() > timeout {
                    tracing::warn!("Connection {} heartbeat timeout", connection.read().await.id);
                    let mut conn = connection.write().await;
                    let _ = conn.close(CloseReason::Timeout).await;
                    break;
                }
            }
        })
    }

    /// Update last pong received
    pub async fn on_pong(&self) {
        *self.last_pong.write().await = Instant::now();
    }
}
```

## Connection Lifecycle Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Connection Lifecycle                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │  TCP     │───▶│ Handshake│───▶│   Auth   │───▶│  Active  │              │
│  │ Accept   │    │          │    │          │    │          │              │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘              │
│       │               │               │               │                      │
│       │               │               │               │                      │
│       ▼               ▼               ▼               ▼                      │
│  ┌──────────────────────────────────────────────────────────┐              │
│  │                     Error/Timeout                        │              │
│  └──────────────────────────────────────────────────────────┘              │
│                              │                                               │
│                              ▼                                               │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐                              │
│  │ Backpressure│─▶│ Draining │───▶│  Closed  │                              │
│  └──────────┘    └──────────┘    └──────────┘                              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Lifecycle Implementation

```rust
impl ConnectionManager {
    /// Handle new WebSocket connection
    pub async fn handle_connection(
        &self,
        ws: WebSocketStream<TcpStream>,
        metadata: ConnectionMetadata,
    ) -> Result<ConnectionId, ConnectionError> {
        // 1. Check limits
        let limit_token = self
            .limiter
            .try_accept(metadata.ip, metadata.user_id.as_deref(), metadata.org_id.as_deref())
            .map_err(|e| ConnectionError::LimitExceeded(e))?;

        // 2. Create connection
        let connection_id = ConnectionId::generate();
        let connection = Arc::new(RwLock::new(Connection {
            id: connection_id.clone(),
            state: ConnectionState::Handshaking,
            metadata,
            resources: ConnectionResources {
                pending_messages: Arc::new(AsyncSemaphore::new(self.per_conn_limits.max_pending_messages)),
                buffer_usage: AtomicUsize::new(0),
                subscriptions: DashSet::new(),
                queries: DashMap::new(),
            },
            stats: ConnectionStats::default(),
            created_at: Instant::now(),
            last_activity: AtomicInstant::now(),
        }));

        // 3. Store connection
        self.connections.write().await.insert(connection_id.clone(), connection.clone());

        // 4. Spawn connection handler
        let shutdown_rx = self.shutdown_tx.subscribe();
        tokio::spawn(handle_connection_loop(
            connection_id.clone(),
            connection,
            ws,
            limit_token,
            shutdown_rx,
            self.per_conn_limits.clone(),
        ));

        Ok(connection_id)
    }
}

/// Main connection handler loop
async fn handle_connection_loop(
    connection_id: ConnectionId,
    connection: Arc<RwLock<Connection>>,
    mut ws: WebSocketStream<TcpStream>,
    limit_token: ConnectionToken,
    mut shutdown_rx: broadcast::Receiver<()>,
    limits: PerConnectionLimits,
) {
    let heartbeat = HeartbeatManager::new(Duration::from_secs(15));
    let _heartbeat_task = heartbeat.start(connection.clone());

    let result = loop {
        tokio::select! {
            // Handle incoming messages
            msg = ws.next() => {
                match msg {
                    Some(Ok(Message::Text(text))) => {
                        let conn = connection.read().await;
                        conn.last_activity.store(Instant::now(), Ordering::Relaxed);
                        drop(conn);

                        if let Err(e) = handle_message(
                            &connection,
                            &text,
                            &limits,
                        ).await {
                            tracing::error!("Message handler error: {}", e);
                            break Err(e);
                        }
                    }
                    Some(Ok(Message::Ping(data))) => {
                        // Send pong
                        let conn = connection.read().await;
                        if let Err(e) = conn.send(Message::Pong(data)).await {
                            break Err(ConnectionError::WebSocket(e));
                        }
                    }
                    Some(Ok(Message::Pong(_))) => {
                        heartbeat.on_pong().await;
                    }
                    Some(Ok(Message::Close(frame))) => {
                        tracing::info!("Client closed connection: {:?}", frame);
                        break Ok(());
                    }
                    Some(Err(e)) => {
                        tracing::error!("WebSocket error: {}", e);
                        break Err(ConnectionError::WebSocket(e));
                    }
                    None => {
                        tracing::info!("WebSocket stream ended");
                        break Ok(());
                    }
                }
            }

            // Handle shutdown signal
            _ = shutdown_rx.recv() => {
                tracing::info!("Shutting down connection {}", connection_id);

                // Enter draining state
                {
                    let mut conn = connection.write().await;
                    conn.state = ConnectionState::Draining;
                }

                // Graceful close
                if let Err(e) = graceful_close(&connection, &mut ws).await {
                    tracing::error!("Graceful close failed: {}", e);
                }

                break Ok(());
            }
        }
    };

    // Cleanup
    if let Err(e) = result {
        let mut conn = connection.write().await;
        conn.state = ConnectionState::Error {
            reason: CloseReason::InternalError(e.to_string()),
        };
    }

    // Remove from manager
    CONNECTION_MANAGER
        .connections
        .write()
        .await
        .remove(&connection_id);

    // Release limit token
    CONNECTION_MANAGER.limiter.release(limit_token);

    tracing::info!("Connection {} closed", connection_id);
}

/// Graceful connection close
async fn graceful_close(
    connection: &Arc<RwLock<Connection>>,
    ws: &mut WebSocketStream<TcpStream>,
) -> Result<(), ConnectionError> {
    // Send close frame
    ws.send(Message::Close(Some(CloseFrame {
        code: CloseCode::Normal,
        reason: Cow::Borrowed("Server shutdown"),
    })))
    .await?;

    // Wait for client close (with timeout)
    let timeout = Duration::from_secs(5);
    let result = tokio::time::timeout(timeout, ws.next()).await;

    match result {
        Ok(Some(Ok(Message::Close(_)))) => {
            tracing::debug!("Client acknowledged close");
        }
        _ => {
            tracing::warn!("Client did not acknowledge close within timeout");
        }
    }

    let mut conn = connection.write().await;
    conn.state = ConnectionState::Closed;

    Ok(())
}
```

## Subscription Retention

```rust
/// Subscription retention policy
#[derive(Clone, Debug)]
pub struct RetentionPolicy {
    /// How long to retain subscriptions after disconnect
    pub retention_duration: Duration,
    /// Maximum retained subscriptions per connection
    pub max_retained: usize,
    /// Whether to auto-restore subscriptions on reconnect
    pub auto_restore: bool,
}

impl Default for RetentionPolicy {
    fn default() -> Self {
        Self {
            retention_duration: Duration::from_secs(300), // 5 minutes
            max_retained: 100,
            auto_restore: true,
        }
    }
}

/// Subscription retention manager
pub struct SubscriptionRetention {
    policy: RetentionPolicy,
    retained: Arc<RwLock<HashMap<ConnectionId, RetainedSubscriptions>>>,
}

pub struct RetainedSubscriptions {
    connection_id: ConnectionId,
    user_id: Option<String>,
    subscriptions: Vec<SubscriptionState>,
    retained_at: Instant,
}

impl SubscriptionRetention {
    /// Retain subscriptions on disconnect
    pub async fn retain(&self, connection: &Connection) {
        let mut retained = self.retained.write().await;

        // Check limit
        if retained.len() >= self.policy.max_retained {
            // Remove oldest
            let oldest = retained
                .iter()
                .min_by_key(|(_, rs)| rs.retained_at)
                .map(|(id, _)| id.clone());

            if let Some(id) = oldest {
                retained.remove(&id);
            }
        }

        // Store subscriptions
        let subs: Vec<SubscriptionState> = connection
            .resources
            .subscriptions
            .iter()
            .map(|id| SubscriptionState::from_id(id))
            .collect();

        retained.insert(
            connection.id.clone(),
            RetainedSubscriptions {
                connection_id: connection.id.clone(),
                user_id: connection.metadata.user_id.clone(),
                subscriptions: subs,
                retained_at: Instant::now(),
            },
        );
    }

    /// Restore subscriptions on reconnect
    pub async fn restore(
        &self,
        user_id: Option<&str>,
        connection: &mut Connection,
    ) -> Result<usize, RetentionError> {
        if !self.policy.auto_restore {
            return Ok(0);
        }

        let mut retained = self.retained.write().await;

        // Find retained subscriptions for this user
        let to_restore: Option<RetainedSubscriptions> = retained
            .iter()
            .find(|(_, rs)| rs.user_id.as_deref() == user_id)
            .map(|(id, rs)| {
                retained.remove(id);
                rs.clone()
            });

        if let Some(rs) = to_restore {
            // Check if retention period expired
            if rs.retained_at.elapsed() > self.policy.retention_duration {
                return Err(RetentionError::Expired);
            }

            // Restore subscriptions
            let count = rs.subscriptions.len();
            for sub in rs.subscriptions {
                connection.resources.subscriptions.insert(sub.id);
                // Re-subscribe to topics
                subscribe_to_topic(connection, &sub).await?;
            }

            Ok(count)
        } else {
            Ok(0)
        }
    }

    /// Clean up expired retained subscriptions
    pub async fn cleanup_expired(&self) -> usize {
        let mut retained = self.retained.write().await;
        let before = retained.len();

        retained.retain(|_, rs| rs.retained_at.elapsed() <= self.policy.retention_duration);

        before - retained.len()
    }
}
```

## Resource Cleanup

```rust
/// Ensures resources are cleaned up on disconnect
pub struct ConnectionCleanup;

impl ConnectionCleanup {
    /// Clean up all resources for a connection
    pub async fn cleanup(connection: &Connection) -> Result<(), CleanupError> {
        // 1. Unsubscribe from all topics
        for sub_id in connection.resources.subscriptions.iter() {
            SUBSCRIPTION_MANAGER.unsubscribe(&sub_id).await?;
        }

        // 2. Clean up query states
        for (query_id, _) in connection.resources.queries.iter() {
            QUERY_CACHE.invalidate(&query_id).await;
        }

        // 3. Release any held locks
        LOCK_MANAGER.release_connection_locks(&connection.id).await?;

        // 4. Cancel pending operations
        OPERATION_CANCEL_TOKEN.cancel(&connection.id);

        // 5. Log final stats
        tracing::info!(
            "Connection {} stats: sent={} recv={} duration={:?}",
            connection.id,
            connection.stats.messages_sent.load(Ordering::Relaxed),
            connection.stats.messages_received.load(Ordering::Relaxed),
            connection.created_at.elapsed()
        );

        Ok(())
    }
}
```

## Monitoring

```rust
/// Connection metrics
pub struct ConnectionMetrics {
    /// Total connections established
    pub connections_total: Counter,
    /// Current active connections
    pub connections_active: Gauge,
    /// Connection duration histogram
    pub connection_duration: Histogram,
    /// Messages sent/received
    pub messages_sent: Counter,
    pub messages_received: Counter,
    /// Bytes sent/received
    pub bytes_sent: Counter,
    pub bytes_received: Counter,
    /// Backpressure events
    pub backpressure_events: Counter,
    /// Connection errors by type
    pub connection_errors: CounterVec<ErrorType>,
    /// Subscription count per connection
    pub subscriptions_per_connection: Histogram,
}

impl ConnectionMetrics {
    pub fn record_connection_established(&self) {
        self.connections_total.inc();
        self.connections_active.inc();
    }

    pub fn record_connection_closed(&self, duration: Duration) {
        self.connections_active.dec();
        self.connection_duration.observe(duration.as_secs_f64());
    }

    pub fn record_message_sent(&self, bytes: usize) {
        self.messages_sent.inc();
        self.bytes_sent.inc_by(bytes as u64);
    }

    pub fn record_backpressure(&self) {
        self.backpressure_events.inc();
    }
}
```

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum ConnectionError {
    #[error("Connection limit exceeded: {0}")]
    LimitExceeded(LimitError),

    #[error("WebSocket error: {0}")]
    WebSocket(#[from] tokio_tungstenite::tungstenite::Error),

    #[error("Handshake timeout")]
    HandshakeTimeout,

    #[error("Authentication failed: {0}")]
    AuthenticationFailed(String),

    #[error("Protocol error: {0}")]
    Protocol(String),

    #[error("Resource limit exceeded")]
    ResourceLimit,

    #[error("Server shutting down")]
    ServerShutdown,

    #[error("Internal error: {0}")]
    Internal(String),
}

#[derive(Debug, thiserror::Error)]
pub enum LimitError {
    #[error("Max connections reached")]
    MaxConnections,

    #[error("Max connections per IP reached")]
    MaxPerIp,

    #[error("Max connections per user reached")]
    MaxPerUser,

    #[error("Max connections per organization reached")]
    MaxPerOrg,

    #[error("Connection accept rate limit exceeded")]
    AcceptRateLimited,
}

#[derive(Debug, thiserror::Error)]
pub enum BackpressureError {
    #[error("Buffer full")]
    BufferFull,

    #[error("Send timeout")]
    Timeout,
}

#[derive(Debug, thiserror::Error)]
pub enum RetentionError {
    #[error("Retention period expired")]
    Expired,

    #[error("Max retained subscriptions reached")]
    MaxRetained,
}
```

## Best Practices

1. **Always set limits** - Prevent resource exhaustion
2. **Use graceful shutdown** - Allow clients to reconnect cleanly
3. **Monitor backpressure** - Detect slow consumers early
4. **Clean up resources** - Always release subscriptions and locks
5. **Log connection lifecycle** - Debug connectivity issues
6. **Use connection pooling** - Reuse connections for internal services
7. **Implement circuit breakers** - Fail fast on cascading failures
