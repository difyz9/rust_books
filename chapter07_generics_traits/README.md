# 第7章 泛型与特质

## 7.1 泛型概述

### 7.1.1 什么是泛型
泛型允许我们编写可以处理多种类型的代码，而不需要为每种类型重复实现相同的逻辑。

```rust
// 不使用泛型的重复代码
fn largest_i32(list: &[i32]) -> &i32 {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}

fn largest_char(list: &[char]) -> &char {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}

// 使用泛型消除重复
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}

fn main() {
    let number_list = vec![34, 50, 25, 100, 65];
    let result = largest(&number_list);
    println!("最大数字是 {}", result);
    
    let char_list = vec!['y', 'm', 'a', 'q'];
    let result = largest(&char_list);
    println!("最大字符是 {}", result);
}
```

### 7.1.2 在结构体中使用泛型
```rust
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn new(x: T, y: T) -> Self {
        Point { x, y }
    }
    
    fn x(&self) -> &T {
        &self.x
    }
}

// 针对特定类型的实现
impl Point<f32> {
    fn distance_from_origin(&self) -> f32 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}

// 多个泛型参数
struct Point3D<T, U, V> {
    x: T,
    y: U,
    z: V,
}

impl<T, U, V> Point3D<T, U, V> {
    fn mixup<W, X, Y>(self, other: Point3D<W, X, Y>) -> Point3D<T, X, Y> {
        Point3D {
            x: self.x,
            y: other.y,
            z: other.z,
        }
    }
}

fn main() {
    let integer_point = Point::new(5, 10);
    let float_point = Point::new(1.0, 4.0);
    
    println!("integer_point.x = {}", integer_point.x());
    println!("float_point 到原点的距离 = {}", float_point.distance_from_origin());
    
    let p1 = Point3D { x: 5, y: 10.4, z: "hello" };
    let p2 = Point3D { x: "world", y: 'c', z: true };
    let p3 = p1.mixup(p2);
    println!("p3.x = {}, p3.y = {}, p3.z = {}", p3.x, p3.y, p3.z);
}
```

### 7.1.3 在枚举中使用泛型
```rust
// 标准库中的泛型枚举
enum Option<T> {
    Some(T),
    None,
}

enum Result<T, E> {
    Ok(T),
    Err(E),
}

// 自定义泛型枚举
enum Container<T> {
    Single(T),
    Double(T, T),
    Triple(T, T, T),
}

impl<T> Container<T> {
    fn count(&self) -> usize {
        match self {
            Container::Single(_) => 1,
            Container::Double(_, _) => 2,
            Container::Triple(_, _, _) => 3,
        }
    }
}

fn main() {
    let single_int = Container::Single(42);
    let double_string = Container::Double("hello".to_string(), "world".to_string());
    let triple_float = Container::Triple(1.1, 2.2, 3.3);
    
    println!("single_int 包含 {} 个元素", single_int.count());
    println!("double_string 包含 {} 个元素", double_string.count());
    println!("triple_float 包含 {} 个元素", triple_float.count());
}
```

## 7.2 特质（Traits）

### 7.2.1 定义特质
```rust
trait Summary {
    fn summarize(&self) -> String;
    
    // 默认实现
    fn summarize_author(&self) -> String {
        format!("(作者信息不可用)")
    }
}

struct NewsArticle {
    headline: String,
    location: String,
    author: String,
    content: String,
}

impl Summary for NewsArticle {
    fn summarize(&self) -> String {
        format!("{}, 作者: {} ({})", self.headline, self.author, self.location)
    }
    
    fn summarize_author(&self) -> String {
        format!("@{}", self.author)
    }
}

struct Tweet {
    username: String,
    content: String,
    reply: bool,
    retweet: bool,
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)
    }
}

fn main() {
    let tweet = Tweet {
        username: String::from("horse_ebooks"),
        content: String::from("当然，正如你可能已经知道的，人们"),
        reply: false,
        retweet: false,
    };
    
    println!("1 条新推文：{}", tweet.summarize());
    println!("推文作者：{}", tweet.summarize_author()); // 使用默认实现
    
    let article = NewsArticle {
        headline: String::from("企鹅队赢得了史丹利杯冠军！"),
        location: String::from("匹兹堡，宾夕法尼亚州，美国"),
        author: String::from("伊瑟夫"),
        content: String::from("匹兹堡企鹅队再次成为了..."),
    };
    
    println!("新文章发布！{}", article.summarize());
    println!("文章作者：{}", article.summarize_author());
}
```

