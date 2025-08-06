# 第15章 I/O操作

## 15.1 文件操作

### 15.1.1 读取文件
```rust
use std::fs;
use std::io::{self, Read, BufRead, BufReader};
use std::fs::File;

// 方法1：一次性读取整个文件
fn read_file_to_string(filename: &str) -> Result<String, io::Error> {
    fs::read_to_string(filename)
}

// 方法2：使用File和Read trait
fn read_file_with_file(filename: &str) -> Result<String, io::Error> {
    let mut file = File::open(filename)?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

// 方法3：逐行读取
fn read_lines(filename: &str) -> Result<Vec<String>, io::Error> {
    let file = File::open(filename)?;
    let reader = BufReader::new(file);
    let mut lines = Vec::new();
    
    for line in reader.lines() {
        lines.push(line?);
    }
    
    Ok(lines)
}

// 方法4：读取二进制文件
fn read_binary_file(filename: &str) -> Result<Vec<u8>, io::Error> {
    fs::read(filename)
}

fn main() -> Result<(), io::Error> {
    // 读取文本文件
    match read_file_to_string("example.txt") {
        Ok(contents) => println!("File contents:\n{}", contents),
        Err(err) => eprintln!("Error reading file: {}", err),
    }

    // 逐行处理
    match read_lines("example.txt") {
        Ok(lines) => {
            for (i, line) in lines.iter().enumerate() {
                println!("Line {}: {}", i + 1, line);
            }
        }
        Err(err) => eprintln!("Error reading lines: {}", err),
    }

    Ok(())
}
```

### 15.1.2 写入文件
```rust
use std::fs::{File, OpenOptions};
use std::io::{self, Write, BufWriter};

// 方法1：一次性写入
fn write_string_to_file(filename: &str, contents: &str) -> Result<(), io::Error> {
    std::fs::write(filename, contents)
}

// 方法2：使用File和Write trait
fn write_with_file(filename: &str, contents: &str) -> Result<(), io::Error> {
    let mut file = File::create(filename)?;
    file.write_all(contents.as_bytes())?;
    Ok(())
}

// 方法3：使用BufWriter提高性能
fn write_with_buffer(filename: &str, lines: &[&str]) -> Result<(), io::Error> {
    let file = File::create(filename)?;
    let mut writer = BufWriter::new(file);
    
    for line in lines {
        writeln!(writer, "{}", line)?;
    }
    
    writer.flush()?;
    Ok(())
}

// 方法4：追加写入
fn append_to_file(filename: &str, content: &str) -> Result<(), io::Error> {
    let mut file = OpenOptions::new()
        .create(true)
        .append(true)
        .open(filename)?;
    
    writeln!(file, "{}", content)?;
    Ok(())
}

fn main() -> Result<(), io::Error> {
    let data = vec!["Line 1", "Line 2", "Line 3"];
    
    // 写入文件
    write_with_buffer("output.txt", &data)?;
    
    // 追加内容
    append_to_file("output.txt", "Appended line")?;
    
    println!("File written successfully");
    Ok(())
}
```

## 15.2 标准输入输出

### 15.2.1 读取用户输入
```rust
use std::io::{self, Write};

fn read_user_input() -> Result<String, io::Error> {
    print!("Please enter your name: ");
    io::stdout().flush()?; // 确保提示被显示
    
    let mut input = String::new();
    io::stdin().read_line(&mut input)?;
    
    Ok(input.trim().to_string())
}

fn read_number() -> Result<i32, Box<dyn std::error::Error>> {
    loop {
        print!("Enter a number: ");
        io::stdout().flush()?;
        
        let mut input = String::new();
        io::stdin().read_line(&mut input)?;
        
        match input.trim().parse::<i32>() {
            Ok(num) => return Ok(num),
            Err(_) => println!("Please enter a valid number!"),
        }
    }
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let name = read_user_input()?;
    println!("Hello, {}!", name);
    
    let number = read_number()?;
    println!("You entered: {}", number);
    
    Ok(())
}
```

