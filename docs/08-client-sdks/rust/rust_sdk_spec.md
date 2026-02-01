# Rust Client SDK Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

A comprehensive, type-safe Rust SDK for interacting with Orbit backends.

## Overview

The Rust SDK provides a first-class, idiomatic Rust API for calling Orbit functions, managing subscriptions, and handling authentication. It supports both one-off HTTP calls and persistent WebSocket connections for real-time updates.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Rust SDK Architecture                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Application                                                                │
│   -----------                                                                │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                     OrbitClient                                     │   │
│   │                     -----------                                     │   │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐          │   │
│   │  │  query   │  │ mutation │  │  action  │  │ subscribe│          │   │
│   │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘          │   │
│   │       │             │             │             │                  │   │
│   └───────┼─────────────┼─────────────┼─────────────┼──────────────────┘   │
│           │             │             │             │                        │
│   ┌───────┴─────────────┴─────────────┴─────────────┴──────────────────┐   │
│   │                         Transport Layer                            │   │
│   │  ┌──────────────┐         ┌──────────────┐                        │   │
│   │  │ HTTP Client  │         │  WebSocket   │                        │   │
│   │  │ - reqwest    │         │  - tokio-tungstenite                  │   │
│   │  │ - pooling    │         │  - reconnect                          │   │
│   │  └──────────────┘         └──────────────┘                        │   │
│   └────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Core Client

