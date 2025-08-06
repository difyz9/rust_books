# 第4章 结构体与枚举

## 4.1 结构体

### 4.1.1 定义结构体
```rust
// 定义一个用户结构体
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    // 创建结构体实例
    let user1 = User {
        email: String::from("someone@example.com"),
        username: String::from("someusername123"),
        active: true,
        sign_in_count: 1,
    };
    
    println!("用户邮箱: {}", user1.email);
}
```

### 4.1.2 访问和修改结构体字段
```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    let mut user1 = User {
        email: String::from("someone@example.com"),
        username: String::from("someusername123"),
        active: true,
        sign_in_count: 1,
    };
    
    // 访问字段
    println!("用户名: {}", user1.username);
    
    // 修改字段（需要整个实例是可变的）
    user1.email = String::from("anotheremail@example.com");
    user1.sign_in_count += 1;
    
    println!("新邮箱: {}", user1.email);
    println!("登录次数: {}", user1.sign_in_count);
}
```

### 4.1.3 字段初始化简写
```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn build_user(email: String, username: String) -> User {
    User {
        email,    // 字段初始化简写
        username, // 等同于 username: username
        active: true,
        sign_in_count: 1,
    }
}

fn main() {
    let user1 = build_user(
        String::from("someone@example.com"),
        String::from("someusername123"),
    );
    
    println!("用户: {} <{}>", user1.username, user1.email);
}
```

### 4.1.4 结构体更新语法
```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    let user1 = User {
        email: String::from("someone@example.com"),
        username: String::from("someusername123"),
        active: true,
        sign_in_count: 1,
    };
    
    // 使用结构体更新语法创建新实例
    let user2 = User {
        email: String::from("another@example.com"),
        ..user1 // 其余字段从 user1 获取值
    };
    
    println!("user2 邮箱: {}", user2.email);
    println!("user2 用户名: {}", user2.username);
    
    // 注意：user1 的 username 字段被移动到 user2，所以 user1 不再完全有效
    // println!("{}", user1.username); // 错误！
    println!("{}", user1.email); // 但是 email 字段还可以使用
}
```

### 4.1.5 元组结构体
```rust
// 元组结构体：有名称但字段没有名称
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);
    
    // 访问字段
    println!("黑色: RGB({}, {}, {})", black.0, black.1, black.2);
    println!("原点: ({}, {}, {})", origin.0, origin.1, origin.2);
    
    // Color 和 Point 是不同的类型
    // let different_types = black == origin; // 错误！
}
```

### 4.1.6 单元结构体
```rust
// 单元结构体：没有任何字段
struct AlwaysEqual;

fn main() {
    let subject = AlwaysEqual;
    
    // 单元结构体常用于实现特征但不需要存储数据的情况
}
```

## 4.2 结构体方法

### 4.2.1 定义方法
```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // 方法：第一个参数是 &self
    fn area(&self) -> u32 {
        self.width * self.height
    }
    
    fn width(&self) -> bool {
        self.width > 0
    }
    
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };
    
    let rect2 = Rectangle {
        width: 10,
        height: 40,
    };
    
    let rect3 = Rectangle {
        width: 60,
        height: 45,
    };
    
    println!("rect1 的面积是 {}", rect1.area());
    println!("rect1 有宽度吗？{}", rect1.width());
    
    println!("rect1 能容纳 rect2 吗？{}", rect1.can_hold(&rect2));
    println!("rect1 能容纳 rect3 吗？{}", rect1.can_hold(&rect3));
}
```

### 4.2.2 关联函数
```rust
impl Rectangle {
    // 关联函数：不以 self 作为第一个参数
    fn square(size: u32) -> Rectangle {
        Rectangle {
            width: size,
            height: size,
        }
    }
    
    fn new(width: u32, height: u32) -> Rectangle {
        Rectangle { width, height }
    }
}

fn main() {
    // 使用 :: 语法调用关联函数
    let sq = Rectangle::square(3);
    let rect = Rectangle::new(10, 20);
    
    println!("正方形: {:?}", sq);
    println!("矩形: {:?}", rect);
}
```

### 4.2.3 多个 impl 块
```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

impl Rectangle {
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}

// 可以有多个 impl 块，这在某些情况下很有用
```

## 4.3 枚举

### 4.3.1 定义枚举
```rust
// 基本枚举
enum IpAddrKind {
    V4,
    V6,
}

fn main() {
    let four = IpAddrKind::V4;
    let six = IpAddrKind::V6;
    
    route(four);
    route(six);
}

fn route(ip_kind: IpAddrKind) {
    // 处理IP地址类型
}
```

