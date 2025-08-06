# 第16章 Web开发

## 16.1 HTTP基础

### 16.1.1 简单HTTP服务器
```rust
use std::io::prelude::*;
use std::net::{TcpListener, TcpStream};
use std::fs;

fn handle_connection(mut stream: TcpStream) {
    let mut buffer = [0; 1024];
    stream.read(&mut buffer).unwrap();
    
    let get = b"GET / HTTP/1.1\r\n";
    let sleep = b"GET /sleep HTTP/1.1\r\n";
    
    let (status_line, filename) = if buffer.starts_with(get) {
        ("HTTP/1.1 200 OK", "hello.html")
    } else if buffer.starts_with(sleep) {
        std::thread::sleep(std::time::Duration::from_secs(5));
        ("HTTP/1.1 200 OK", "hello.html")
    } else {
        ("HTTP/1.1 404 NOT FOUND", "404.html")
    };
    
    let contents = fs::read_to_string(filename).unwrap_or_else(|_| {
        "<html><body><h1>Hello, World!</h1></body></html>".to_string()
    });
    
    let response = format!(
        "{}\r\nContent-Length: {}\r\n\r\n{}",
        status_line,
        contents.len(),
        contents
    );
    
    stream.write(response.as_bytes()).unwrap();
    stream.flush().unwrap();
}

fn main() {
    let listener = TcpListener::bind("127.0.0.1:7878").unwrap();
    println!("Server running on http://127.0.0.1:7878");
    
    for stream in listener.incoming() {
        let stream = stream.unwrap();
        
        std::thread::spawn(|| {
            handle_connection(stream);
        });
    }
}
```

## 16.2 使用Warp框架

### 16.2.1 基本设置
```toml
[dependencies]
warp = "0.3"
tokio = { version = "1.0", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

### 16.2.2 基本路由
```rust
use warp::Filter;
use serde::{Deserialize, Serialize};
use std::collections::HashMap;

#[derive(Debug, Deserialize, Serialize, Clone)]
struct User {
    id: u64,
    name: String,
    email: String,
}

// 静态路由
fn hello() -> impl Filter<Extract = impl warp::Reply, Error = warp::Rejection> + Clone {
    warp::path("hello")
        .and(warp::path::end())
        .map(|| "Hello, World!")
}

// 路径参数
fn hello_name() -> impl Filter<Extract = impl warp::Reply, Error = warp::Rejection> + Clone {
    warp::path!("hello" / String)
        .map(|name| format!("Hello, {}!", name))
}

// JSON响应
fn get_user() -> impl Filter<Extract = impl warp::Reply, Error = warp::Rejection> + Clone {
    warp::path!("users" / u64)
        .map(|id| {
            let user = User {
                id,
                name: format!("User {}", id),
                email: format!("user{}@example.com", id),
            };
            warp::reply::json(&user)
        })
}

// POST请求处理
fn create_user() -> impl Filter<Extract = impl warp::Reply, Error = warp::Rejection> + Clone {
    warp::path("users")
        .and(warp::post())
        .and(warp::body::json())
        .map(|user: User| {
            println!("Creating user: {:?}", user);
            warp::reply::with_status("User created", warp::http::StatusCode::CREATED)
        })
}

#[tokio::main]
async fn main() {
    let routes = hello()
        .or(hello_name())
        .or(get_user())
        .or(create_user());
    
    println!("Server starting on http://127.0.0.1:3030");
    warp::serve(routes)
        .run(([127, 0, 0, 1], 3030))
        .await;
}
```

## 16.3 RESTful API

### 16.3.1 完整的CRUD API
```rust
use warp::{Filter, Rejection, Reply};
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use std::sync::{Arc, Mutex};
use tokio::sync::RwLock;

#[derive(Debug, Deserialize, Serialize, Clone)]
struct User {
    id: Option<u64>,
    name: String,
    email: String,
}

#[derive(Debug, Deserialize, Serialize)]
struct CreateUser {
    name: String,
    email: String,
}

type Users = Arc<RwLock<HashMap<u64, User>>>;