```rust
//! Orbit Rust SDK

use reqwest::{Client, ClientBuilder, StatusCode};
use serde::{de::DeserializeOwned, Serialize};
use std::sync::Arc;
use std::time::Duration;
use tokio::sync::{mpsc, RwLock};
use tokio_tungstenite::{connect_async, tungstenite::Message};
use url::Url;

/// Orbit client configuration
#[derive(Clone, Debug)]
pub struct ClientConfig {
    /// Deployment URL (e.g., "https://myapp.orbit.dev")
    pub deployment_url: String,
    /// Authentication configuration
    pub auth: AuthConfig,
    /// HTTP timeout
    pub timeout: Duration,
    /// Connection pool size
    pub pool_size: usize,
    /// WebSocket configuration
    pub websocket: WebSocketConfig,
    /// Retry configuration
    pub retry: RetryConfig,
    /// Additional headers
    pub headers: HeaderMap,
}

impl Default for ClientConfig {
    fn default() -> Self {
        Self {
            deployment_url: String::new(),
            auth: AuthConfig::None,
            timeout: Duration::from_secs(30),
            pool_size: 10,
            websocket: WebSocketConfig::default(),
            retry: RetryConfig::default(),
            headers: HeaderMap::new(),
        }
    }
}

/// Authentication configuration
#[derive(Clone, Debug)]
pub enum AuthConfig {
    /// No authentication
    None,
    /// Static token
    Token(String),
    /// Token provider (async refresh)
    Provider(Arc<dyn TokenProvider>),
}

/// Token provider trait for async token refresh
#[async_trait::async_trait]
pub trait TokenProvider: Send + Sync {
    async fn get_token(&self) -> Result<String, AuthError>;
    async fn refresh_token(&self) -> Result<String, AuthError>;
}

/// WebSocket configuration
#[derive(Clone, Debug)]
pub struct WebSocketConfig {
    /// Enable WebSocket connections
    pub enabled: bool,
    /// Reconnect on disconnect
    pub auto_reconnect: bool,
    /// Heartbeat interval
    pub heartbeat_interval: Duration,
    /// Max reconnect attempts (0 = infinite)
    pub max_reconnect_attempts: u32,
    /// Reconnect backoff base duration
    pub reconnect_base_ms: u64,
}

impl Default for WebSocketConfig {
    fn default() -> Self {
        Self {
            enabled: true,
            auto_reconnect: true,
            heartbeat_interval: Duration::from_secs(15),
            max_reconnect_attempts: 0,
            reconnect_base_ms: 1000,
        }
    }
}

/// Retry configuration
#[derive(Clone, Debug)]
pub struct RetryConfig {
    /// Max retry attempts for actions
    pub max_attempts: u32,
    /// Base delay between retries
    pub base_delay: Duration,
    /// Max delay between retries
    pub max_delay: Duration,
    /// Exponential backoff multiplier
    pub backoff_multiplier: f64,
}

impl Default for RetryConfig {
    fn default() -> Self {
        Self {
            max_attempts: 3,
            base_delay: Duration::from_millis(100),
            max_delay: Duration::from_secs(30),
            backoff_multiplier: 2.0,
        }
    }
}

/// Main Orbit client
pub struct OrbitClient {
    config: ClientConfig,
    http_client: Client,
    websocket: Arc<RwLock<Option<WebSocketConnection>>>,
    subscription_manager: Arc<SubscriptionManager>,
}

impl OrbitClient {
    /// Create a new client with configuration
    pub fn new(config: ClientConfig) -> Result<Self, ClientError> {
        let http_client = ClientBuilder::new()
            .timeout(config.timeout)
            .pool_max_idle_per_host(config.pool_size)
            .default_headers(config.headers.clone())
            .build()?;

        Ok(Self {
            config,
            http_client,
            websocket: Arc::new(RwLock::new(None)),
            subscription_manager: Arc::new(SubscriptionManager::new()),
        })
    }

    /// Create a client builder
    pub fn builder() -> ClientBuilder {
        ClientBuilder::default()
    }

    /// Execute a query
    pub async fn query<Args, Result>(&self, path: &str, args: Args) -> Result<Result, ClientError>
    where
        Args: Serialize,
        Result: DeserializeOwned,
    {
        let token = self.get_auth_token().await?;

        let url = format!("{}/api/query", self.config.deployment_url);

        let request = QueryRequest {
            path: path.to_string(),
            args: serde_json::to_value(args)?,
        };

        let response = self.http_client
            .post(&url)
            .bearer_auth(token)
            .json(&request)
            .send()
            .await?;

        self.handle_response(response).await
    }

    /// Execute a mutation
    pub async fn mutation<Args, Result>(&self, path: &str, args: Args) -> Result<Result, ClientError>
    where
        Args: Serialize,
        Result: DeserializeOwned,
    {
        let token = self.get_auth_token().await?;

        let url = format!("{}/api/mutation", self.config.deployment_url);

        let request = MutationRequest {
            path: path.to_string(),
            args: serde_json::to_value(args)?,
        };

        let response = self.http_client
            .post(&url)
            .bearer_auth(token)
            .json(&request)
            .send()
            .await?;

        self.handle_response(response).await
    }

    /// Execute an action with optional idempotency key
    pub async fn action<Args, Result>(
        &self,
        path: &str,
        args: Args,
        idempotency_key: Option<String>,
    ) -> Result<Result, ClientError>
    where
        Args: Serialize,
        Result: DeserializeOwned,
    {
        let token = self.get_auth_token().await?;

        let url = format!("{}/api/action", self.config.deployment_url);

        let request = ActionRequest {
            path: path.to_string(),
            args: serde_json::to_value(args)?,
        };

        let mut builder = self.http_client
            .post(&url)
            .bearer_auth(token)
            .json(&request);

        if let Some(key) = idempotency_key {
            builder = builder.header("Idempotency-Key", key);
        }

        // Actions may be retried
        let response = self.retry_with_backoff(|| async {
            builder.try_clone().unwrap().send().await
        }).await?;

        self.handle_response(response).await
    }

    /// Subscribe to real-time updates
    pub async fn subscribe<Args, Result>(
        &self,
        path: &str,
        args: Args,
    ) -> Result<Subscription<Result>, ClientError>
    where
        Args: Serialize,
        Result: DeserializeOwned + Send + 'static,
    {
        if !self.config.websocket.enabled {
            return Err(ClientError::WebSocketDisabled);
        }

        // Ensure WebSocket connection
        self.connect_websocket().await?;

        let (tx, rx) = mpsc::channel(100);

        let subscription_id = self.subscription_manager
            .subscribe(path, args, tx)
            .await?;

        Ok(Subscription {
            id: subscription_id,
            receiver: rx,
            subscription_manager: self.subscription_manager.clone(),
            _phantom: std::marker::PhantomData,
        })
    }

    /// Get authentication token
    async fn get_auth_token(&self) -> Result<String, ClientError> {
        match &self.config.auth {
            AuthConfig::None => Ok(String::new()),
            AuthConfig::Token(token) => Ok(token.clone()),
            AuthConfig::Provider(provider) => {
                provider.get_token().await.map_err(ClientError::Auth)
            }
        }
    }

    /// Handle HTTP response
    async fn handle_response<T: DeserializeOwned>(
        &self,
        response: Response,
    ) -> Result<T, ClientError> {
        match response.status() {
            StatusCode::OK => {
                let api_response: ApiResponse<T> = response.json().await?;
                match api_response {
                    ApiResponse::Success { data } => Ok(data),
                    ApiResponse::Error { error } => Err(ClientError::Api(error)),
                }
            }
            StatusCode::UNAUTHORIZED => Err(ClientError::Unauthorized),
            StatusCode::RATE_LIMITED => {
                let retry_after = response
                    .headers()
                    .get("Retry-After")
                    .and_then(|v| v.to_str().ok())
                    .and_then(|v| v.parse().ok());
                Err(ClientError::RateLimited(retry_after))
            }
            status => {
                let body = response.text().await.unwrap_or_default();
                Err(ClientError::Http(status, body))
            }
        }
    }

    /// Retry with exponential backoff
    async fn retry_with_backoff<F, Fut>(&self, f: F) -> Result<Response, ClientError>
    where
        F: Fn() -> Fut,
        Fut: std::future::Future<Output = Result<Response, reqwest::Error>>,
    {
        let mut delay = self.config.retry.base_delay;

        for attempt in 0..self.config.retry.max_attempts {
            match f().await {
                Ok(response) => {
                    if response.status().is_success() || !Self::should_retry(response.status()) {
                        return Ok(response);
                    }
                    // Will retry
                }
                Err(e) if e.is_timeout() || e.is_connect() => {
                    // Retry on network errors
                }
                Err(e) => return Err(ClientError::HttpRequest(e)),
            }

            if attempt < self.config.retry.max_attempts - 1 {
                tokio::time::sleep(delay).await;
                delay = std::cmp::min(
                    Duration::from_millis(
                        (delay.as_millis() as f64 * self.config.retry.backoff_multiplier) as u64
                    ),
                    self.config.retry.max_delay,
                );
            }
        }

        Err(ClientError::MaxRetriesExceeded)
    }

    fn should_retry(status: StatusCode) -> bool {
        matches!(
            status,
            StatusCode::REQUEST_TIMEOUT
                | StatusCode::TOO_MANY_REQUESTS
                | StatusCode::INTERNAL_SERVER_ERROR
                | StatusCode::BAD_GATEWAY
                | StatusCode::SERVICE_UNAVAILABLE
                | StatusCode::GATEWAY_TIMEOUT
        )
    }

    /// Connect WebSocket
    async fn connect_websocket(&self) -> Result<(), ClientError> {
        let mut ws = self.websocket.write().await;

        if ws.is_some() {
            return Ok(());
        }

        let ws_url = self.config.deployment_url.clone();
        let ws_url = ws_url.replacen("http", "ws", 1) + "/sync";

        let token = self.get_auth_token().await?;
        let url = Url::parse_with_params(&ws_url, &[("token", token)])?;

        let (ws_stream, _) = connect_async(url).await?;

        let connection = WebSocketConnection::new(
            ws_stream,
            self.config.websocket.clone(),
            self.subscription_manager.clone(),
        );

        *ws = Some(connection);
        Ok(())
    }
}

/// Client builder for ergonomic configuration
pub struct ClientBuilder {
    config: ClientConfig,
}

impl Default for ClientBuilder {
    fn default() -> Self {
        Self {
            config: ClientConfig::default(),
        }
    }
}

impl ClientBuilder {
    pub fn deployment_url(mut self, url: impl Into<String>) -> Self {
        self.config.deployment_url = url.into();
        self
    }

    pub fn auth_token(mut self, token: impl Into<String>) -> Self {
        self.config.auth = AuthConfig::Token(token.into());
        self
    }

    pub fn auth_provider(mut self, provider: Arc<dyn TokenProvider>) -> Self {
        self.config.auth = AuthConfig::Provider(provider);
        self
    }

    pub fn timeout(mut self, timeout: Duration) -> Self {
        self.config.timeout = timeout;
        self
    }

    pub fn pool_size(mut self, size: usize) -> Self {
        self.config.pool_size = size;
        self
    }

    pub fn websocket_enabled(mut self, enabled: bool) -> Self {
        self.config.websocket.enabled = enabled;
        self
    }

    pub fn auto_reconnect(mut self, enabled: bool) -> Self {
        self.config.websocket.auto_reconnect = enabled;
        self
    }

    pub fn max_retries(mut self, max: u32) -> Self {
        self.config.retry.max_attempts = max;
        self
    }

    pub fn build(self) -> Result<OrbitClient, ClientError> {
        OrbitClient::new(self.config)
    }
}

/// Request types
#[derive(Serialize)]
struct QueryRequest {
    path: String,
    args: serde_json::Value,
}

#[derive(Serialize)]
struct MutationRequest {
    path: String,
    args: serde_json::Value,
}

#[derive(Serialize)]
struct ActionRequest {
    path: String,
    args: serde_json::Value,
}

/// Response types
#[derive(Deserialize)]
#[serde(tag = "status")]
enum ApiResponse<T> {
    #[serde(rename = "success")]
    Success { data: T },
    #[serde(rename = "error")]
    Error { error: ApiError },
}

#[derive(Deserialize, Debug)]
pub struct ApiError {
    pub code: String,
    pub message: String,
    #[serde(default)]
    pub details: Option<serde_json::Value>,
}
```