### 4.3.2 枚举中存储数据
```rust
// 在枚举变体中存储数据
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

fn main() {
    let home = IpAddr::V4(127, 0, 0, 1);
    let loopback = IpAddr::V6(String::from("::1"));
    
    process_ip(home);
    process_ip(loopback);
}

fn process_ip(ip: IpAddr) {
    // 处理IP地址
}
```

### 4.3.3 复杂的枚举
```rust
enum Message {
    Quit,                       // 没有关联数据
    Move { x: i32, y: i32 },   // 命名字段
    Write(String),              // 包含单独一个 String
    ChangeColor(i32, i32, i32), // 包含三个 i32
}

impl Message {
    fn call(&self) {
        // 在这里定义方法体
        match self {
            Message::Quit => println!("退出消息"),
            Message::Move { x, y } => println!("移动到 ({}, {})", x, y),
            Message::Write(text) => println!("写入文本: {}", text),
            Message::ChangeColor(r, g, b) => println!("改变颜色为 RGB({}, {}, {})", r, g, b),
        }
    }
}

fn main() {
    let m = Message::Write(String::from("hello"));
    m.call();
    
    let quit = Message::Quit;
    quit.call();
    
    let move_msg = Message::Move { x: 10, y: 20 };
    move_msg.call();
    
    let color_msg = Message::ChangeColor(255, 0, 0);
    color_msg.call();
}
```

## 4.4 Option 枚举

### 4.4.1 Option 的定义
```rust
// Rust 标准库中的 Option 定义（简化版）
enum Option<T> {
    None,
    Some(T),
}

fn main() {
    let some_number = Some(5);
    let some_string = Some("a string");
    
    // 当没有值时
    let absent_number: Option<i32> = None;
    
    println!("{:?}", some_number);
    println!("{:?}", some_string);
    println!("{:?}", absent_number);
}
```

### 4.4.2 Option 的使用
```rust
fn divide(numerator: f64, denominator: f64) -> Option<f64> {
    if denominator == 0.0 {
        None
    } else {
        Some(numerator / denominator)
    }
}

fn main() {
    let result = divide(2.0, 3.0);
    match result {
        Some(x) => println!("结果: {}", x),
        None => println!("无法除以0"),
    }
    
    let result = divide(2.0, 0.0);
    match result {
        Some(x) => println!("结果: {}", x),
        None => println!("无法除以0"),
    }
}
```

## 4.5 match 控制流

### 4.5.1 基本 match 使用
```rust
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter,
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}

fn main() {
    let coin = Coin::Quarter;
    println!("硬币值: {} 美分", value_in_cents(coin));
}
```

### 4.5.2 绑定值的模式
```rust
#[derive(Debug)]
enum UsState {
    Alabama,
    Alaska,
    // ... 等等
}

enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter(UsState),
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => {
            println!("幸运便士！");
            1
        }
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter(state) => {
            println!("来自 {:?} 州的25美分硬币！", state);
            25
        }
    }
}

fn main() {
    let coin = Coin::Quarter(UsState::Alaska);
    value_in_cents(coin);
}
```

### 4.5.3 匹配 Option<T>
```rust
fn plus_one(x: Option<i32>) -> Option<i32> {
    match x {
        None => None,
        Some(i) => Some(i + 1),
    }
}

fn main() {
    let five = Some(5);
    let six = plus_one(five);
    let none = plus_one(None);
    
    println!("{:?}", six);  // Some(6)
    println!("{:?}", none); // None
}
```

### 4.5.4 通配符和 _ 占位符
```rust
fn main() {
    let dice_roll = 9;
    
    match dice_roll {
        3 => add_fancy_hat(),
        7 => remove_fancy_hat(),
        other => move_player(other), // 捕获其他值
    }
    
    let dice_roll = 9;
    match dice_roll {
        3 => add_fancy_hat(),
        7 => remove_fancy_hat(),
        _ => reroll(), // 忽略其他值
    }
    
    let dice_roll = 9;
    match dice_roll {
        3 => add_fancy_hat(),
        7 => remove_fancy_hat(),
        _ => (), // 什么都不做
    }
}

fn add_fancy_hat() {}
fn remove_fancy_hat() {}
fn move_player(num_spaces: u8) {}
fn reroll() {}
```

## 4.6 if let 控制流

