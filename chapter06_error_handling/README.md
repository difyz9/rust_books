# 第6章 错误处理

## 6.1 错误处理概述

### 6.1.1 Rust 的错误处理哲学
Rust 将错误分为两个主要类别：
- **可恢复错误**：如文件未找到，可以向用户报告并重试操作
- **不可恢复错误**：如访问超出数组结尾的位置，通常是bug的症状

Rust 没有异常机制，而是使用：
- `Result<T, E>` 类型处理可恢复错误
- `panic!` 宏处理不可恢复错误

### 6.1.2 panic! 和不可恢复错误
```rust
fn main() {
    // 显式调用 panic!
    panic!("程序崩溃了！");
}

// 运行时会看到：
// thread 'main' panicked at '程序崩溃了！', src/main.rs:3:5
```

#### 使用 panic! 的 backtrace
```rust
fn main() {
    let v = vec![1, 2, 3];
    
    v[99]; // 这会引起 panic
}

// 设置环境变量查看完整堆栈跟踪：
// RUST_BACKTRACE=1 cargo run
```

#### 自定义 panic 行为
```toml
# Cargo.toml
[profile.release]
panic = 'abort'  # 在发布模式下直接中止而不是展开
```

## 6.2 Result 类型与可恢复错误

### 6.2.1 Result 枚举定义
```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}

use std::fs::File;

fn main() {
    let f = File::open("hello.txt");
    
    let f = match f {
        Ok(file) => file,
        Err(error) => {
            panic!("无法打开文件: {:?}", error);
        }
    };
}
```

### 6.2.2 匹配不同的错误
```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let f = File::open("hello.txt");
    
    let f = match f {
        Ok(file) => file,
        Err(error) => match error.kind() {
            ErrorKind::NotFound => match File::create("hello.txt") {
                Ok(fc) => fc,
                Err(e) => panic!("无法创建文件: {:?}", e),
            },
            other_error => {
                panic!("无法打开文件: {:?}", other_error)
            }
        },
    };
}
```

### 6.2.3 失败时 panic 的简写：unwrap 和 expect
```rust
use std::fs::File;

fn main() {
    // unwrap：如果 Result 是 Ok，返回值；如果是 Err，调用 panic!
    let f = File::open("hello.txt").unwrap();
    
    // expect：类似 unwrap，但可以提供自定义错误信息
    let f = File::open("hello.txt")
        .expect("hello.txt 应该被包含在这个项目中");
}
```

## 6.3 传播错误

### 6.3.1 手动传播错误
```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let f = File::open("hello.txt");
    
    let mut f = match f {
        Ok(file) => file,
        Err(e) => return Err(e),
    };
    
    let mut s = String::new();
    
    match f.read_to_string(&mut s) {
        Ok(_) => Ok(s),
        Err(e) => Err(e),
    }
}

fn main() {
    match read_username_from_file() {
        Ok(username) => println!("用户名: {}", username),
        Err(e) => println!("读取用户名失败: {}", e),
    }
}
```

### 6.3.2 ? 运算符简化错误传播
```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut f = File::open("hello.txt")?;  // 如果出错，自动返回错误
    let mut s = String::new();
    f.read_to_string(&mut s)?;  // 如果出错，自动返回错误
    Ok(s)
}

// 更简洁的版本
fn read_username_from_file_short() -> Result<String, io::Error> {
    let mut s = String::new();
    File::open("hello.txt")?.read_to_string(&mut s)?;
    Ok(s)
}

// 最简洁的版本
fn read_username_from_file_shortest() -> Result<String, io::Error> {
    std::fs::read_to_string("hello.txt")
}
```

### 6.3.3 ? 运算符的工作原理
```rust
// ? 运算符等价于这样的 match 表达式：
use std::fs::File;

fn open_file() -> Result<File, std::io::Error> {
    let f = File::open("hello.txt");
    
    let f = match f {
        Ok(file) => file,
        Err(e) => return Err(e),
    };
    
    Ok(f)
}

// 使用 ? 运算符的版本
fn open_file_with_question() -> Result<File, std::io::Error> {
    let f = File::open("hello.txt")?;
    Ok(f)
}
```