### 15.2.2 格式化输出
```rust
fn main() {
    let name = "Alice";
    let age = 30;
    let height = 1.65;
    
    // 基本打印
    println!("Name: {}, Age: {}", name, age);
    
    // 位置参数
    println!("{0} is {1} years old. {0} likes Rust.", name, age);
    
    // 命名参数
    println!("{name} is {age} years old and {height:.2}m tall", 
             name = name, age = age, height = height);
    
    // 格式化选项
    println!("Padded: '{:>10}'", name);      // 右对齐，宽度10
    println!("Padded: '{:<10}'", name);      // 左对齐，宽度10
    println!("Padded: '{:^10}'", name);      // 居中，宽度10
    println!("Number: '{:04}'", 42);         // 零填充，宽度4
    
    // 进制转换
    let num = 255;
    println!("Binary: {:b}", num);
    println!("Octal: {:o}", num);
    println!("Hex: {:x}", num);
    println!("Hex (upper): {:X}", num);
    
    // 科学计数法
    let big_num = 1234567.89;
    println!("Scientific: {:e}", big_num);
    println!("Scientific (upper): {:E}", big_num);
}
```

## 15.3 网络编程

### 15.3.1 TCP客户端
```rust
use std::io::{Read, Write};
use std::net::TcpStream;

fn tcp_client() -> Result<(), Box<dyn std::error::Error>> {
    let mut stream = TcpStream::connect("127.0.0.1:8080")?;
    
    // 发送数据
    let message = "Hello, server!";
    stream.write_all(message.as_bytes())?;
    
    // 读取响应
    let mut buffer = [0; 1024];
    let bytes_read = stream.read(&mut buffer)?;
    let response = String::from_utf8_lossy(&buffer[..bytes_read]);
    
    println!("Server response: {}", response);
    
    Ok(())
}

fn main() {
    if let Err(e) = tcp_client() {
        eprintln!("Client error: {}", e);
    }
}
```

### 15.3.2 TCP服务器
```rust
use std::io::{Read, Write};
use std::net::{TcpListener, TcpStream};
use std::thread;

fn handle_client(mut stream: TcpStream) -> Result<(), Box<dyn std::error::Error>> {
    let mut buffer = [0; 1024];
    
    loop {
        let bytes_read = stream.read(&mut buffer)?;
        if bytes_read == 0 {
            break; // 客户端断开连接
        }
        
        let request = String::from_utf8_lossy(&buffer[..bytes_read]);
        println!("Received: {}", request);
        
        // 回显响应
        let response = format!("Echo: {}", request);
        stream.write_all(response.as_bytes())?;
    }
    
    Ok(())
}

fn tcp_server() -> Result<(), Box<dyn std::error::Error>> {
    let listener = TcpListener::bind("127.0.0.1:8080")?;
    println!("Server listening on 127.0.0.1:8080");
    
    for stream in listener.incoming() {
        match stream {
            Ok(stream) => {
                thread::spawn(move || {
                    if let Err(e) = handle_client(stream) {
                        eprintln!("Error handling client: {}", e);
                    }
                });
            }
            Err(e) => {
                eprintln!("Connection failed: {}", e);
            }
        }
    }
    
    Ok(())
}

fn main() {
    if let Err(e) = tcp_server() {
        eprintln!("Server error: {}", e);
    }
}
```

## 15.4 异步I/O

### 15.4.1 使用Tokio
```toml
[dependencies]
tokio = { version = "1.0", features = ["full"] }
```

```rust
use tokio::fs::File;
use tokio::io::{self, AsyncReadExt, AsyncWriteExt};
use tokio::net::{TcpListener, TcpStream};

// 异步文件读取
async fn read_file_async(path: &str) -> io::Result<String> {
    let mut file = File::open(path).await?;
    let mut contents = String::new();
    file.read_to_string(&mut contents).await?;
    Ok(contents)
}

// 异步文件写入
async fn write_file_async(path: &str, contents: &str) -> io::Result<()> {
    let mut file = File::create(path).await?;
    file.write_all(contents.as_bytes()).await?;
    Ok(())
}

// 异步TCP客户端
async fn async_tcp_client() -> io::Result<()> {
    let mut stream = TcpStream::connect("127.0.0.1:8080").await?;
    
    stream.write_all(b"Hello from async client").await?;
    
    let mut buffer = [0; 1024];
    let n = stream.read(&mut buffer).await?;
    let response = String::from_utf8_lossy(&buffer[..n]);
    
    println!("Server response: {}", response);
    Ok(())
}

// 异步TCP服务器
async fn handle_connection(mut socket: TcpStream) -> io::Result<()> {
    let mut buffer = [0; 1024];
    
    loop {
        let n = socket.read(&mut buffer).await?;
        if n == 0 {
            break;
        }
        
        let request = String::from_utf8_lossy(&buffer[..n]);
        println!("Received: {}", request);
        
        let response = format!("Echo: {}", request);
        socket.write_all(response.as_bytes()).await?;
    }
    
    Ok(())
}

async fn async_tcp_server() -> io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("Async server listening on 127.0.0.1:8080");
    
    loop {
        let (socket, _) = listener.accept().await?;
        tokio::spawn(async move {
            if let Err(e) = handle_connection(socket).await {
                eprintln!("Error handling connection: {}", e);
            }
        });
    }
}

#[tokio::main]
async fn main() -> io::Result<()> {
    // 文件操作示例
    write_file_async("async_test.txt", "Hello, async world!").await?;
    let contents = read_file_async("async_test.txt").await?;
    println!("File contents: {}", contents);
    
    // 启动服务器
    async_tcp_server().await
}
```

