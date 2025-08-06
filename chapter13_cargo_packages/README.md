# 第13章 包管理与Cargo

## 13.1 Cargo深入理解

### 13.1.1 Cargo的作用
Cargo是Rust的包管理器和构建系统，它处理很多任务：
- **依赖管理**：下载和编译项目依赖
- **构建系统**：编译代码和生成可执行文件
- **测试运行器**：运行单元测试和集成测试
- **文档生成器**：生成API文档
- **包发布器**：将包发布到crates.io

### 13.1.2 项目结构详解
```
my_project/
├── Cargo.toml          # 项目清单文件
├── Cargo.lock          # 依赖版本锁定文件（自动生成）
├── src/                # 源代码目录
│   ├── main.rs         # 二进制crate的主文件
│   ├── lib.rs          # 库crate的根文件
│   └── bin/            # 额外的二进制文件
│       ├── tool1.rs
│       └── tool2.rs
├── tests/              # 集成测试目录
│   ├── integration_test.rs
│   └── common/
│       └── mod.rs
├── benches/            # 基准测试目录
│   └── benchmark.rs
├── examples/           # 示例代码目录
│   └── example.rs
├── build.rs            # 构建脚本（可选）
└── README.md
```

### 13.1.3 Cargo.toml详细配置
```toml
[package]
name = "my_awesome_project"        # 包名
version = "0.1.0"                  # 版本号（遵循语义化版本）
edition = "2021"                   # Rust版本
authors = ["Your Name <you@example.com>"]
license = "MIT OR Apache-2.0"     # 许可证
description = "一个很棒的Rust项目"
homepage = "https://example.com"
repository = "https://github.com/user/repo"
readme = "README.md"
keywords = ["cli", "web", "tool"]  # 关键词（最多5个）
categories = ["command-line-utilities"]
exclude = ["docs/", "*.tmp"]       # 发布时排除的文件
include = ["src/**/*", "Cargo.toml"] # 发布时包含的文件

# 依赖配置
[dependencies]
# 来自crates.io的依赖
serde = "1.0"                      # 基本版本
serde_json = "1.0.68"              # 精确版本
tokio = { version = "1.0", features = ["full"] }  # 带特性的依赖
clap = { version = "4.0", optional = true }       # 可选依赖

# 来自Git仓库的依赖
regex = { git = "https://github.com/rust-lang/regex" }
uuid = { git = "https://github.com/uuid-rs/uuid", branch = "main" }

# 本地路径依赖
my_lib = { path = "../my_lib" }

# 开发依赖（只在开发时使用）
[dev-dependencies]
criterion = "0.5"                  # 基准测试
tempfile = "3.0"                   # 临时文件操作
mockall = "0.11"                   # 模拟测试

# 构建依赖（构建时使用）
[build-dependencies]
cc = "1.0"                         # C编译器绑定
bindgen = "0.60"                   # C头文件绑定生成

# 特性标志
[features]
default = ["json_support"]         # 默认特性
json_support = ["serde", "serde_json"]  # 自定义特性
cli = ["clap"]                     # CLI特性
experimental = []                  # 实验性特性

# 二进制目标
[[bin]]
name = "main_tool"
path = "src/bin/main.rs"

[[bin]]
name = "helper_tool"
path = "src/bin/helper.rs"
required-features = ["cli"]        # 需要特定特性才能构建

# 库目标
[lib]
name = "my_awesome_lib"
path = "src/lib.rs"
crate-type = ["cdylib", "rlib"]    # crate类型

# 示例目标
[[example]]
name = "basic_usage"
path = "examples/basic.rs"
required-features = ["json_support"]

# 测试目标
[[test]]
name = "integration"
path = "tests/integration_test.rs"

# 基准测试目标
[[bench]]
name = "performance"
path = "benches/perf.rs"
harness = false                    # 使用自定义测试框架

# 编译配置
[profile.dev]
opt-level = 0                      # 优化级别
debug = true                       # 包含调试信息
panic = "unwind"                   # panic策略
overflow-checks = true             # 整数溢出检查
lto = false                        # 链接时优化
codegen-units = 256               # 代码生成单元数
incremental = true                 # 增量编译

[profile.release]
opt-level = 3                      # 最高优化
debug = false                      # 不包含调试信息
panic = "abort"                    # 直接中止
overflow-checks = false
lto = true                         # 启用链接时优化
codegen-units = 1                  # 单个代码生成单元以获得最佳优化
strip = true                       # 剥离符号表

[profile.test]
opt-level = 1                      # 测试时的轻度优化

# 工作空间配置（如果是工作空间根）
[workspace]
members = [
    "crate1",
    "crate2",
    "tools/*",                     # 通配符支持
]
exclude = ["old_crate"]

# 工作空间级别的依赖管理
[workspace.dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1.0", features = ["full"] }

# 补丁（用于替换依赖）
[patch.crates-io]
serde = { path = "../my_serde" }   # 使用本地版本替换

[patch.'https://github.com/example/repo']
my_crate = { path = "../my_crate" }
```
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