### 4.6.1 简化的模式匹配
```rust
fn main() {
    let config_max = Some(3u8);
    
    // 使用 match
    match config_max {
        Some(max) => println!("最大值是 {}", max),
        _ => (),
    }
    
    // 使用 if let（更简洁）
    if let Some(max) = config_max {
        println!("最大值是 {}", max);
    }
}
```

### 4.6.2 if let 与 else
```rust
#[derive(Debug)]
enum UsState {
    Alabama,
    Alaska,
}

enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter(UsState),
}

fn main() {
    let coin = Coin::Penny;
    let mut count = 0;
    
    // 使用 match
    match coin {
        Coin::Quarter(state) => println!("来自 {:?} 州的25美分硬币！", state),
        _ => count += 1,
    }
    
    // 使用 if let
    if let Coin::Quarter(state) = coin {
        println!("来自 {:?} 州的25美分硬币！", state);
    } else {
        count += 1;
    }
    
    println!("非25美分硬币数量: {}", count);
}
```

## 4.7 实践练习

### 练习1：图书管理系统
```rust
#[derive(Debug)]
struct Book {
    title: String,
    author: String,
    isbn: String,
    available: bool,
}

impl Book {
    fn new(title: String, author: String, isbn: String) -> Book {
        Book {
            title,
            author,
            isbn,
            available: true,
        }
    }
    
    fn borrow_book(&mut self) -> Result<(), String> {
        if self.available {
            self.available = false;
            Ok(())
        } else {
            Err(format!("《{}》已被借出", self.title))
        }
    }
    
    fn return_book(&mut self) {
        self.available = true;
    }
    
    fn info(&self) -> String {
        format!(
            "《{}》 - {} (ISBN: {}) [{}]",
            self.title,
            self.author,
            self.isbn,
            if self.available { "可借" } else { "已借出" }
        )
    }
}

struct Library {
    books: Vec<Book>,
}

impl Library {
    fn new() -> Library {
        Library { books: Vec::new() }
    }
    
    fn add_book(&mut self, book: Book) {
        self.books.push(book);
    }
    
    fn find_book_by_isbn(&mut self, isbn: &str) -> Option<&mut Book> {
        self.books.iter_mut().find(|book| book.isbn == isbn)
    }
    
    fn list_available_books(&self) {
        println!("可借图书:");
        for book in &self.books {
            if book.available {
                println!("  {}", book.info());
            }
        }
    }
}

fn main() {
    let mut library = Library::new();
    
    // 添加图书
    library.add_book(Book::new(
        "Rust程序设计语言".to_string(),
        "Steve Klabnik".to_string(),
        "978-1718500440".to_string(),
    ));
    
    library.add_book(Book::new(
        "深入浅出Rust".to_string(),
        "范学雷".to_string(),
        "978-7111577911".to_string(),
    ));
    
    // 列出可借图书
    library.list_available_books();
    
    // 借书
    if let Some(book) = library.find_book_by_isbn("978-1718500440") {
        match book.borrow_book() {
            Ok(()) => println!("成功借阅《{}》", book.title),
            Err(msg) => println!("借阅失败: {}", msg),
        }
    }
    
    // 再次列出可借图书
    println!("\n借书后:");
    library.list_available_books();
}
```

### 练习2：状态机模拟
```rust
#[derive(Debug)]
enum TrafficLight {
    Red,
    Yellow,
    Green,
}

impl TrafficLight {
    fn duration(&self) -> u32 {
        match self {
            TrafficLight::Red => 60,
            TrafficLight::Yellow => 10,
            TrafficLight::Green => 45,
        }
    }
    
    fn next(&self) -> TrafficLight {
        match self {
            TrafficLight::Red => TrafficLight::Green,
            TrafficLight::Green => TrafficLight::Yellow,
            TrafficLight::Yellow => TrafficLight::Red,
        }
    }
    
    fn can_cross(&self) -> bool {
        match self {
            TrafficLight::Green => true,
            _ => false,
        }
    }
}

struct TrafficIntersection {
    current_light: TrafficLight,
    time_remaining: u32,
}

impl TrafficIntersection {
    fn new() -> TrafficIntersection {
        TrafficIntersection {
            current_light: TrafficLight::Red,
            time_remaining: 60,
        }
    }
    
    fn tick(&mut self) {
        if self.time_remaining > 0 {
            self.time_remaining -= 1;
        } else {
            self.current_light = self.current_light.next();
            self.time_remaining = self.current_light.duration();
        }
    }
    
    fn status(&self) -> String {
        format!(
            "当前: {:?} (剩余{}秒) - {}",
            self.current_light,
            self.time_remaining,
            if self.current_light.can_cross() {
                "可以通行"
            } else {
                "禁止通行"
            }
        )
    }
}

fn main() {
    let mut intersection = TrafficIntersection::new();
    
    println!("交通灯状态模拟:");
    for second in 0..130 {
        if second % 10 == 0 {  // 每10秒显示一次状态
            println!("第{}秒: {}", second, intersection.status());
        }
        intersection.tick();
    }
}
```