## 15.5 JSON和序列化

### 15.5.1 使用Serde
```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

```rust
use serde::{Deserialize, Serialize};
use std::fs;

#[derive(Serialize, Deserialize, Debug)]
struct Person {
    name: String,
    age: u32,
    email: String,
    addresses: Vec<Address>,
}

#[derive(Serialize, Deserialize, Debug)]
struct Address {
    street: String,
    city: String,
    zipcode: String,
}

fn save_to_json(person: &Person, filename: &str) -> Result<(), Box<dyn std::error::Error>> {
    let json = serde_json::to_string_pretty(person)?;
    fs::write(filename, json)?;
    Ok(())
}

fn load_from_json(filename: &str) -> Result<Person, Box<dyn std::error::Error>> {
    let json = fs::read_to_string(filename)?;
    let person: Person = serde_json::from_str(&json)?;
    Ok(person)
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let person = Person {
        name: "Alice".to_string(),
        age: 30,
        email: "alice@example.com".to_string(),
        addresses: vec![
            Address {
                street: "123 Main St".to_string(),
                city: "New York".to_string(),
                zipcode: "10001".to_string(),
            },
            Address {
                street: "456 Oak Ave".to_string(),
                city: "Los Angeles".to_string(),
                zipcode: "90210".to_string(),
            },
        ],
    };
    
    // 保存到JSON文件
    save_to_json(&person, "person.json")?;
    println!("Person saved to person.json");
    
    // 从JSON文件加载
    let loaded_person = load_from_json("person.json")?;
    println!("Loaded person: {:#?}", loaded_person);
    
    Ok(())
}
```

## 15.6 实践练习

### 练习1：文件管理工具
```rust
use std::fs;
use std::io;
use std::path::Path;

struct FileManager;

impl FileManager {
    fn list_files(dir: &str) -> io::Result<Vec<String>> {
        let mut files = Vec::new();
        let entries = fs::read_dir(dir)?;
        
        for entry in entries {
            let entry = entry?;
            let path = entry.path();
            if let Some(filename) = path.file_name() {
                files.push(filename.to_string_lossy().to_string());
            }
        }
        
        files.sort();
        Ok(files)
    }
    
    fn copy_file(src: &str, dst: &str) -> io::Result<()> {
        fs::copy(src, dst)?;
        Ok(())
    }
    
    fn delete_file(path: &str) -> io::Result<()> {
        if Path::new(path).is_file() {
            fs::remove_file(path)?;
        } else {
            fs::remove_dir_all(path)?;
        }
        Ok(())
    }
    
    fn create_directory(path: &str) -> io::Result<()> {
        fs::create_dir_all(path)
    }
    
    fn file_info(path: &str) -> io::Result<()> {
        let metadata = fs::metadata(path)?;
        println!("File: {}", path);
        println!("Size: {} bytes", metadata.len());
        println!("Is directory: {}", metadata.is_dir());
        println!("Is file: {}", metadata.is_file());
        Ok(())
    }
}

fn main() -> io::Result<()> {
    // 列出当前目录文件
    match FileManager::list_files(".") {
        Ok(files) => {
            println!("Files in current directory:");
            for file in files {
                println!("  {}", file);
            }
        }
        Err(e) => eprintln!("Error listing files: {}", e),
    }
    
    // 创建目录
    FileManager::create_directory("test_dir")?;
    println!("Created test_dir");
    
    Ok(())
}
```

---

**下一章预告**：第16章将学习Web开发，包括HTTP服务器、Web框架和RESTful API开发。