### 6.3.4 ? 运算符与 Option
```rust
fn last_char_of_first_line(text: &str) -> Option<char> {
    text.lines().next()?.chars().last()
}

fn main() {
    let text = "hello\nworld";
    println!("{:?}", last_char_of_first_line(text)); // Some('o')
    
    let empty = "";
    println!("{:?}", last_char_of_first_line(empty)); // None
}
```

## 6.4 自定义错误类型

### 6.4.1 简单的自定义错误
```rust
use std::fmt;

#[derive(Debug)]
struct MyError {
    details: String,
}

impl MyError {
    fn new(msg: &str) -> MyError {
        MyError {
            details: msg.to_string(),
        }
    }
}

impl fmt::Display for MyError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{}", self.details)
    }
}

impl std::error::Error for MyError {
    fn description(&self) -> &str {
        &self.details
    }
}

fn might_fail(should_fail: bool) -> Result<String, MyError> {
    if should_fail {
        Err(MyError::new("出错了！"))
    } else {
        Ok("成功！".to_string())
    }
}

fn main() {
    match might_fail(true) {
        Ok(msg) => println!("{}", msg),
        Err(e) => println!("错误: {}", e),
    }
}
```

### 6.4.2 枚举错误类型
```rust
use std::fmt;
use std::io;
use std::num;

#[derive(Debug)]
enum MyError {
    Io(io::Error),
    Parse(num::ParseIntError),
    Custom(String),
}

impl fmt::Display for MyError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            MyError::Io(err) => write!(f, "IO错误: {}", err),
            MyError::Parse(err) => write!(f, "解析错误: {}", err),
            MyError::Custom(msg) => write!(f, "自定义错误: {}", msg),
        }
    }
}

impl std::error::Error for MyError {}

impl From<io::Error> for MyError {
    fn from(error: io::Error) -> Self {
        MyError::Io(error)
    }
}

impl From<num::ParseIntError> for MyError {
    fn from(error: num::ParseIntError) -> Self {
        MyError::Parse(error)
    }
}

fn read_and_parse_file() -> Result<i32, MyError> {
    let content = std::fs::read_to_string("number.txt")?;  // 自动转换 io::Error
    let number: i32 = content.trim().parse()?;             // 自动转换 ParseIntError
    Ok(number)
}

fn main() {
    match read_and_parse_file() {
        Ok(number) => println!("数字是: {}", number),
        Err(e) => println!("错误: {}", e),
    }
}
```

