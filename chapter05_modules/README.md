# 第5章 模块系统

## 5.1 包（Package）、Crate 和模块概述

### 5.1.1 概念说明
- **包（Package）**：一个 Cargo 功能，让你构建、测试和分享 crate
- **Crate**：一个模块树，它可以产生一个库或可执行文件
- **模块（Module）**：让你控制作用域和路径的私有性
- **路径（Path）**：一个命名项的方式，如结构体、函数或模块

### 5.1.2 包和 Crate
```bash
# 创建一个新包
cargo new my_project
cd my_project

# 包结构
my_project/
├── Cargo.toml
└── src/
    └── main.rs      # 二进制 crate 根
```

包的规则：
- 一个包最多包含一个库 crate
- 一个包可以包含任意多个二进制 crate
- 一个包至少包含一个 crate（库或二进制 crate）

```toml
# Cargo.toml
[package]
name = "my_project"
version = "0.1.0"
edition = "2021"

[[bin]]
name = "my_binary"
path = "src/bin/my_binary.rs"
```

## 5.2 定义模块

### 5.2.1 基本模块定义
```rust
// src/lib.rs
mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}
        fn seat_at_table() {}
    }
    
    mod serving {
        fn take_order() {}
        fn serve_order() {}
        fn take_payment() {}
    }
}

// 模块树结构：
// crate
//  └── front_of_house
//      ├── hosting
//      │   ├── add_to_waitlist
//      │   └── seat_at_table
//      └── serving
//          ├── take_order
//          ├── serve_order
//          └── take_payment
```

### 5.2.2 模块中的路径
```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub fn eat_at_restaurant() {
    // 绝对路径
    crate::front_of_house::hosting::add_to_waitlist();
    
    // 相对路径
    front_of_house::hosting::add_to_waitlist();
}
```

### 5.2.3 pub 关键字
```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
        
        fn seat_at_table() {} // 私有函数
    }
    
    mod serving { // 私有模块
        fn take_order() {}
    }
}

pub fn eat_at_restaurant() {
    // 可以访问公有模块中的公有函数
    front_of_house::hosting::add_to_waitlist();
    
    // 无法访问私有函数
    // front_of_house::hosting::seat_at_table(); // 错误！
    
    // 无法访问私有模块
    // front_of_house::serving::take_order(); // 错误！
}
```

## 5.3 use 关键字

### 5.3.1 引入路径到作用域
```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

### 5.3.2 使用 use 的惯用方式

#### 引入函数的父模块
```rust
use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist(); // 清楚地表明函数不是本地定义的
}
```

#### 引入结构体、枚举的完整路径
```rust
use std::collections::HashMap;

fn main() {
    let mut map = HashMap::new();
    map.insert(1, 2);
}
```

#### 同名项的处理
```rust
use std::fmt;
use std::io;

fn function1() -> fmt::Result {
    // --snip--
    Ok(())
}

fn function2() -> io::Result<()> {
    // --snip--
    Ok(())
}
```

### 5.3.3 as 关键字提供新名称
```rust
use std::fmt::Result;
use std::io::Result as IoResult;

fn function1() -> Result {
    // --snip--
    Ok(())
}

fn function2() -> IoResult<()> {
    // --snip--
    Ok(())
}
```

### 5.3.4 pub use 重导出
```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}

// 外部代码现在可以调用：
// my_crate::hosting::add_to_waitlist();
```

### 5.3.5 嵌套路径
```rust
// 不使用嵌套路径
use std::cmp::Ordering;
use std::io;

// 使用嵌套路径
use std::{cmp::Ordering, io};

// 当路径共享子路径时
use std::io;
use std::io::Write;

// 可以写成
use std::io::{self, Write};
```

### 5.3.6 glob 运算符
```rust
use std::collections::*;

// 将 std::collections 中的所有公有项引入当前作用域
// 注意：慎用，可能导致命名冲突
```

## 5.4 将模块分离到不同文件

### 5.4.1 文件结构组织

#### 方式一：传统方式
```
src/
├── lib.rs
├── front_of_house.rs
└── front_of_house/
    ├── hosting.rs
    └── serving.rs
```

```rust
// src/lib.rs
mod front_of_house;

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

```rust
// src/front_of_house.rs
pub mod hosting;
pub mod serving;
```

```rust
// src/front_of_house/hosting.rs
pub fn add_to_waitlist() {}
```

```rust
// src/front_of_house/serving.rs
fn take_order() {}
fn serve_order() {}
fn take_payment() {}
```

#### 方式二：现代方式
```
src/
├── lib.rs
├── front_of_house/
│   ├── mod.rs
│   ├── hosting.rs
│   └── serving.rs
```

```rust
// src/front_of_house/mod.rs
pub mod hosting;
pub mod serving;
```

## 5.5 实践练习

### 练习1：餐厅管理系统
```rust
// src/lib.rs
pub mod front_of_house;
pub mod back_of_house;

pub use crate::front_of_house::hosting;
pub use crate::back_of_house::cook;

pub fn eat_at_restaurant() {
    // 前台操作
    hosting::add_to_waitlist();
    hosting::seat_at_table();
    
    // 后厨操作
    cook::prepare_meal();
    cook::serve_meal();
}

#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_restaurant_flow() {
        eat_at_restaurant();
        // 验证餐厅流程
    }
}
```