// 获取所有用户
async fn get_users(users: Users) -> Result<impl Reply, Rejection> {
    let users = users.read().await;
    let users_list: Vec<User> = users.values().cloned().collect();
    Ok(warp::reply::json(&users_list))
}

// 获取单个用户
async fn get_user(id: u64, users: Users) -> Result<impl Reply, Rejection> {
    let users = users.read().await;
    match users.get(&id) {
        Some(user) => Ok(warp::reply::json(user)),
        None => Err(warp::reject::not_found()),
    }
}

// 创建用户
async fn create_user(create_user: CreateUser, users: Users) -> Result<impl Reply, Rejection> {
    let mut users = users.write().await;
    let id = users.len() as u64 + 1;
    let user = User {
        id: Some(id),
        name: create_user.name,
        email: create_user.email,
    };
    users.insert(id, user.clone());
    Ok(warp::reply::with_status(
        warp::reply::json(&user),
        warp::http::StatusCode::CREATED,
    ))
}

// 更新用户
async fn update_user(id: u64, user: CreateUser, users: Users) -> Result<impl Reply, Rejection> {
    let mut users = users.write().await;
    match users.get_mut(&id) {
        Some(existing_user) => {
            existing_user.name = user.name;
            existing_user.email = user.email;
            Ok(warp::reply::json(existing_user))
        }
        None => Err(warp::reject::not_found()),
    }
}

// 删除用户
async fn delete_user(id: u64, users: Users) -> Result<impl Reply, Rejection> {
    let mut users = users.write().await;
    match users.remove(&id) {
        Some(_) => Ok(warp::reply::with_status(
            "User deleted",
            warp::http::StatusCode::NO_CONTENT,
        )),
        None => Err(warp::reject::not_found()),
    }
}

// 过滤器组合
fn with_users(users: Users) -> impl Filter<Extract = (Users,), Error = std::convert::Infallible> + Clone {
    warp::any().map(move || users.clone())
}

#[tokio::main]
async fn main() {
    let users: Users = Arc::new(RwLock::new(HashMap::new()));

    // GET /users
    let get_users = warp::path!("users")
        .and(warp::get())
        .and(with_users(users.clone()))
        .and_then(get_users);

    // GET /users/:id
    let get_user = warp::path!("users" / u64)
        .and(warp::get())
        .and(with_users(users.clone()))
        .and_then(get_user);

    // POST /users
    let create_user = warp::path!("users")
        .and(warp::post())
        .and(warp::body::json())
        .and(with_users(users.clone()))
        .and_then(create_user);

    // PUT /users/:id
    let update_user = warp::path!("users" / u64)
        .and(warp::put())
        .and(warp::body::json())
        .and(with_users(users.clone()))
        .and_then(update_user);

    // DELETE /users/:id
    let delete_user = warp::path!("users" / u64)
        .and(warp::delete())
        .and(with_users(users.clone()))
        .and_then(delete_user);

    let routes = get_users
        .or(get_user)
        .or(create_user)
        .or(update_user)
        .or(delete_user)
        .with(warp::cors().allow_any_origin());

    println!("Server starting on http://127.0.0.1:3030");
    warp::serve(routes)
        .run(([127, 0, 0, 1], 3030))
        .await;
}
```

## 16.4 中间件和错误处理

### 16.4.1 自定义错误处理
```rust
use warp::{Filter, Rejection, Reply};
use serde::Serialize;

#[derive(Debug)]
struct CustomError {
    message: String,
}

impl warp::reject::Reject for CustomError {}

#[derive(Serialize)]
struct ErrorResponse {
    message: String,
}

async fn handle_rejection(err: Rejection) -> Result<impl Reply, std::convert::Infallible> {
    let code;
    let message;

    if err.is_not_found() {
        code = warp::http::StatusCode::NOT_FOUND;
        message = "Not Found";
    } else if let Some(_) = err.find::<warp::filters::body::BodyDeserializeError>() {
        code = warp::http::StatusCode::BAD_REQUEST;
        message = "Invalid Body";
    } else if let Some(custom_error) = err.find::<CustomError>() {
        code = warp::http::StatusCode::BAD_REQUEST;
        message = &custom_error.message;
    } else {
        eprintln!("unhandled rejection: {:?}", err);
        code = warp::http::StatusCode::INTERNAL_SERVER_ERROR;
        message = "Internal Server Error";
    }

    let json = warp::reply::json(&ErrorResponse {
        message: message.into(),
    });

    Ok(warp::reply::with_status(json, code))
}