### 7.2.2 特质作为参数
```rust
// 参数语法
fn notify(item: &impl Summary) {
    println!("突发新闻！{}", item.summarize());
}

// 特质绑定语法
fn notify_bound<T: Summary>(item: &T) {
    println!("突发新闻！{}", item.summarize());
}

// 多个特质绑定
trait Display {
    fn display(&self) -> String;
}

fn some_function<T: Summary + Display>(item: &T) {
    println!("{}", item.summarize());
    println!("{}", item.display());
}

// 使用 where 子句
fn some_function_where<T, U>(t: &T, u: &U) -> String
where
    T: Display + Clone,
    U: Clone + std::fmt::Debug,
{
    format!("{} {:?}", t.display(), u)
}
```

### 7.2.3 返回实现特质的类型
```rust
fn returns_summarizable() -> impl Summary {
    Tweet {
        username: String::from("horse_ebooks"),
        content: String::from("当然，正如你可能已经知道的，人们"),
        reply: false,
        retweet: false,
    }
}

// 注意：不能返回不同的类型
/*
fn returns_summarizable_wrong(switch: bool) -> impl Summary {
    if switch {
        NewsArticle { ... }  // 错误！
    } else {
        Tweet { ... }
    }
}
*/
```

### 7.2.4 使用特质绑定有条件地实现方法
```rust
use std::fmt::Display;

struct Pair<T> {
    x: T,
    y: T,
}

impl<T> Pair<T> {
    fn new(x: T, y: T) -> Self {
        Self { x, y }
    }
}

impl<T: Display + PartialOrd> Pair<T> {
    fn cmp_display(&self) {
        if self.x >= self.y {
            println!("最大值是 x = {}", self.x);
        } else {
            println!("最大值是 y = {}", self.y);
        }
    }
}

fn main() {
    let pair = Pair::new(10, 20);
    pair.cmp_display(); // 只有当 T 实现了 Display + PartialOrd 才能调用
}
```

## 7.3 常用特质

### 7.3.1 Clone 和 Copy
```rust
#[derive(Clone)]
struct Point {
    x: i32,
    y: i32,
}

#[derive(Clone, Copy)]
struct SimplePoint {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 1, y: 2 };
    let p2 = p1.clone(); // 显式克隆
    // let p3 = p1; // 这会移动 p1
    
    let sp1 = SimplePoint { x: 1, y: 2 };
    let sp2 = sp1; // 自动复制（因为实现了 Copy）
    let sp3 = sp1; // sp1 仍然可用
    
    println!("p2: ({}, {})", p2.x, p2.y);
    println!("sp2: ({}, {})", sp2.x, sp2.y);
    println!("sp3: ({}, {})", sp3.x, sp3.y);
}
```

### 7.3.2 Debug 和 Display
```rust
use std::fmt;

#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl fmt::Display for Rectangle {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "Rectangle({}x{})", self.width, self.height)
    }
}

fn main() {
    let rect = Rectangle { width: 30, height: 50 };
    
    println!("Debug: {:?}", rect);      // 使用 Debug
    println!("Display: {}", rect);      // 使用 Display
    println!("Pretty Debug: {:#?}", rect); // 美化的 Debug
}
```

### 7.3.3 PartialEq 和 Eq
```rust
#[derive(Debug, PartialEq)]
struct Person {
    name: String,
    age: u32,
}

impl Person {
    fn new(name: String, age: u32) -> Self {
        Person { name, age }
    }
}

fn main() {
    let person1 = Person::new("Alice".to_string(), 30);
    let person2 = Person::new("Alice".to_string(), 30);
    let person3 = Person::new("Bob".to_string(), 25);
    
    println!("person1 == person2: {}", person1 == person2); // true
    println!("person1 == person3: {}", person1 == person3); // false
}
```

