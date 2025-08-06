# 第13章 包管理与Cargo

## 13.1 Cargo基础

### 13.1.1 项目结构
```
my_project/
├── Cargo.toml
├── Cargo.lock
├── src/
│   ├── main.rs
│   ├── lib.rs
│   └── bin/
│       └── another_executable.rs
├── tests/
│   └── integration_test.rs
├── benches/
│   └── benchmark.rs
└── examples/
    └── example.rs
```

### 13.1.2 Cargo.toml配置
```toml
[package]
name = "my_project"
version = "0.1.0"
edition = "2021"
authors = ["Your Name <you@example.com>"]
license = "MIT OR Apache-2.0"
description = "A short description"
homepage = "https://example.com"
repository = "https://github.com/user/repo"
readme = "README.md"
keywords = ["cli", "rust"]
categories = ["command-line-utilities"]

[dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1.0", features = ["full"] }
clap = "4.0"

[dev-dependencies]
criterion = "0.5"
tempfile = "3.0"

[build-dependencies]
cc = "1.0"

[[bin]]
name = "cli_tool"
path = "src/bin/cli.rs"

[features]
default = ["std"]
std = []
network = ["tokio/net"]

[profile.release]
opt-level = 3
lto = true
codegen-units = 1
panic = "abort"

[workspace]
members = ["crate1", "crate2"]
```

## 13.2 工作空间

### 13.2.1 创建工作空间
```toml
# 根目录 Cargo.toml
[workspace]
members = [
    "adder",
    "add_one",
]
```

### 13.2.2 工作空间结构
```
workspace/
├── Cargo.toml
├── Cargo.lock
├── target/
├── adder/
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
└── add_one/
    ├── Cargo.toml
    └── src/
        └── lib.rs
```

## 13.3 发布到crates.io

### 13.3.1 文档注释
```rust
//! # My Crate
//!
//! `my_crate` is a collection of utilities to make performing certain
//! calculations more convenient.

/// Adds one to the number given.
///
/// # Examples
///
/// ```
/// let arg = 5;
/// let answer = my_crate::add_one(arg);
///
/// assert_eq!(6, answer);
/// ```
pub fn add_one(x: i32) -> i32 {
    x + 1
}
```

### 13.3.2 发布流程
```bash
# 1. 登录 crates.io
cargo login

# 2. 检查包
cargo check
cargo test
cargo doc

# 3. 发布
cargo publish

# 4. 撤回版本（仅在48小时内）
cargo yank --vers 1.0.1
```

## 13.4 实践练习

### 练习1：创建CLI工具
```toml
[package]
name = "file_analyzer"
version = "0.1.0"
edition = "2021"

[dependencies]
clap = { version = "4.0", features = ["derive"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
walkdir = "2"
```

```rust
use clap::{Parser, Subcommand};
use std::path::PathBuf;

#[derive(Parser)]
#[command(name = "file_analyzer")]
#[command(about = "A file analysis tool")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// Count files in directory
    Count {
        /// Directory to analyze
        #[arg(short, long)]
        dir: PathBuf,
        
        /// Include hidden files
        #[arg(short, long)]
        hidden: bool,
    },
    /// Show file sizes
    Sizes {
        /// Directory to analyze
        dir: PathBuf,
    },
}

fn main() {
    let cli = Cli::parse();
    
    match cli.command {
        Commands::Count { dir, hidden } => {
            println!("Counting files in {:?}, hidden: {}", dir, hidden);
        }
        Commands::Sizes { dir } => {
            println!("Analyzing sizes in {:?}", dir);
        }
    }
}
```

---

**下一章预告**：第14章将学习测试，包括单元测试、集成测试和基准测试。