```rust
// src/front_of_house.rs
pub mod hosting;
pub mod serving;

pub use hosting::add_to_waitlist;
```

```rust
// src/front_of_house/hosting.rs
use crate::back_of_house;

pub fn add_to_waitlist() {
    println!("客户已加入等候名单");
}

pub fn seat_at_table() {
    println!("客户已就座");
    // 通知后厨开始准备
    back_of_house::cook::start_cooking();
}

fn clean_table() {
    println!("清理餐桌");
}
```

```rust
// src/front_of_house/serving.rs
pub fn take_order() {
    println!("接受点餐");
}

pub fn serve_food() {
    println!("上菜");
}

pub fn collect_payment() {
    println!("收取费用");
}
```

```rust
// src/back_of_house.rs
pub mod cook;
pub mod inventory;

pub struct Meal {
    pub appetizer: String,
    main_course: String, // 私有字段
}

impl Meal {
    pub fn new(appetizer: String, main_course: String) -> Meal {
        Meal {
            appetizer,
            main_course,
        }
    }
    
    pub fn main_course(&self) -> &str {
        &self.main_course
    }
}

pub enum Drink {
    Water,
    Soda,
    Juice,
}
```

```rust
// src/back_of_house/cook.rs
use crate::back_of_house::{Meal, Drink};

pub fn start_cooking() {
    println!("开始烹饪");
    prepare_ingredients();
}

pub fn prepare_meal() -> Meal {
    println!("准备餐点");
    Meal::new("沙拉".to_string(), "牛排".to_string())
}

pub fn serve_meal() {
    println!("餐点准备完成");
}

fn prepare_ingredients() {
    println!("准备食材");
}

pub fn prepare_drink() -> Drink {
    Drink::Water
}
```

```rust
// src/back_of_house/inventory.rs
use std::collections::HashMap;

pub struct Inventory {
    items: HashMap<String, u32>,
}

impl Inventory {
    pub fn new() -> Self {
        Inventory {
            items: HashMap::new(),
        }
    }
    
    pub fn add_item(&mut self, name: String, quantity: u32) {
        *self.items.entry(name).or_insert(0) += quantity;
    }
    
    pub fn use_item(&mut self, name: &str, quantity: u32) -> Result<(), String> {
        match self.items.get_mut(name) {
            Some(current) if *current >= quantity => {
                *current -= quantity;
                Ok(())
            }
            Some(_) => Err(format!("库存不足: {}", name)),
            None => Err(format!("物品不存在: {}", name)),
        }
    }
    
    pub fn check_stock(&self, name: &str) -> u32 {
        self.items.get(name).copied().unwrap_or(0)
    }
}
```

### 练习2：图书馆管理系统
```rust
// src/lib.rs
pub mod library;
pub mod user;
pub mod book;

pub use library::Library;
pub use user::User;
pub use book::Book;

pub fn create_library_system() -> Library {
    let mut library = Library::new();
    
    // 添加一些默认图书
    library.add_book(Book::new(
        "Rust程序设计语言".to_string(),
        "Steve Klabnik".to_string(),
        "978-1718500440".to_string(),
    ));
    
    library
}
```

```rust
// src/library.rs
use crate::book::Book;
use crate::user::User;
use std::collections::HashMap;

pub struct Library {
    books: HashMap<String, Book>,
    users: HashMap<String, User>,
    borrowed_books: HashMap<String, String>, // ISBN -> User ID
}

impl Library {
    pub fn new() -> Self {
        Library {
            books: HashMap::new(),
            users: HashMap::new(),
            borrowed_books: HashMap::new(),
        }
    }
    
    pub fn add_book(&mut self, book: Book) {
        self.books.insert(book.isbn().to_string(), book);
    }
    
    pub fn register_user(&mut self, user: User) {
        self.users.insert(user.id().to_string(), user);
    }
    
    pub fn borrow_book(&mut self, user_id: &str, isbn: &str) -> Result<(), String> {
        // 检查用户是否存在
        if !self.users.contains_key(user_id) {
            return Err("用户不存在".to_string());
        }
        
        // 检查图书是否存在
        if !self.books.contains_key(isbn) {
            return Err("图书不存在".to_string());
        }
        
        // 检查图书是否已借出
        if self.borrowed_books.contains_key(isbn) {
            return Err("图书已被借出".to_string());
        }
        
        self.borrowed_books.insert(isbn.to_string(), user_id.to_string());
        Ok(())
    }
    
    pub fn return_book(&mut self, isbn: &str) -> Result<(), String> {
        if self.borrowed_books.remove(isbn).is_some() {
            Ok(())
        } else {
            Err("该图书未被借出".to_string())
        }
    }
    
    pub fn list_available_books(&self) -> Vec<&Book> {
        self.books
            .iter()
            .filter(|(isbn, _)| !self.borrowed_books.contains_key(*isbn))
            .map(|(_, book)| book)
            .collect()
    }
}
```