## Subscriptions

```rust
/// Real-time subscription
pub struct Subscription<T> {
    id: String,
    receiver: mpsc::Receiver<Result<T, SubscriptionError>>,
    subscription_manager: Arc<SubscriptionManager>,
    _phantom: std::marker::PhantomData<T>,
}

impl<T: DeserializeOwned> Subscription<T> {
    /// Receive the next update
    pub async fn next(&mut self) -> Option<Result<T, SubscriptionError>> {
        self.receiver.recv().await
    }

    /// Get subscription ID
    pub fn id(&self) -> &str {
        &self.id
    }

    /// Unsubscribe and close the channel
    pub async fn unsubscribe(self) {
        self.subscription_manager.unsubscribe(&self.id).await;
    }
}

/// Subscription manager
pub struct SubscriptionManager {
    subscriptions: RwLock<HashMap<String, SubscriptionState>>,
    message_tx: mpsc::Sender<WebSocketMessage>,
}

struct SubscriptionState {
    path: String,
    args_hash: String,
    result_tx: mpsc::Sender<Result<serde_json::Value, SubscriptionError>>,
}

impl SubscriptionManager {
    fn new() -> Self {
        let (tx, _) = mpsc::channel(1000);
        Self {
            subscriptions: RwLock::new(HashMap::new()),
            message_tx: tx,
        }
    }

    async fn subscribe<Args: Serialize>(
        &self,
        path: &str,
        args: Args,
        result_tx: mpsc::Sender<Result<serde_json::Value, SubscriptionError>>,
    ) -> Result<String, ClientError> {
        let args_hash = Self::hash_args(&args)?;
        let id = format!("{}:{}", path, args_hash);

        let mut subscriptions = self.subscriptions.write().await;

        subscriptions.insert(
            id.clone(),
            SubscriptionState {
                path: path.to_string(),
                args_hash,
                result_tx,
            },
        );

        Ok(id)
    }

    async fn unsubscribe(&self, id: &str) {
        let mut subscriptions = self.subscriptions.write().await;
        subscriptions.remove(id);
    }

    fn hash_args<Args: Serialize>(args: &Args) -> Result<String, ClientError> {
        let canonical = json_canon::to_string(args)?;
        let hash = sha2::Sha256::digest(canonical.as_bytes());
        Ok(hex::encode(hash))
    }
}

/// WebSocket connection handler
struct WebSocketConnection {
    config: WebSocketConfig,
    subscription_manager: Arc<SubscriptionManager>,
}

impl WebSocketConnection {
    fn new(
        ws_stream: WebSocketStream<MaybeTlsStream<TcpStream>>,
        config: WebSocketConfig,
        subscription_manager: Arc<SubscriptionManager>,
    ) -> Self {
        let connection = Self {
            config,
            subscription_manager,
        };

        // Spawn read/write loops
        connection.spawn_handler(ws_stream);

        connection
    }

    fn spawn_handler(&self, mut ws_stream: WebSocketStream<MaybeTlsStream<TcpStream>>) {
        let subscription_manager = self.subscription_manager.clone();
        let config = self.config.clone();

        tokio::spawn(async move {
            let mut heartbeat_interval = tokio::time::interval(config.heartbeat_interval);

            loop {
                tokio::select! {
                    msg = ws_stream.next() => {
                        match msg {
                            Some(Ok(Message::Text(text))) => {
                                // Handle incoming message
                                if let Err(e) = Self::handle_message(&text, &subscription_manager).await {
                                    tracing::error!("Failed to handle message: {}", e);
                                }
                            }
                            Some(Ok(Message::Close(_))) => {
                                tracing::info!("WebSocket closed");
                                break;
                            }
                            Some(Err(e)) => {
                                tracing::error!("WebSocket error: {}", e);
                                break;
                            }
                            _ => {}
                        }
                    }
                    _ = heartbeat_interval.tick() => {
                        // Send heartbeat
                        if let Err(e) = ws_stream.send(Message::Ping(vec![])).await {
                            tracing::error!("Failed to send heartbeat: {}", e);
                            break;
                        }
                    }
                }
            }

            // Handle reconnect if enabled
            if config.auto_reconnect {
                // Reconnect logic would go here
            }
        });
    }

    async fn handle_message(
        text: &str,
        subscription_manager: &SubscriptionManager,
    ) -> Result<(), ClientError> {
        let message: WebSocketMessage = serde_json::from_str(text)?;

        match message {
            WebSocketMessage::Transition { subscription_id, data } => {
                let subscriptions = subscription_manager.subscriptions.read().await;
                if let Some(sub) = subscriptions.get(&subscription_id) {
                    let _ = sub.result_tx.send(Ok(data)).await;
                }
            }
            WebSocketMessage::Error { subscription_id, error } => {
                let subscriptions = subscription_manager.subscriptions.read().await;
                if let Some(sub) = subscriptions.get(&subscription_id) {
                    let _ = sub.result_tx.send(Err(SubscriptionError::Server(error))).await;
                }
            }
            _ => {}
        }

        Ok(())
    }
}

/// WebSocket message types
#[derive(Serialize, Deserialize, Debug)]
#[serde(tag = "type")]
enum WebSocketMessage {
    #[serde(rename = "connect")]
    Connect { client_id: String },
    #[serde(rename = "subscribe")]
    Subscribe { subscription_id: String, path: String, args: serde_json::Value },
    #[serde(rename = "unsubscribe")]
    Unsubscribe { subscription_id: String },
    #[serde(rename = "transition")]
    Transition { subscription_id: String, data: serde_json::Value },
    #[serde(rename = "error")]
    Error { subscription_id: String, error: String },
    #[serde(rename = "ping")]
    Ping,
    #[serde(rename = "pong")]
    Pong,
}

/// Subscription errors
#[derive(Debug, thiserror::Error)]
pub enum SubscriptionError {
    #[error("Server error: {0}")]
    Server(String),
    #[error("Connection lost")]
    ConnectionLost,
    #[error("Subscription closed")]
    SubscriptionClosed,
    #[error("Deserialization error: {0}")]
    Deserialization(#[from] serde_json::Error),
}
```