### 练习3：计算器枚举
```rust
#[derive(Debug)]
enum Operation {
    Add(f64, f64),
    Subtract(f64, f64),
    Multiply(f64, f64),
    Divide(f64, f64),
    Power(f64, f64),
}

impl Operation {
    fn calculate(&self) -> Result<f64, String> {
        match self {
            Operation::Add(a, b) => Ok(a + b),
            Operation::Subtract(a, b) => Ok(a - b),
            Operation::Multiply(a, b) => Ok(a * b),
            Operation::Divide(a, b) => {
                if *b == 0.0 {
                    Err("除数不能为零".to_string())
                } else {
                    Ok(a / b)
                }
            }
            Operation::Power(a, b) => Ok(a.powf(*b)),
        }
    }
    
    fn description(&self) -> String {
        match self {
            Operation::Add(a, b) => format!("{} + {}", a, b),
            Operation::Subtract(a, b) => format!("{} - {}", a, b),
            Operation::Multiply(a, b) => format!("{} × {}", a, b),
            Operation::Divide(a, b) => format!("{} ÷ {}", a, b),
            Operation::Power(a, b) => format!("{}^{}", a, b),
        }
    }
}

struct Calculator {
    history: Vec<(Operation, Result<f64, String>)>,
}

impl Calculator {
    fn new() -> Calculator {
        Calculator {
            history: Vec::new(),
        }
    }
    
    fn execute(&mut self, operation: Operation) -> Result<f64, String> {
        let result = operation.calculate();
        self.history.push((operation, result.clone()));
        result
    }
    
    fn show_history(&self) {
        println!("计算历史:");
        for (i, (op, result)) in self.history.iter().enumerate() {
            match result {
                Ok(value) => println!("  {}: {} = {}", i + 1, op.description(), value),
                Err(msg) => println!("  {}: {} = 错误: {}", i + 1, op.description(), msg),
            }
        }
    }
}

fn main() {
    let mut calc = Calculator::new();
    
    // 执行一些计算
    let operations = vec![
        Operation::Add(10.0, 5.0),
        Operation::Subtract(20.0, 8.0),
        Operation::Multiply(3.0, 4.0),
        Operation::Divide(15.0, 3.0),
        Operation::Divide(10.0, 0.0), // 这会产生错误
        Operation::Power(2.0, 3.0),
    ];
    
    for op in operations {
        match calc.execute(op) {
            Ok(result) => println!("结果: {}", result),
            Err(msg) => println!("错误: {}", msg),
        }
    }
    
    println!();
    calc.show_history();
}
```

## 4.8 常见错误与最佳实践

### 4.8.1 结构体中的借用问题
```rust
// 错误示例：结构体中不能直接存储引用（没有生命周期参数）
/*
struct User {
    username: &str,  // 错误！需要生命周期参数
    email: &str,     // 错误！需要生命周期参数
}
*/

// 正确做法：使用 String 或添加生命周期参数
struct User {
    username: String,
    email: String,
}

// 或者（在后续章节学习生命周期后）
struct UserRef<'a> {
    username: &'a str,
    email: &'a str,
}
```

### 4.8.2 匹配的完整性
```rust
enum Color {
    Red,
    Green,
    Blue,
}

fn color_name(color: Color) -> &'static str {
    // Rust 要求 match 必须覆盖所有情况
    match color {
        Color::Red => "红色",
        Color::Green => "绿色",
        Color::Blue => "蓝色",
        // 如果遗漏任何变体，编译器会报错
    }
}
```

### 4.8.3 使用 derive 自动实现特征
```rust
// 使用 derive 自动实现常用特征
#[derive(Debug, Clone, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 1, y: 2 };
    let p2 = p1.clone(); // Clone trait
    
    println!("{:?}", p1); // Debug trait
    println!("相等吗？{}", p1 == p2); // PartialEq trait
}
```

---

**下一章预告**：第5章将学习模块系统，了解如何组织代码和管理可见性，这对于大型项目开发至关重要。