```rust
// src/book.rs
#[derive(Debug, Clone)]
pub struct Book {
    title: String,
    author: String,
    isbn: String,
    publication_year: Option<u32>,
}

impl Book {
    pub fn new(title: String, author: String, isbn: String) -> Self {
        Book {
            title,
            author,
            isbn,
            publication_year: None,
        }
    }
    
    pub fn with_year(mut self, year: u32) -> Self {
        self.publication_year = Some(year);
        self
    }
    
    pub fn title(&self) -> &str {
        &self.title
    }
    
    pub fn author(&self) -> &str {
        &self.author
    }
    
    pub fn isbn(&self) -> &str {
        &self.isbn
    }
    
    pub fn publication_year(&self) -> Option<u32> {
        self.publication_year
    }
}

impl std::fmt::Display for Book {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self.publication_year {
            Some(year) => write!(f, "《{}》 - {} ({}) [ISBN: {}]", 
                             self.title, self.author, year, self.isbn),
            None => write!(f, "《{}》 - {} [ISBN: {}]", 
                         self.title, self.author, self.isbn),
        }
    }
}
```

```rust
// src/user.rs
#[derive(Debug, Clone)]
pub struct User {
    id: String,
    name: String,
    email: String,
    phone: Option<String>,
}

impl User {
    pub fn new(id: String, name: String, email: String) -> Self {
        User {
            id,
            name,
            email,
            phone: None,
        }
    }
    
    pub fn with_phone(mut self, phone: String) -> Self {
        self.phone = Some(phone);
        self
    }
    
    pub fn id(&self) -> &str {
        &self.id
    }
    
    pub fn name(&self) -> &str {
        &self.name
    }
    
    pub fn email(&self) -> &str {
        &self.email
    }
    
    pub fn phone(&self) -> Option<&str> {
        self.phone.as_deref()
    }
}

impl std::fmt::Display for User {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match &self.phone {
            Some(phone) => write!(f, "{} ({}): {} - {}", 
                                self.name, self.id, self.email, phone),
            None => write!(f, "{} ({}): {}", 
                         self.name, self.id, self.email),
        }
    }
}
```

### 练习3：测试完整的模块系统
```rust
// src/main.rs
use my_library::{create_library_system, User, Book};

fn main() {
    let mut library = create_library_system();
    
    // 注册用户
    let user1 = User::new(
        "U001".to_string(),
        "张三".to_string(),
        "zhangsan@example.com".to_string(),
    ).with_phone("13800138000".to_string());
    
    let user2 = User::new(
        "U002".to_string(),
        "李四".to_string(),
        "lisi@example.com".to_string(),
    );
    
    library.register_user(user1);
    library.register_user(user2);
    
    // 添加更多图书
    library.add_book(Book::new(
        "深入浅出Rust".to_string(),
        "范学雷".to_string(),
        "978-7111577911".to_string(),
    ).with_year(2020));
    
    // 列出可借图书
    println!("可借图书:");
    for book in library.list_available_books() {
        println!("  {}", book);
    }
    
    // 借书操作
    match library.borrow_book("U001", "978-1718500440") {
        Ok(()) => println!("借书成功"),
        Err(msg) => println!("借书失败: {}", msg),
    }
    
    // 再次列出可借图书
    println!("\n借书后的可借图书:");
    for book in library.list_available_books() {
        println!("  {}", book);
    }
    
    // 还书
    match library.return_book("978-1718500440") {
        Ok(()) => println!("还书成功"),
        Err(msg) => println!("还书失败: {}", msg),
    }
}
```

## 5.6 最佳实践

### 5.6.1 模块组织原则
1. **按功能组织**：相关功能放在同一模块
2. **合理的可见性**：只公开必要的接口
3. **避免过深嵌套**：一般不超过3-4层
4. **一致的命名**：使用清晰、一致的命名约定

### 5.6.2 use 语句的组织
```rust
// 1. 标准库
use std::collections::HashMap;
use std::fs::File;

// 2. 外部 crate
use serde::{Serialize, Deserialize};
use tokio::time::sleep;

// 3. 当前 crate
use crate::models::User;
use crate::utils::helper;

// 4. 相对路径
use super::parent_module;
```

### 5.6.3 重导出的使用
```rust
// 简化外部接口
pub use self::user::User;
pub use self::book::Book;
pub use self::library::Library;

// 用户只需要：
// use my_crate::{User, Book, Library};
// 而不是：
// use my_crate::user::User;
// use my_crate::book::Book;
// use my_crate::library::Library;
```

### 5.6.4 条件编译
```rust
// 根据不同条件包含不同模块
#[cfg(feature = "web")]
pub mod web;

#[cfg(feature = "cli")]
pub mod cli;

#[cfg(test)]
mod tests;

#[cfg(target_os = "windows")]
mod windows_specific;

#[cfg(target_os = "linux")]
mod linux_specific;
```

---

**下一章预告**：第6章将学习错误处理，了解Result和Option类型的使用，掌握Rust中优雅的错误处理模式。