## Typed API

```rust
/// Macro for generating typed function clients
#[macro_export]
macro_rules! generate_api {
    (
        $mod_name:ident {
            $(
                $(#[$meta:meta])*
                $vis:vis fn $name:ident($($arg_name:ident: $arg_ty:ty),*) -> $ret:ty;
            )*
        }
    ) => {
        pub mod $mod_name {
            use super::*;

            pub struct Client {
                inner: OrbitClient,
            }

            impl Client {
                pub fn new(client: OrbitClient) -> Self {
                    Self { inner: client }
                }

                $(
                    $(#[$meta])*
                    $vis async fn $name(
                        &self,
                        $($arg_name: $arg_ty),*
                    ) -> Result<$ret, ClientError> {
                        let path = concat!(stringify!($mod_name), ":", stringify!($name));
                        let args = serde_json::json!({
                            $(stringify!($arg_name): $arg_name),*
                        });
                        self.inner.query(path, args).await
                    }
                )*
            }
        }
    };
}

/// Example generated API
pub mod projects {
    use super::*;

    pub struct Client {
        inner: OrbitClient,
    }

    impl Client {
        pub fn new(client: OrbitClient) -> Self {
            Self { inner: client }
        }

        /// List projects
        pub async fn list(&self, limit: Option<u32>) -> Result<Vec<Project>, ClientError> {
            self.inner.query("projects:list", serde_json::json!({
                "limit": limit
            })).await
        }

        /// Get a single project
        pub async fn get(&self, id: &str) -> Result<Option<Project>, ClientError> {
            self.inner.query("projects:get", serde_json::json!({
                "id": id
            })).await
        }

        /// Create a project
        pub async fn create(&self, name: &str, description: Option<&str>) -> Result<Project, ClientError> {
            self.inner.mutation("projects:create", serde_json::json!({
                "name": name,
                "description": description
            })).await
        }

        /// Subscribe to project updates
        pub async fn subscribe(&self, id: &str) -> Result<Subscription<Project>, ClientError> {
            self.inner.subscribe("projects:get", serde_json::json!({
                "id": id
            })).await
        }
    }
}

/// Example data types
#[derive(Debug, Clone, Deserialize, Serialize)]
pub struct Project {
    pub id: String,
    pub name: String,
    pub description: Option<String>,
    pub created_at: String,
    pub updated_at: String,
}

#[derive(Debug, Clone, Deserialize, Serialize)]
pub struct User {
    pub id: String,
    pub email: String,
    pub name: Option<String>,
    pub avatar_url: Option<String>,
}
```