### 6.4.3 使用 thiserror crate
```toml
# Cargo.toml
[dependencies]
thiserror = "1.0"
```

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum DataStoreError {
    #[error("数据序列化失败")]
    Serialization(#[from] serde_json::Error),
    
    #[error("IO操作失败: {message}")]
    Io { message: String },
    
    #[error("无效的数据格式: {0}")]
    InvalidFormat(String),
    
    #[error("连接超时")]
    Timeout,
    
    #[error("未知的数据存储错误")]
    Unknown,
}
```

## 6.5 错误处理最佳实践

### 6.5.1 何时使用 panic! vs Result
```rust
// 使用 panic! 的情况：
fn divide_by_zero() {
    let x = 10;
    let y = 0;
    
    if y == 0 {
        panic!("不能除以零！");  // 这是编程错误
    }
    
    println!("{}", x / y);
}

// 使用 Result 的情况：
fn safe_divide(x: f64, y: f64) -> Result<f64, String> {
    if y == 0.0 {
        Err("除数不能为零".to_string())  // 这是可恢复的错误
    } else {
        Ok(x / y)
    }
}

fn main() {
    match safe_divide(10.0, 2.0) {
        Ok(result) => println!("结果: {}", result),
        Err(e) => println!("错误: {}", e),
    }
}
```

### 6.5.2 组合错误处理
```rust
fn process_data() -> Result<String, Box<dyn std::error::Error>> {
    let data = std::fs::read_to_string("data.txt")?;
    let number: i32 = data.trim().parse()?;
    let result = number * 2;
    Ok(format!("处理结果: {}", result))
}

// 或者使用具体的错误类型
use std::fs;
use std::num::ParseIntError;
use std::io;

#[derive(Debug)]
enum ProcessError {
    Io(io::Error),
    Parse(ParseIntError),
}

impl From<io::Error> for ProcessError {
    fn from(error: io::Error) -> Self {
        ProcessError::Io(error)
    }
}

impl From<ParseIntError> for ProcessError {
    fn from(error: ParseIntError) -> Self {
        ProcessError::Parse(error)
    }
}

fn process_data_typed() -> Result<String, ProcessError> {
    let data = fs::read_to_string("data.txt")?;
    let number: i32 = data.trim().parse()?;
    let result = number * 2;
    Ok(format!("处理结果: {}", result))
}
```

### 6.5.3 错误处理链式调用
```rust
use std::fs::File;
use std::io::prelude::*;

fn read_and_process() -> Result<(), Box<dyn std::error::Error>> {
    let content = std::fs::read_to_string("input.txt")?
        .lines()
        .map(|line| line.trim())
        .filter(|line| !line.is_empty())
        .collect::<Vec<_>>()
        .join("\n");
    
    std::fs::write("output.txt", content)?;
    
    Ok(())
}
```

## 6.6 实践练习

### 练习1：配置文件解析器
```rust
use std::fs;
use std::collections::HashMap;
use std::num::ParseIntError;
use std::fmt;

#[derive(Debug)]
enum ConfigError {
    FileNotFound(String),
    ParseError(String),
    MissingKey(String),
    InvalidValue(String),
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            ConfigError::FileNotFound(path) => write!(f, "配置文件未找到: {}", path),
            ConfigError::ParseError(msg) => write!(f, "解析错误: {}", msg),
            ConfigError::MissingKey(key) => write!(f, "缺少必需的配置项: {}", key),
            ConfigError::InvalidValue(msg) => write!(f, "无效的配置值: {}", msg),
        }
    }
}

impl std::error::Error for ConfigError {}

struct Config {
    settings: HashMap<String, String>,
}

impl Config {
    fn from_file(path: &str) -> Result<Config, ConfigError> {
        let content = fs::read_to_string(path)
            .map_err(|_| ConfigError::FileNotFound(path.to_string()))?;
        
        let mut settings = HashMap::new();
        
        for (line_num, line) in content.lines().enumerate() {
            let line = line.trim();
            if line.is_empty() || line.starts_with('#') {
                continue;
            }
            
            let parts: Vec<&str> = line.split('=').collect();
            if parts.len() != 2 {
                return Err(ConfigError::ParseError(
                    format!("第{}行格式错误: {}", line_num + 1, line)
                ));
            }
            
            let key = parts[0].trim().to_string();
            let value = parts[1].trim().to_string();
            settings.insert(key, value);
        }
        
        Ok(Config { settings })
    }
    
    fn get_string(&self, key: &str) -> Result<&String, ConfigError> {
        self.settings.get(key)
            .ok_or_else(|| ConfigError::MissingKey(key.to_string()))
    }
    
    fn get_int(&self, key: &str) -> Result<i32, ConfigError> {
        let value = self.get_string(key)?;
        value.parse::<i32>()
            .map_err(|_| ConfigError::InvalidValue(
                format!("'{}' 不是有效的整数: {}", key, value)
            ))
    }
    
    fn get_bool(&self, key: &str) -> Result<bool, ConfigError> {
        let value = self.get_string(key)?;
        match value.to_lowercase().as_str() {
            "true" | "yes" | "1" => Ok(true),
            "false" | "no" | "0" => Ok(false),
            _ => Err(ConfigError::InvalidValue(
                format!("'{}' 不是有效的布尔值: {}", key, value)
            )),
        }
    }
}