// 日志中间件
fn with_logging() -> impl Filter<Extract = (), Error = std::convert::Infallible> + Clone {
    warp::log::custom(|info| {
        println!(
            "{} {} {} {}ms",
            info.method(),
            info.path(),
            info.status(),
            info.elapsed().as_millis()
        );
    })
}

#[tokio::main]
async fn main() {
    let hello = warp::path("hello")
        .map(|| "Hello, World!");

    let routes = hello
        .with(with_logging())
        .recover(handle_rejection);

    warp::serve(routes)
        .run(([127, 0, 0, 1], 3030))
        .await;
}
```

## 16.5 数据库集成

### 16.5.1 使用SQLx
```toml
[dependencies]
warp = "0.3"
tokio = { version = "1.0", features = ["full"] }
sqlx = { version = "0.7", features = ["runtime-tokio-rustls", "postgres", "chrono", "uuid"] }
serde = { version = "1.0", features = ["derive"] }
uuid = { version = "1.0", features = ["v4", "serde"] }
chrono = { version = "0.4", features = ["serde"] }
```

```rust
use warp::{Filter, Rejection, Reply};
use sqlx::{PgPool, Row};
use serde::{Deserialize, Serialize};
use uuid::Uuid;

#[derive(Debug, Serialize, Deserialize)]
struct User {
    id: Uuid,
    name: String,
    email: String,
    created_at: chrono::DateTime<chrono::Utc>,
}

#[derive(Debug, Deserialize)]
struct CreateUser {
    name: String,
    email: String,
}

// 获取所有用户
async fn get_users(pool: PgPool) -> Result<impl Reply, Rejection> {
    let users = sqlx::query_as!(
        User,
        "SELECT id, name, email, created_at FROM users ORDER BY created_at DESC"
    )
    .fetch_all(&pool)
    .await
    .map_err(|_| warp::reject::reject())?;

    Ok(warp::reply::json(&users))
}

// 创建用户
async fn create_user(user: CreateUser, pool: PgPool) -> Result<impl Reply, Rejection> {
    let id = Uuid::new_v4();
    let now = chrono::Utc::now();

    let user = sqlx::query_as!(
        User,
        "INSERT INTO users (id, name, email, created_at) VALUES ($1, $2, $3, $4) RETURNING *",
        id,
        user.name,
        user.email,
        now
    )
    .fetch_one(&pool)
    .await
    .map_err(|_| warp::reject::reject())?;

    Ok(warp::reply::with_status(
        warp::reply::json(&user),
        warp::http::StatusCode::CREATED,
    ))
}

fn with_db(pool: PgPool) -> impl Filter<Extract = (PgPool,), Error = std::convert::Infallible> + Clone {
    warp::any().map(move || pool.clone())
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 连接数据库
    let database_url = std::env::var("DATABASE_URL")
        .expect("DATABASE_URL must be set");
    let pool = PgPool::connect(&database_url).await?;

    // 运行迁移
    sqlx::migrate!("./migrations").run(&pool).await?;

    // 路由
    let get_users = warp::path!("users")
        .and(warp::get())
        .and(with_db(pool.clone()))
        .and_then(get_users);

    let create_user = warp::path!("users")
        .and(warp::post())
        .and(warp::body::json())
        .and(with_db(pool.clone()))
        .and_then(create_user);

    let routes = get_users.or(create_user);

    println!("Server starting on http://127.0.0.1:3030");
    warp::serve(routes)
        .run(([127, 0, 0, 1], 3030))
        .await;

    Ok(())
}
```

## 16.6 WebSocket支持

### 16.6.1 WebSocket服务器
```rust
use warp::{Filter, ws::{Message, WebSocket}};
use futures_util::{StreamExt, SinkExt};
use tokio::sync::broadcast;