## Error Types

```rust
/// Client errors
#[derive(Debug, thiserror::Error)]
pub enum ClientError {
    #[error("HTTP request failed: {0}")]
    HttpRequest(#[from] reqwest::Error),

    #[error("HTTP error {0}: {1}")]
    Http(StatusCode, String),

    #[error("API error: {0:?}")]
    Api(ApiError),

    #[error("Unauthorized")]
    Unauthorized,

    #[error("Rate limited (retry after {0:?} seconds)")]
    RateLimited(Option<u64>),

    #[error("Authentication error: {0}")]
    Auth(#[source] AuthError),

    #[error("WebSocket disabled")]
    WebSocketDisabled,

    #[error("WebSocket error: {0}")]
    WebSocket(#[from] tokio_tungstenite::tungstenite::Error),

    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),

    #[error("URL parse error: {0}")]
    UrlParse(#[from] url::ParseError),

    #[error("Max retries exceeded")]
    MaxRetriesExceeded,

    #[error("Invalid argument: {0}")]
    InvalidArgument(String),

    #[error("Connection lost")]
    ConnectionLost,
}

/// Authentication errors
#[derive(Debug, thiserror::Error)]
pub enum AuthError {
    #[error("Token refresh failed: {0}")]
    TokenRefresh(String),

    #[error("Invalid credentials")]
    InvalidCredentials,

    #[error("Token expired")]
    TokenExpired,
}
```