fn main() {
    // 创建示例配置文件
    let config_content = r#"
# 这是配置文件
host=localhost
port=8080
debug=true
max_connections=100
"#;
    
    fs::write("config.txt", config_content).unwrap();
    
    // 解析配置
    match Config::from_file("config.txt") {
        Ok(config) => {
            println!("主机: {}", config.get_string("host").unwrap());
            println!("端口: {}", config.get_int("port").unwrap());
            println!("调试模式: {}", config.get_bool("debug").unwrap());
            println!("最大连接数: {}", config.get_int("max_connections").unwrap());
            
            // 尝试获取不存在的配置
            match config.get_string("nonexistent") {
                Ok(value) => println!("值: {}", value),
                Err(e) => println!("错误: {}", e),
            }
        }
        Err(e) => println!("配置加载失败: {}", e),
    }
}
```

### 练习2：计算器与错误处理
```rust
use std::fmt;
use std::num::ParseFloatError;

#[derive(Debug)]
enum CalculatorError {
    DivisionByZero,
    InvalidInput(String),
    ParseError(ParseFloatError),
    UnknownOperation(String),
}

impl fmt::Display for CalculatorError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            CalculatorError::DivisionByZero => write!(f, "错误: 除数不能为零"),
            CalculatorError::InvalidInput(msg) => write!(f, "无效输入: {}", msg),
            CalculatorError::ParseError(e) => write!(f, "数字解析错误: {}", e),
            CalculatorError::UnknownOperation(op) => write!(f, "未知操作: {}", op),
        }
    }
}

impl std::error::Error for CalculatorError {}

impl From<ParseFloatError> for CalculatorError {
    fn from(error: ParseFloatError) -> Self {
        CalculatorError::ParseError(error)
    }
}

struct Calculator;

impl Calculator {
    fn evaluate(expression: &str) -> Result<f64, CalculatorError> {
        let parts: Vec<&str> = expression.split_whitespace().collect();
        
        if parts.len() != 3 {
            return Err(CalculatorError::InvalidInput(
                "表达式必须是 '数字 操作符 数字' 的格式".to_string()
            ));
        }
        
        let left: f64 = parts[0].parse()?;
        let operator = parts[1];
        let right: f64 = parts[2].parse()?;
        
        match operator {
            "+" => Ok(left + right),
            "-" => Ok(left - right),
            "*" => Ok(left * right),
            "/" => {
                if right == 0.0 {
                    Err(CalculatorError::DivisionByZero)
                } else {
                    Ok(left / right)
                }
            }
            "^" => Ok(left.powf(right)),
            _ => Err(CalculatorError::UnknownOperation(operator.to_string())),
        }
    }
    
    fn safe_sqrt(x: f64) -> Result<f64, CalculatorError> {
        if x < 0.0 {
            Err(CalculatorError::InvalidInput(
                "不能计算负数的平方根".to_string()
            ))
        } else {
            Ok(x.sqrt())
        }
    }
}

fn main() {
    let expressions = vec![
        "10 + 5",
        "20 - 8",
        "3 * 4",
        "15 / 3",
        "2 ^ 8",
        "10 / 0",    // 除零错误
        "abc + 5",   // 解析错误
        "5 % 3",     // 未知操作
        "5 +",       // 格式错误
    ];
    
    for expr in expressions {
        match Calculator::evaluate(expr) {
            Ok(result) => println!("{} = {}", expr, result),
            Err(e) => println!("{}: {}", expr, e),
        }
    }
    
    println!("\n平方根计算:");
    let numbers = vec![16.0, 25.0, -4.0];
    for num in numbers {
        match Calculator::safe_sqrt(num) {
            Ok(result) => println!("sqrt({}) = {}", num, result),
            Err(e) => println!("sqrt({}): {}", num, e),
        }
    }
}
```

### 练习3：网络请求模拟器
```rust
use std::fmt;
use std::time::Duration;
use std::thread;

#[derive(Debug)]
enum NetworkError {
    ConnectionTimeout,
    InvalidUrl(String),
    ServerError(u16),
    DeserializationError(String),
}

impl fmt::Display for NetworkError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            NetworkError::ConnectionTimeout => write!(f, "连接超时"),
            NetworkError::InvalidUrl(url) => write!(f, "无效的URL: {}", url),
            NetworkError::ServerError(code) => write!(f, "服务器错误: HTTP {}", code),
            NetworkError::DeserializationError(msg) => write!(f, "反序列化失败: {}", msg),
        }
    }
}

impl std::error::Error for NetworkError {}

