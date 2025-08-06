# 第1章 Rust简介与环境搭建

## 1.1 Rust语言简介

### 1.1.1 Rust的历史
- **创始人**：Graydon Hoare (Mozilla员工)
- **首次发布**：2010年
- **1.0稳定版**：2015年5月15日
- **当前版本**：持续更新，每6周发布一个新版本

### 1.1.2 Rust的设计目标
- **内存安全**：在编译时防止内存错误
- **零成本抽象**：高级特性不影响运行时性能
- **并发安全**：防止数据竞争
- **系统级性能**：可替代C/C++的性能

### 1.1.3 Rust的应用领域
- **系统编程**：操作系统、嵌入式系统
- **Web后端**：高性能Web服务
- **区块链**：智能合约、加密货币
- **游戏开发**：高性能游戏引擎
- **WebAssembly**：前端性能优化

## 1.2 Rust的核心特性

### 1.2.1 内存安全
```rust
// Rust在编译时防止这些常见错误：
// 1. 空指针解引用
// 2. 缓冲区溢出
// 3. 内存泄漏
// 4. 野指针

// 以下代码在Rust中无法编译：
fn main() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];
    v.push(4); // 错误：不能在有借用时修改vector
    println!("{}", first);
}
```

### 1.2.2 所有权系统
```rust
// Rust的核心概念：所有权、借用、生命周期
fn main() {
    let s1 = String::from("hello");
    let s2 = s1; // s1的所有权移动到s2
    // println!("{}", s1); // 错误：s1已失效
    println!("{}", s2); // 正确
}
```

### 1.2.3 零成本抽象
```rust
// 以下代码编译后性能等同于手写的循环
let numbers: Vec<i32> = (0..1000000).collect();
let sum: i32 = numbers.iter().map(|x| x * 2).sum();
```

## 1.3 环境搭建

### 1.3.1 安装Rust

#### 方法1：使用rustup（推荐）
```bash
# 安装rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 重新加载环境变量
source ~/.bashrc
# 或者
source ~/.zshrc

# 验证安装
rustc --version
cargo --version
```

#### 方法2：包管理器安装
```bash
# macOS (Homebrew)
brew install rust

# Ubuntu
sudo apt install rustc cargo

# Fedora
sudo dnf install rust cargo
```

### 1.3.2 rustup工具链管理
```bash
# 查看已安装的工具链
rustup show

# 安装指定版本
rustup install stable
rustup install beta
rustup install nightly

# 切换默认工具链
rustup default stable

# 更新Rust
rustup update

# 查看可用目标平台
rustup target list

# 添加目标平台
rustup target add x86_64-pc-windows-gnu
```

### 1.3.3 开发环境配置

#### VS Code配置
1. 安装VS Code
2. 安装rust-analyzer插件
3. 安装CodeLLDB插件（调试用）

推荐的VS Code设置：
```json
{
    "rust-analyzer.checkOnSave.command": "cargo check",
    "rust-analyzer.cargo.features": "all",
    "editor.formatOnSave": true,
    "[rust]": {
        "editor.defaultFormatter": "rust-lang.rust-analyzer"
    }
}
```

#### 其他IDE
- **IntelliJ IDEA**：安装Rust插件
- **Vim/Neovim**：使用rust.vim和coc-rust-analyzer
- **Emacs**：使用rust-mode和lsp-mode

### 1.3.4 第一个Rust程序

创建新项目：
```bash
cargo new hello_world
cd hello_world
```

查看项目结构：
```
hello_world/
├── Cargo.toml
└── src/
    └── main.rs
```

`Cargo.toml`文件：
```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2021"

[dependencies]
```

`main.rs`文件：
```rust
fn main() {
    println!("Hello, world!");
}
```

编译和运行：
```bash
# 编译
cargo build

# 运行
cargo run

# 检查代码（不生成可执行文件）
cargo check

# 发布版本编译
cargo build --release
```

## 1.4 Cargo包管理器

### 1.4.1 Cargo基本命令
```bash
# 创建新项目
cargo new project_name
cargo new --lib library_name

# 构建项目
cargo build
cargo build --release

# 运行项目
cargo run
cargo run --bin binary_name

# 测试项目
cargo test

# 检查代码
cargo check

# 生成文档
cargo doc
cargo doc --open

# 清理构建产物
cargo clean

# 格式化代码
cargo fmt

# 代码检查
cargo clippy
```

### 1.4.2 依赖管理
```toml
[dependencies]
serde = "1.0"
tokio = { version = "1.0", features = ["full"] }
rand = "0.8"

[dev-dependencies]
criterion = "0.3"

[build-dependencies]
cc = "1.0"
```

### 1.4.3 工作空间
```toml
# Cargo.toml (根目录)
[workspace]
members = [
    "web-server",
    "shared-lib",
    "cli-tool"
]
```

## 1.5 学习资源

### 1.5.1 官方资源
- **The Rust Book**：https://doc.rust-lang.org/book/
- **Rust by Example**：https://doc.rust-lang.org/rust-by-example/
- **标准库文档**：https://doc.rust-lang.org/std/
- **Rust Reference**：https://doc.rust-lang.org/reference/

### 1.5.2 社区资源
- **Rust用户论坛**：https://users.rust-lang.org/
- **Reddit Rust社区**：https://www.reddit.com/r/rust/
- **Rust Magazine**：https://rustmagazine.github.io/
- **This Week in Rust**：https://this-week-in-rust.org/

### 1.5.3 练习平台
- **Rustlings**：https://github.com/rust-lang/rustlings
- **Exercism Rust Track**：https://exercism.org/tracks/rust
- **LeetCode Rust**：支持Rust语言的算法题

## 1.6 实践练习

### 练习1：环境验证
创建一个简单的Rust程序，输出系统信息：

```rust
fn main() {
    println!("Rust版本验证程序");
    println!("编译器版本：{}", env!("RUSTC_VERSION"));
    println!("目标平台：{}", std::env::consts::OS);
    println!("架构：{}", std::env::consts::ARCH);
}
```

### 练习2：Cargo项目
1. 创建一个新的Cargo项目
2. 添加一个依赖包（如`rand`）
3. 编写代码使用该依赖
4. 运行和测试项目

### 练习3：代码格式化
1. 故意写一些格式不规范的代码
2. 使用`cargo fmt`格式化
3. 使用`cargo clippy`检查代码质量

## 1.7 常见问题

### Q1: 为什么选择Rust而不是C++？
**A**: Rust提供了C++的性能，但具有更好的内存安全性和现代化的工具链。

### Q2: Rust的学习曲线陡峭吗？
**A**: 相对于其他语言，Rust的学习曲线确实较陡，主要难点在于所有权系统的理解。

### Q3: Rust适合初学者吗？
**A**: 对于有编程经验的人来说，Rust是很好的选择。完全的编程初学者建议先学习Python或JavaScript。

### Q4: 如何跟上Rust的发展？
**A**: 订阅"This Week in Rust"周刊，关注官方博客和RFC。

---

**下一章预告**：第2章将深入学习Rust的基础语法，包括变量、数据类型、函数和控制流。