## Usage Examples

```rust
use orbit_sdk::{OrbitClient, ClientBuilder};
use std::sync::Arc;
use std::time::Duration;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create client with builder
    let client = ClientBuilder::default()
        .deployment_url("https://myapp.orbit.dev")
        .auth_token("my-api-token")
        .timeout(Duration::from_secs(30))
        .pool_size(10)
        .websocket_enabled(true)
        .auto_reconnect(true)
        .max_retries(3)
        .build()?;

    // Execute a query
    let projects: Vec<Project> = client
        .query("projects:list", serde_json::json!({"limit": 20}))
        .await?;

    println!("Found {} projects", projects.len());

    // Execute a mutation
    let new_project: Project = client
        .mutation("projects:create", serde_json::json!({
            "name": "My New Project",
            "description": "A test project"
        }))
        .await?;

    println!("Created project: {:?}", new_project);

    // Execute an action with idempotency
    let report: Report = client
        .action(
            "reports:generate",
            serde_json::json!({"project_id": new_project.id}),
            Some(uuid::Uuid::new_v4().to_string()),
        )
        .await?;

    // Subscribe to real-time updates
    let mut subscription = client
        .subscribe::<Project>("projects:get", serde_json::json!({"id": &new_project.id}))
        .await?;

    // Receive updates
    while let Some(result) = subscription.next().await {
        match result {
            Ok(project) => println!("Project updated: {:?}", project),
            Err(e) => eprintln!("Subscription error: {}", e),
        }
    }

    // Cleanup
    subscription.unsubscribe().await;

    Ok(())
}

// Using the typed API
async fn use_typed_api(client: OrbitClient) -> Result<(), ClientError> {
    let projects = projects::Client::new(client);

    // List projects
    let list = projects.list(Some(10)).await?;

    // Get single project
    if let Some(project) = projects.get("proj_123").await? {
        println!("Project: {}", project.name);
    }

    // Create project
    let new = projects.create("New Project", Some("Description")).await?;

    // Subscribe to updates
    let mut sub = projects.subscribe(&new.id).await?;

    Ok(())
}

// Custom token provider for OAuth
struct OAuthTokenProvider {
    client_id: String,
    client_secret: String,
    token_url: String,
}

#[async_trait::async_trait]
impl TokenProvider for OAuthTokenProvider {
    async fn get_token(&self) -> Result<String, AuthError> {
        // Implement OAuth token fetch
        Ok("token".to_string())
    }

    async fn refresh_token(&self) -> Result<String, AuthError> {
        // Implement token refresh
        Ok("new-token".to_string())
    }
}

// Usage with custom provider
async fn with_oauth() -> Result<(), ClientError> {
    let provider = Arc::new(OAuthTokenProvider {
        client_id: "my-client".to_string(),
        client_secret: "my-secret".to_string(),
        token_url: "https://auth.example.com/token".to_string(),
    });

    let client = ClientBuilder::default()
        .deployment_url("https://myapp.orbit.dev")
        .auth_provider(provider)
        .build()?;

    Ok(())
}
```