#[derive(Debug)]
struct Response {
    status_code: u16,
    body: String,
}

struct HttpClient;

impl HttpClient {
    fn get(url: &str) -> Result<Response, NetworkError> {
        // 验证URL
        if !url.starts_with("http://") && !url.starts_with("https://") {
            return Err(NetworkError::InvalidUrl(url.to_string()));
        }
        
        // 模拟网络延迟
        thread::sleep(Duration::from_millis(100));
        
        // 模拟不同的响应情况
        match url {
            "https://api.example.com/timeout" => {
                thread::sleep(Duration::from_secs(2));
                Err(NetworkError::ConnectionTimeout)
            }
            "https://api.example.com/error" => {
                Err(NetworkError::ServerError(500))
            }
            "https://api.example.com/not-found" => {
                Err(NetworkError::ServerError(404))
            }
            _ => Ok(Response {
                status_code: 200,
                body: r#"{"message": "Success", "data": [1, 2, 3]}"#.to_string(),
            }),
        }
    }
    
    fn get_with_retry(url: &str, max_retries: u32) -> Result<Response, NetworkError> {
        let mut last_error = NetworkError::ConnectionTimeout;
        
        for attempt in 1..=max_retries {
            match Self::get(url) {
                Ok(response) => return Ok(response),
                Err(NetworkError::ConnectionTimeout) if attempt < max_retries => {
                    println!("第{}次尝试失败，重试中...", attempt);
                    last_error = NetworkError::ConnectionTimeout;
                    continue;
                }
                Err(e) => return Err(e),
            }
        }
        
        Err(last_error)
    }
}

#[derive(Debug)]
struct ApiData {
    message: String,
    data: Vec<i32>,
}

fn parse_api_response(response: Response) -> Result<ApiData, NetworkError> {
    if response.status_code != 200 {
        return Err(NetworkError::ServerError(response.status_code));
    }
    
    // 简单的JSON解析模拟
    if response.body.contains(r#""message": "Success""#) && 
       response.body.contains(r#""data": [1, 2, 3]"#) {
        Ok(ApiData {
            message: "Success".to_string(),
            data: vec![1, 2, 3],
        })
    } else {
        Err(NetworkError::DeserializationError(
            "无法解析响应数据".to_string()
        ))
    }
}

fn fetch_and_process(url: &str) -> Result<ApiData, NetworkError> {
    let response = HttpClient::get_with_retry(url, 3)?;
    parse_api_response(response)
}

fn main() {
    let urls = vec![
        "https://api.example.com/users",
        "https://api.example.com/timeout",
        "https://api.example.com/error",
        "https://api.example.com/not-found",
        "invalid-url",
    ];
    
    for url in urls {
        println!("\n请求 URL: {}", url);
        match fetch_and_process(url) {
            Ok(data) => println!("成功: {:?}", data),
            Err(e) => println!("失败: {}", e),
        }
    }
}
```

## 6.7 高级错误处理模式

### 6.7.1 错误链
```rust
use std::error::Error;
use std::fmt;

#[derive(Debug)]
struct HighLevelError {
    source: Box<dyn Error>,
}

impl fmt::Display for HighLevelError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "高级操作失败")
    }
}

impl Error for HighLevelError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        Some(self.source.as_ref())
    }
}

fn print_error_chain(e: &dyn Error) {
    println!("错误: {}", e);
    let mut source = e.source();
    while let Some(err) = source {
        println!("  由于: {}", err);
        source = err.source();
    }
}
```

### 6.7.2 结果组合子
```rust
fn example_combinators() -> Result<i32, Box<dyn std::error::Error>> {
    let result = "42"
        .parse::<i32>()
        .map(|x| x * 2)              // 如果成功，将值乘以2
        .and_then(|x| {              // 如果成功，执行另一个可能失败的操作
            if x > 50 {
                Ok(x)
            } else {
                Err("值太小".into())
            }
        })
        .or_else(|_| Ok(100));       // 如果失败，提供默认值
    
    result
}
```

---

**下一章预告**：第7章将深入学习泛型、特质和生命周期，这些是Rust类型系统的核心概念，让代码更加灵活和安全。