### 7.3.4 PartialOrd 和 Ord
```rust
#[derive(Debug, PartialEq, PartialOrd)]
struct Height(u32);

#[derive(Debug, PartialEq, Eq, PartialOrd, Ord)]
enum Priority {
    Low,
    Medium,
    High,
    Critical,
}

fn main() {
    let h1 = Height(170);
    let h2 = Height(180);
    
    println!("h1 < h2: {}", h1 < h2); // true
    
    let p1 = Priority::Medium;
    let p2 = Priority::High;
    
    println!("p1 < p2: {}", p1 < p2); // true
    
    let mut priorities = vec![Priority::Low, Priority::Critical, Priority::Medium, Priority::High];
    priorities.sort();
    println!("排序后的优先级: {:?}", priorities);
}
```

## 7.4 特质对象

### 7.4.1 动态分发
```rust
trait Draw {
    fn draw(&self);
}

struct Circle {
    radius: f64,
}

struct Rectangle {
    width: f64,
    height: f64,
}

impl Draw for Circle {
    fn draw(&self) {
        println!("绘制圆形，半径: {}", self.radius);
    }
}

impl Draw for Rectangle {
    fn draw(&self) {
        println!("绘制矩形，{}x{}", self.width, self.height);
    }
}

struct Screen {
    components: Vec<Box<dyn Draw>>,
}

impl Screen {
    fn new() -> Self {
        Screen {
            components: Vec::new(),
        }
    }
    
    fn add_component(&mut self, component: Box<dyn Draw>) {
        self.components.push(component);
    }
    
    fn run(&self) {
        for component in self.components.iter() {
            component.draw();
        }
    }
}

fn main() {
    let mut screen = Screen::new();
    
    screen.add_component(Box::new(Circle { radius: 5.0 }));
    screen.add_component(Box::new(Rectangle { width: 10.0, height: 20.0 }));
    
    screen.run();
}
```

### 7.4.2 对象安全性
```rust
// 对象安全的特质
trait ObjectSafe {
    fn method(&self);
}

// 不是对象安全的特质
trait NotObjectSafe {
    fn generic_method<T>(&self, x: T);  // 泛型方法
    fn returning_self() -> Self;        // 返回 Self
}

// 解决方案：使用关联类型
trait Iterator {
    type Item;
    
    fn next(&mut self) -> Option<Self::Item>;
}

struct Counter {
    current: u32,
    max: u32,
}

impl Iterator for Counter {
    type Item = u32;
    
    fn next(&mut self) -> Option<Self::Item> {
        if self.current < self.max {
            let current = self.current;
            self.current += 1;
            Some(current)
        } else {
            None
        }
    }
}
```

## 7.5 高级特质特性

### 7.5.1 关联类型
```rust
trait Iterator {
    type Item;  // 关联类型
    
    fn next(&mut self) -> Option<Self::Item>;
}

// 与泛型的区别
trait Iterator2<T> {
    fn next(&mut self) -> Option<T>;
}

// 实现时更清晰
impl Iterator for Vec<i32> {
    type Item = i32;  // 明确指定关联类型
    
    fn next(&mut self) -> Option<Self::Item> {
        // 实现细节...
        None
    }
}

// 如果使用泛型，会有多个实现
// impl Iterator2<i32> for Vec<i32> { ... }
// impl Iterator2<String> for Vec<i32> { ... }  // 这样会很混乱
```