## Cargo.toml

```toml
[package]
name = "orbit-sdk"
version = "0.1.0"
edition = "2021"
authors = ["Orbit Team <team@orbit.dev>"]
description = "Rust SDK for Orbit backend"
license = "MIT OR Apache-2.0"
repository = "https://github.com/orbit/orbit-sdk-rust"
keywords = ["orbit", "backend", "api", "websocket", "realtime"]
categories = ["api-bindings", "asynchronous", "web-programming"]

[dependencies]
# HTTP client
reqwest = { version = "0.11", features = ["json", "rustls-tls"], default-features = false }

# WebSocket
tokio-tungstenite = { version = "0.21", features = ["rustls-tls-webpki-roots"] }

# Async runtime
tokio = { version = "1", features = ["sync", "time", "rt"] }
async-trait = "0.1"

# Serialization
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
json_canon = "0.1"

# Cryptography (for args hashing)
sha2 = "0.10"
hex = "0.4"

# URL parsing
url = "2.4"

# Error handling
thiserror = "1.0"

# Logging/tracing
tracing = "0.1"

# TypeMap for headers
http = "0.2"

[dev-dependencies]
tokio = { version = "1", features = ["full", "test-util"] }
tokio-test = "0.4"
wiremock = "0.6"

[features]
default = ["rustls"]
rustls = ["reqwest/rustls-tls", "tokio-tungstenite/rustls-tls-webpki-roots"]
native-tls = ["reqwest/native-tls", "tokio-tungstenite/native-tls"]
```

## Package Structure

```
ing-sdk/
├── Cargo.toml
├── src/
│   ├── lib.rs              # Public API exports
│   ├── client.rs           # OrbitClient implementation
│   ├── builder.rs          # ClientBuilder
│   ├── subscription.rs     # Subscription handling
│   ├── websocket.rs        # WebSocket connection
│   ├── auth.rs             # Authentication
│   ├── error.rs            # Error types
│   ├── typed.rs            # Typed API macros
│   └── types/
│       ├── mod.rs
│       ├── project.rs
│       └── user.rs
├── examples/
│   ├── basic.rs
│   ├── subscriptions.rs
│   └── oauth.rs
└── tests/
    ├── integration_tests.rs
    └── mock_server.rs
```

---

## Testing

### Test Coverage Targets

| Type | Target |
|------|--------|
| Unit tests | 85%+ |
| Integration tests | 100% of public API |
| WebSocket tests | All message types |
| Error handling | All error paths |

### Test Requirements

| ID | Description | Priority |
|----|-------------|----------|
| SDK-001 | Client builder creates valid configuration | Required |
| SDK-002 | HTTP query executes successfully | Required |
| SDK-003 | HTTP mutation executes successfully | Required |
| SDK-004 | HTTP action with retry on failure | Required |
| SDK-005 | Idempotency key sent for actions | Required |
| SDK-006 | WebSocket connects with auth token | Required |
| SDK-007 | Subscription receives transitions | Required |
| SDK-008 | Subscription handles server errors | Required |
| SDK-009 | WebSocket reconnects on disconnect | Required |
| SDK-010 | Heartbeat keeps connection alive | Required |
| SDK-011 | Token provider refreshes expired tokens | Required |
| SDK-012 | Static token auth works | Required |
| SDK-013 | No auth mode bypasses token | Required |
| SDK-014 | Retry with exponential backoff | Required |
| SDK-015 | Rate limit handling with Retry-After | Required |
| SDK-016 | Unauthorized error handling | Required |
| SDK-017 | Connection pool reuse | Required |
| SDK-018 | Timeout handling | Required |
| SDK-019 | Args hashing for subscription IDs | Required |
| SDK-020 | Typed API macro generates correct paths | Required |
| SDK-021 | Deserialization of response types | Required |
| SDK-022 | Error propagation from server | Required |
| SDK-023 | Subscription unsubscribe cleanup | Required |
| SDK-024 | Concurrent subscriptions multiplexed | Required |

### Test Vectors

**Args Hashing:**
```rust
// Same args should produce same hash
let args1 = json!({"id": "123", "limit": 10});
let args2 = json!({"limit": 10, "id": "123"});  // Different order
assert_eq!(hash_args(&args1), hash_args(&args2));  // Canonical form
```

**Retry Logic:**
```rust
// Should retry on: 408, 429, 500, 502, 503, 504
// Should NOT retry on: 400, 401, 404, 422
```