async fn websocket_handler(ws: WebSocket, tx: broadcast::Sender<String>) {
    let (mut ws_tx, mut ws_rx) = ws.split();
    let mut rx = tx.subscribe();

    // 处理接收到的消息
    let tx_clone = tx.clone();
    let receive_task = tokio::spawn(async move {
        while let Some(result) = ws_rx.next().await {
            match result {
                Ok(msg) => {
                    if let Ok(text) = msg.to_str() {
                        println!("Received: {}", text);
                        let _ = tx_clone.send(text.to_string());
                    }
                }
                Err(e) => {
                    eprintln!("WebSocket error: {}", e);
                    break;
                }
            }
        }
    });

    // 转发广播消息
    let broadcast_task = tokio::spawn(async move {
        while let Ok(msg) = rx.recv().await {
            if ws_tx.send(Message::text(msg)).await.is_err() {
                break;
            }
        }
    });

    // 等待任一任务完成
    tokio::select! {
        _ = receive_task => {},
        _ = broadcast_task => {},
    }
}

#[tokio::main]
async fn main() {
    let (tx, _) = broadcast::channel(100);

    let websocket = warp::path("ws")
        .and(warp::ws())
        .and(warp::any().map(move || tx.clone()))
        .map(|ws: warp::ws::Ws, tx| {
            ws.on_upgrade(move |socket| websocket_handler(socket, tx))
        });

    let routes = websocket;

    println!("WebSocket server starting on ws://127.0.0.1:3030/ws");
    warp::serve(routes)
        .run(([127, 0, 0, 1], 3030))
        .await;
}
```

## 16.7 实践练习

### 练习1：博客API
```rust
use warp::{Filter, Rejection, Reply};
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use std::sync::{Arc, Mutex};
use uuid::Uuid;

#[derive(Debug, Serialize, Deserialize, Clone)]
struct Post {
    id: Uuid,
    title: String,
    content: String,
    author: String,
    created_at: chrono::DateTime<chrono::Utc>,
    updated_at: chrono::DateTime<chrono::Utc>,
}

#[derive(Debug, Deserialize)]
struct CreatePost {
    title: String,
    content: String,
    author: String,
}

type Posts = Arc<Mutex<HashMap<Uuid, Post>>>;

async fn get_posts(posts: Posts) -> Result<impl Reply, Rejection> {
    let posts = posts.lock().unwrap();
    let posts_list: Vec<Post> = posts.values().cloned().collect();
    Ok(warp::reply::json(&posts_list))
}

async fn create_post(create_post: CreatePost, posts: Posts) -> Result<impl Reply, Rejection> {
    let mut posts = posts.lock().unwrap();
    let id = Uuid::new_v4();
    let now = chrono::Utc::now();
    
    let post = Post {
        id,
        title: create_post.title,
        content: create_post.content,
        author: create_post.author,
        created_at: now,
        updated_at: now,
    };
    
    posts.insert(id, post.clone());
    Ok(warp::reply::with_status(
        warp::reply::json(&post),
        warp::http::StatusCode::CREATED,
    ))
}

fn with_posts(posts: Posts) -> impl Filter<Extract = (Posts,), Error = std::convert::Infallible> + Clone {
    warp::any().map(move || posts.clone())
}

#[tokio::main]
async fn main() {
    let posts: Posts = Arc::new(Mutex::new(HashMap::new()));

    let get_posts = warp::path!("posts")
        .and(warp::get())
        .and(with_posts(posts.clone()))
        .and_then(get_posts);

    let create_post = warp::path!("posts")
        .and(warp::post())
        .and(warp::body::json())
        .and(with_posts(posts.clone()))
        .and_then(create_post);

    let routes = get_posts.or(create_post);

    println!("Blog API server starting on http://127.0.0.1:3030");
    warp::serve(routes)
        .run(([127, 0, 0, 1], 3030))
        .await;
}
```

---

**下一章预告**：第17章将学习系统编程，包括操作系统接口、进程管理和底层编程。