### 7.5.2 默认泛型参数
```rust
use std::ops::Add;

#[derive(Debug, Clone, Copy, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

impl Add for Point {
    type Output = Point;
    
    fn add(self, other: Point) -> Point {
        Point {
            x: self.x + other.x,
            y: self.y + other.y,
        }
    }
}

// 自定义 Add 实现，添加不同类型
impl Add<i32> for Point {
    type Output = Point;
    
    fn add(self, scalar: i32) -> Point {
        Point {
            x: self.x + scalar,
            y: self.y + scalar,
        }
    }
}

fn main() {
    let p1 = Point { x: 1, y: 0 };
    let p2 = Point { x: 2, y: 3 };
    
    println!("{:?} + {:?} = {:?}", p1, p2, p1 + p2);
    println!("{:?} + 5 = {:?}", p1, p1 + 5);
}
```

### 7.5.3 完全限定语法
```rust
trait Pilot {
    fn fly(&self);
}

trait Wizard {
    fn fly(&self);
}

struct Human;

impl Pilot for Human {
    fn fly(&self) {
        println!("飞机起飞");
    }
}

impl Wizard for Human {
    fn fly(&self) {
        println!("魔法飞行");
    }
}

impl Human {
    fn fly(&self) {
        println!("摆臂飞行");
    }
}

trait Animal {
    fn baby_name() -> String;
}

struct Dog;

impl Dog {
    fn baby_name() -> String {
        String::from("Spot")
    }
}

impl Animal for Dog {
    fn baby_name() -> String {
        String::from("puppy")
    }
}

fn main() {
    let person = Human;
    
    person.fly();               // 调用 Human 的方法
    Pilot::fly(&person);        // 调用 Pilot 的方法
    Wizard::fly(&person);       // 调用 Wizard 的方法
    
    // 完全限定语法
    <Human as Pilot>::fly(&person);
    <Human as Wizard>::fly(&person);
    
    println!("A baby dog is called a {}", Dog::baby_name());
    println!("A baby dog is called a {}", <Dog as Animal>::baby_name());
}
```

### 7.5.4 超特质（Supertrait）
```rust
use std::fmt;

trait OutlinePrint: fmt::Display {
    fn outline_print(&self) {
        let output = self.to_string();
        let len = output.len();
        println!("{}", "*".repeat(len + 4));
        println!("*{}*", " ".repeat(len + 2));
        println!("* {} *", output);
        println!("*{}*", " ".repeat(len + 2));
        println!("{}", "*".repeat(len + 4));
    }
}

struct Point {
    x: i32,
    y: i32,
}

impl fmt::Display for Point {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}

impl OutlinePrint for Point {}

fn main() {
    let p = Point { x: 1, y: 3 };
    p.outline_print();
}
```

## 7.6 实践练习

### 练习1：泛型容器
```rust
use std::fmt::Display;

struct Container<T> {
    items: Vec<T>,
}

impl<T> Container<T> {
    fn new() -> Self {
        Container { items: Vec::new() }
    }
    
    fn add(&mut self, item: T) {
        self.items.push(item);
    }
    
    fn len(&self) -> usize {
        self.items.len()
    }
    
    fn get(&self, index: usize) -> Option<&T> {
        self.items.get(index)
    }
    
    fn is_empty(&self) -> bool {
        self.items.is_empty()
    }
}

impl<T: Display> Container<T> {
    fn print_all(&self) {
        for (i, item) in self.items.iter().enumerate() {
            println!("Item {}: {}", i, item);
        }
    }
}

impl<T: PartialEq> Container<T> {
    fn contains(&self, item: &T) -> bool {
        self.items.contains(item)
    }
    
    fn find(&self, item: &T) -> Option<usize> {
        self.items.iter().position(|x| x == item)
    }
}

impl<T: Clone> Container<T> {
    fn duplicate(&self) -> Self {
        Container {
            items: self.items.clone(),
        }
    }
}

fn main() {
    let mut int_container = Container::new();
    int_container.add(1);
    int_container.add(2);
    int_container.add(3);
    
    println!("整数容器长度: {}", int_container.len());
    int_container.print_all();
    
    println!("包含 2: {}", int_container.contains(&2));
    println!("查找 3 的位置: {:?}", int_container.find(&3));
    
    let cloned_container = int_container.duplicate();
    println!("克隆容器长度: {}", cloned_container.len());
    
    let mut string_container = Container::new();
    string_container.add("hello".to_string());
    string_container.add("world".to_string());
    
    println!("\n字符串容器:");
    string_container.print_all();
}
```