**WebSocket Message Parsing:**
```json
{"type": "transition", "subscription_id": "sub:abc123", "data": {"field": "value"}}
{"type": "error", "subscription_id": "sub:abc123", "error": "Query failed"}
{"type": "ping"}
```

### Mock Server Implementation

```rust
#[cfg(test)]
mod mock_server {
    use wiremock::{MockServer, Mock, ResponseTemplate};
    use wiremock::matchers::{method, path, header, body_json};

    pub struct OrbitMockServer {
        server: MockServer,
    }

    impl OrbitMockServer {
        pub async fn new() -> Self {
            let server = MockServer::start().await;
            Self { server }
        }

        pub fn base_url(&self) -> String {
            self.server.uri()
        }

        pub async fn mock_query_ok<T: Serialize>(&self, path: &str, response: T) {
            Mock::given(method("POST"))
                .and(path("/api/query"))
                .and(body_json(json!({"path": path})))
                .respond_with(
                    ResponseTemplate::new(200)
                        .set_body_json(json!({"status": "success", "data": response}))
                )
                .mount(&self.server)
                .await;
        }

        pub async fn mock_auth_failure(&self) {
            Mock::given(method("POST"))
                .respond_with(ResponseTemplate::new(401))
                .mount(&self.server)
                .await;
        }

        pub async fn mock_rate_limit(&self, retry_after: u64) {
            Mock::given(method("POST"))
                .respond_with(
                    ResponseTemplate::new(429)
                        .insert_header("Retry-After", retry_after.to_string().as_str())
                )
                .mount(&self.server)
                .await;
        }
    }
}
```

### Example Unit Test

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use mock_server::OrbitMockServer;

    #[tokio::test]
    async fn test_query_success() {
        let mock = OrbitMockServer::new().await;
        mock.mock_query_ok("test:get", json!({"id": "123"})).await;

        let client = ClientBuilder::default()
            .deployment_url(mock.base_url())
            .build()
            .unwrap();

        let result: serde_json::Value = client
            .query("test:get", json!({}))
            .await
            .unwrap();

        assert_eq!(result["id"], "123");
    }

    #[tokio::test]
    async fn test_retry_on_503() {
        let mock = OrbitMockServer::new().await;
        // First call fails, second succeeds
        mock.mock_sequence(vec![
            ResponseTemplate::new(503),
            ResponseTemplate::new(200).set_body_json(json!({"status": "success", "data": {}})),
        ]).await;

        let client = ClientBuilder::default()
            .deployment_url(mock.base_url())
            .max_retries(2)
            .build()
            .unwrap();

        let result: Result<serde_json::Value, _> = client
            .action("test:action", json!({}), None)
            .await;

        assert!(result.is_ok());
    }

    #[test]
    fn test_args_hashing_consistency() {
        let args1 = json!({"b": 2, "a": 1});
        let args2 = json!({"a": 1, "b": 2});

        let hash1 = SubscriptionManager::hash_args(&args1).unwrap();
        let hash2 = SubscriptionManager::hash_args(&args2).unwrap();

        assert_eq!(hash1, hash2);  // Canonical JSON form
    }
}
```

### Integration Test Setup

```rust
// tests/integration_tests.rs
use orbit_sdk::{OrbitClient, ClientBuilder};

async fn create_test_client() -> OrbitClient {
    let url = std::env::var("TEST_DEPLOYMENT_URL")
        .expect("TEST_DEPLOYMENT_URL env var required");
    let token = std::env::var("TEST_AUTH_TOKEN")
        .expect("TEST_AUTH_TOKEN env var required");

    ClientBuilder::default()
        .deployment_url(url)
        .auth_token(token)
        .build()
        .expect("Failed to create client")
}

#[tokio::test]
async fn integration_query_roundtrip() {
    let client = create_test_client().await;

    // Assumes a test function exists on the backend
    let result: serde_json::Value = client
        .query("test:echo", json!({"message": "hello"}))
        .await
        .expect("Query failed");

    assert_eq!(result["message"], "hello");
}

#[tokio::test]
async fn integration_subscription_receives_updates() {
    let client = create_test_client().await;

    let mut sub = client
        .subscribe::<serde_json::Value>("test:counter", json!({"start": 0}))
        .await
        .expect("Subscribe failed");

    // Should receive at least one update
    let update = tokio::time::timeout(
        Duration::from_secs(5),
        sub.next()
    ).await
        .expect("Timeout waiting for update")
        .expect("Subscription closed")
        .expect("Server error");

    assert!(update.get("value").is_some());
}
```