### 练习2：形状系统
```rust
use std::f64::consts::PI;

trait Shape {
    fn area(&self) -> f64;
    fn perimeter(&self) -> f64;
    
    fn description(&self) -> String {
        format!("面积: {:.2}, 周长: {:.2}", self.area(), self.perimeter())
    }
}

trait Drawable {
    fn draw(&self);
}

trait Comparable: Shape {
    fn compare_area(&self, other: &dyn Shape) -> std::cmp::Ordering {
        self.area().partial_cmp(&other.area()).unwrap_or(std::cmp::Ordering::Equal)
    }
}

#[derive(Debug, Clone)]
struct Circle {
    radius: f64,
}

#[derive(Debug, Clone)]
struct Rectangle {
    width: f64,
    height: f64,
}

#[derive(Debug, Clone)]
struct Triangle {
    a: f64,
    b: f64,
    c: f64,
}

impl Circle {
    fn new(radius: f64) -> Self {
        Circle { radius }
    }
}

impl Shape for Circle {
    fn area(&self) -> f64 {
        PI * self.radius * self.radius
    }
    
    fn perimeter(&self) -> f64 {
        2.0 * PI * self.radius
    }
}

impl Drawable for Circle {
    fn draw(&self) {
        println!("绘制圆形: 半径 = {}", self.radius);
    }
}

impl Comparable for Circle {}

impl Rectangle {
    fn new(width: f64, height: f64) -> Self {
        Rectangle { width, height }
    }
}

impl Shape for Rectangle {
    fn area(&self) -> f64 {
        self.width * self.height
    }
    
    fn perimeter(&self) -> f64 {
        2.0 * (self.width + self.height)
    }
}

impl Drawable for Rectangle {
    fn draw(&self) {
        println!("绘制矩形: {}x{}", self.width, self.height);
    }
}

impl Comparable for Rectangle {}

impl Triangle {
    fn new(a: f64, b: f64, c: f64) -> Result<Self, String> {
        // 验证三角形不等式
        if a + b > c && b + c > a && a + c > b {
            Ok(Triangle { a, b, c })
        } else {
            Err("无效的三角形边长".to_string())
        }
    }
}

impl Shape for Triangle {
    fn area(&self) -> f64 {
        // 使用海伦公式
        let s = (self.a + self.b + self.c) / 2.0;
        (s * (s - self.a) * (s - self.b) * (s - self.c)).sqrt()
    }
    
    fn perimeter(&self) -> f64 {
        self.a + self.b + self.c
    }
}

impl Drawable for Triangle {
    fn draw(&self) {
        println!("绘制三角形: 边长 = {}, {}, {}", self.a, self.b, self.c);
    }
}

impl Comparable for Triangle {}

fn draw_shapes(shapes: &[Box<dyn Drawable>]) {
    for shape in shapes {
        shape.draw();
    }
}

fn analyze_shapes(shapes: &[Box<dyn Shape>]) {
    for (i, shape) in shapes.iter().enumerate() {
        println!("形状 {}: {}", i + 1, shape.description());
    }
    
    if shapes.len() >= 2 {
        let largest = shapes.iter()
            .max_by(|a, b| a.area().partial_cmp(&b.area()).unwrap())
            .unwrap();
        println!("最大面积: {:.2}", largest.area());
    }
}

fn main() {
    let circle = Circle::new(5.0);
    let rectangle = Rectangle::new(4.0, 6.0);
    let triangle = Triangle::new(3.0, 4.0, 5.0).unwrap();
    
    // 作为特质对象使用
    let shapes: Vec<Box<dyn Shape>> = vec![
        Box::new(circle.clone()),
        Box::new(rectangle.clone()),
        Box::new(triangle.clone()),
    ];
    
    let drawables: Vec<Box<dyn Drawable>> = vec![
        Box::new(circle.clone()),
        Box::new(rectangle.clone()),
        Box::new(triangle.clone()),
    ];
    
    println!("绘制所有形状:");
    draw_shapes(&drawables);
    
    println!("\n分析所有形状:");
    analyze_shapes(&shapes);
    
    println!("\n比较面积:");
    println!("圆形 vs 矩形: {:?}", circle.compare_area(&rectangle));
    println!("矩形 vs 三角形: {:?}", rectangle.compare_area(&triangle));
}
```

### 练习3：通用数据处理器
```rust
trait Processor<T> {
    type Output;
    
    fn process(&self, input: T) -> Self::Output;
}

trait Validator<T> {
    fn validate(&self, input: &T) -> Result<(), String>;
}

struct StringProcessor;
struct NumberProcessor;
struct ListProcessor<P> {
    item_processor: P,
}

impl Processor<String> for StringProcessor {
    type Output = String;
    
    fn process(&self, input: String) -> Self::Output {
        input.to_uppercase().trim().to_string()
    }
}

impl Validator<String> for StringProcessor {
    fn validate(&self, input: &String) -> Result<(), String> {
        if input.is_empty() {
            Err("字符串不能为空".to_string())
        } else if input.len() > 100 {
            Err("字符串太长".to_string())
        } else {
            Ok(())
        }
    }
}

impl Processor<i32> for NumberProcessor {
    type Output = f64;
    
    fn process(&self, input: i32) -> Self::Output {
        (input as f64).sqrt()
    }
}

impl Validator<i32> for NumberProcessor {
    fn validate(&self, input: &i32) -> Result<(), String> {
        if *input < 0 {
            Err("数字不能为负数".to_string())
        } else {
            Ok(())
        }
    }
}

impl<T, P> Processor<Vec<T>> for ListProcessor<P>
where
    P: Processor<T>,
{
    type Output = Vec<P::Output>;
    
    fn process(&self, input: Vec<T>) -> Self::Output {
        input.into_iter()
            .map(|item| self.item_processor.process(item))
            .collect()
    }
}

impl<T, P> Validator<Vec<T>> for ListProcessor<P>
where
    P: Validator<T>,
{
    fn validate(&self, input: &Vec<T>) -> Result<(), String> {
        if input.is_empty() {
            return Err("列表不能为空".to_string());
        }
        
        for (i, item) in input.iter().enumerate() {
            if let Err(e) = self.item_processor.validate(item) {
                return Err(format!("第{}个元素验证失败: {}", i + 1, e));
            }
        }
        
        Ok(())
    }
}

fn process_with_validation<T, P>(processor: &P, input: T) -> Result<P::Output, String>
where
    P: Processor<T> + Validator<T>,
{
    processor.validate(&input)?;
    Ok(processor.process(input))
}

fn main() {
    let string_processor = StringProcessor;
    let number_processor = NumberProcessor;
    let list_processor = ListProcessor {
        item_processor: StringProcessor,
    };
    
    // 处理字符串
    let string_input = "  hello world  ".to_string();
    match process_with_validation(&string_processor, string_input) {
        Ok(result) => println!("字符串处理结果: '{}'", result),
        Err(e) => println!("字符串处理错误: {}", e),
    }
    
    // 处理数字
    let number_input = 16;
    match process_with_validation(&number_processor, number_input) {
        Ok(result) => println!("数字处理结果: {}", result),
        Err(e) => println!("数字处理错误: {}", e),
    }
    
    // 处理负数（应该失败）
    let negative_input = -4;
    match process_with_validation(&number_processor, negative_input) {
        Ok(result) => println!("负数处理结果: {}", result),
        Err(e) => println!("负数处理错误: {}", e),
    }
    
    // 处理字符串列表
    let string_list = vec![
        "hello".to_string(),
        "world".to_string(),
        "rust".to_string(),
    ];
    match process_with_validation(&list_processor, string_list) {
        Ok(result) => println!("列表处理结果: {:?}", result),
        Err(e) => println!("列表处理错误: {}", e),
    }
}
```

---

**下一章预告**：第8章将学习生命周期，这是Rust中另一个重要概念，确保引用的有效性和内存安全。
