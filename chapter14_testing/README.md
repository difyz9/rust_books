# 第14章 测试

## 14.1 测试概述

### 14.1.1 测试的重要性
测试是软件开发过程中不可或缺的一部分，它帮助我们：
- **验证代码正确性**：确保代码按预期工作
- **防止回归**：在代码变更时及时发现问题
- **文档化行为**：测试本身就是代码行为的文档
- **提高信心**：让开发者敢于重构和优化代码

### 14.1.2 Rust中的测试类型
Rust支持多种类型的测试：
- **单元测试**：测试单个模块或函数的功能
- **集成测试**：测试多个模块协同工作的情况
- **文档测试**：确保文档中的示例代码能够正常工作
- **基准测试**：测量代码的性能表现

### 14.1.3 测试函数的解剖
```rust
#[test]  // 测试属性标记
fn test_function_name() {  // 函数名应该描述测试内容
    // 安排（Arrange）：设置测试数据和条件
    let input = 42;
    let expected = 84;
    
    // 行动（Act）：执行被测试的代码
    let result = double(input);
    
    // 断言（Assert）：验证结果
    assert_eq!(result, expected);
}

fn double(x: i32) -> i32 {
    x * 2
}
```

## 14.2 单元测试

### 14.2.1 基本测试结构
```rust
// src/lib.rs
pub fn add(left: usize, right: usize) -> usize {
    left + right
}

pub fn subtract(left: usize, right: usize) -> usize {
    left - right
}

#[derive(Debug, PartialEq)]
pub struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    pub fn new(width: u32, height: u32) -> Rectangle {
        Rectangle { width, height }
    }
    
    pub fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
    
    pub fn area(&self) -> u32 {
        self.width * self.height
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add() {
        let result = add(2, 2);
        assert_eq!(result, 4);
    }
    
    #[test]
    fn test_subtract() {
        let result = subtract(10, 5);
        assert_eq!(result, 5);
    }

    #[test]
    fn larger_can_hold_smaller() {
        let larger = Rectangle::new(8, 7);
        let smaller = Rectangle::new(5, 1);
        assert!(larger.can_hold(&smaller));
    }

    #[test]
    fn smaller_cannot_hold_larger() {
        let larger = Rectangle::new(8, 7);
        let smaller = Rectangle::new(5, 1);
        assert!(!smaller.can_hold(&larger));
    }
    
    #[test]
    fn rectangle_area() {
        let rect = Rectangle::new(10, 5);
        assert_eq!(rect.area(), 50);
    }
}
```
    width: u32,
    height: u32,
}

impl Rectangle {
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}
```

### 14.2.2 测试断言宏详解
```rust
#[cfg(test)]
mod assertion_tests {
    #[test]
    fn test_assert_macros() {
        // assert! - 布尔断言
        assert!(true);
        assert!(2 + 2 == 4);
        
        // assert_eq! - 相等断言
        assert_eq!(2 + 2, 4);
        assert_eq!("hello", "hello");
        
        // assert_ne! - 不等断言
        assert_ne!(2 + 2, 5);
        assert_ne!("hello", "world");
    }
    
    #[test]
    fn test_custom_assert_messages() {
        let name = "Alice";
        let age = 25;
        
        assert!(
            age >= 18,
            "用户{}未满18岁，实际年龄: {}",
            name, age
        );
        
        assert_eq!(
            age, 25,
            "期望年龄为25，但实际为: {}",
            age
        );
    }
    
    #[test]
    fn test_floating_point_comparison() {
        let a = 0.1 + 0.2;
        let b = 0.3;
        
        // 浮点数比较需要使用误差范围
        let epsilon = 1e-10;
        assert!((a - b).abs() < epsilon, "浮点数不相等: {} vs {}", a, b);
    }
}
```

### 14.2.3 测试异常情况
```rust
pub struct Guess {
    value: i32,
}

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 || value > 100 {
            panic!("猜测值必须在1到100之间，得到的值是{}。", value);
        }
        
        Guess { value }
    }
    
    pub fn value(&self) -> i32 {
        self.value
    }
}

#[cfg(test)]
mod panic_tests {
    use super::*;

    #[test]
    #[should_panic]
    fn greater_than_100() {
        Guess::new(200);
    }
    
    #[test]
    #[should_panic(expected = "猜测值必须在1到100之间")]
    fn less_than_1() {
        Guess::new(0);
    }
    
    #[test]
    fn valid_guess() {
        let guess = Guess::new(50);
        assert_eq!(guess.value(), 50);
    }
}
```

### 14.2.4 使用Result进行测试
```rust
#[cfg(test)]
mod result_tests {
    #[test]
    fn test_with_result() -> Result<(), String> {
        let result = 2 + 2;
        
        if result == 4 {
            Ok(())
        } else {
            Err(String::from("2 + 2 不等于 4"))
        }
    }
    
    #[test]
    fn test_parse_number() -> Result<(), Box<dyn std::error::Error>> {
        let number_str = "42";
        let number: i32 = number_str.parse()?;
        assert_eq!(number, 42);
        Ok(())
    }
}
```
```

## 14.2 集成测试

### 14.2.1 测试目录结构
```
adder/
├── Cargo.toml
├── src/
│   └── lib.rs
└── tests/
    ├── integration_test.rs
    └── common/
        └── mod.rs
```

### 14.2.2 集成测试示例
```rust
// tests/integration_test.rs
use adder;

mod common;

#[test]
fn it_adds_two() {
    common::setup();
    assert_eq!(4, adder::add_two(2));
}
```

```rust
// tests/common/mod.rs
pub fn setup() {
    // 设置代码会在这里
    println!("Setting up test environment");
}
```

## 14.3 测试组织与控制

### 14.3.1 忽略测试
```rust
#[test]
fn it_works() {
    assert_eq!(2 + 2, 4);
}

#[test]
#[ignore]
fn expensive_test() {
    // 需要一个小时才能运行的代码
}
```

### 14.3.2 运行特定测试
```bash
# 运行所有测试
cargo test

# 运行特定测试
cargo test test_name

# 运行包含特定字符串的测试
cargo test add

# 运行被忽略的测试
cargo test -- --ignored

# 并行测试
cargo test -- --test-threads=1

# 显示输出
cargo test -- --show-output
```

## 14.4 模拟与测试替身

### 14.4.1 使用trait进行模拟
```rust
pub trait Messenger {
    fn send(&self, msg: &str);
}

pub struct LimitTracker<'a, T: Messenger> {
    messenger: &'a T,
    value: usize,
    max: usize,
}

impl<'a, T> LimitTracker<'a, T>
where
    T: Messenger,
{
    pub fn new(messenger: &T, max: usize) -> LimitTracker<T> {
        LimitTracker {
            messenger,
            value: 0,
            max,
        }
    }

    pub fn set_value(&mut self, value: usize) {
        self.value = value;

        let percentage_of_max = self.value as f64 / self.max as f64;

        if percentage_of_max >= 1.0 {
            self.messenger.send("Error: You are over your quota!");
        } else if percentage_of_max >= 0.9 {
            self.messenger
                .send("Urgent warning: You've used up over 90% of your quota!");
        } else if percentage_of_max >= 0.75 {
            self.messenger
                .send("Warning: You've used up over 75% of your quota!");
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::cell::RefCell;

    struct MockMessenger {
        sent_messages: RefCell<Vec<String>>,
    }

    impl MockMessenger {
        fn new() -> MockMessenger {
            MockMessenger {
                sent_messages: RefCell::new(vec![]),
            }
        }
    }

    impl Messenger for MockMessenger {
        fn send(&self, message: &str) {
            self.sent_messages.borrow_mut().push(String::from(message));
        }
    }

    #[test]
    fn it_sends_an_over_75_percent_warning_message() {
        let mock_messenger = MockMessenger::new();
        let mut limit_tracker = LimitTracker::new(&mock_messenger, 100);

        limit_tracker.set_value(80);

        assert_eq!(mock_messenger.sent_messages.borrow().len(), 1);
    }
}
```

## 14.5 基准测试

### 14.5.1 使用Criterion
```toml
[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }

[[bench]]
name = "my_benchmark"
harness = false
```

```rust
// benches/my_benchmark.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn fibonacci(n: u64) -> u64 {
    match n {
        0 => 1,
        1 => 1,
        n => fibonacci(n-1) + fibonacci(n-2),
    }
}

fn criterion_benchmark(c: &mut Criterion) {
    c.bench_function("fib 20", |b| b.iter(|| fibonacci(black_box(20))));
}

criterion_group!(benches, criterion_benchmark);
criterion_main!(benches);
```

## 14.6 属性测试

### 14.6.1 使用proptest
```toml
[dev-dependencies]
proptest = "1.0"
```

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use proptest::prelude::*;

    proptest! {
        #[test]
        fn test_addition_is_commutative(a in 0i32..1000, b in 0i32..1000) {
            prop_assert_eq!(a + b, b + a);
        }

        #[test]
        fn test_sort_doesnt_lose_elements(mut vec in prop::collection::vec(0i32..100, 0..100)) {
            let original_len = vec.len();
            vec.sort();
            prop_assert_eq!(vec.len(), original_len);
        }
    }
}
```

## 14.7 实践练习

### 练习1：完整的测试套件
```rust
// src/lib.rs
pub struct Calculator {
    value: f64,
}

impl Calculator {
    pub fn new() -> Self {
        Calculator { value: 0.0 }
    }

    pub fn add(&mut self, n: f64) -> &mut Self {
        self.value += n;
        self
    }

    pub fn subtract(&mut self, n: f64) -> &mut Self {
        self.value -= n;
        self
    }

    pub fn multiply(&mut self, n: f64) -> &mut Self {
        self.value *= n;
        self
    }

    pub fn divide(&mut self, n: f64) -> Result<&mut Self, String> {
        if n == 0.0 {
            Err("Cannot divide by zero".to_string())
        } else {
            self.value /= n;
            Ok(self)
        }
    }

    pub fn result(&self) -> f64 {
        self.value
    }

    pub fn clear(&mut self) -> &mut Self {
        self.value = 0.0;
        self
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_new() {
        let calc = Calculator::new();
        assert_eq!(calc.result(), 0.0);
    }

    #[test]
    fn test_add() {
        let mut calc = Calculator::new();
        calc.add(5.0);
        assert_eq!(calc.result(), 5.0);
    }

    #[test]
    fn test_chaining() {
        let mut calc = Calculator::new();
        calc.add(5.0).multiply(2.0).subtract(3.0);
        assert_eq!(calc.result(), 7.0);
    }

    #[test]
    fn test_divide_by_zero() {
        let mut calc = Calculator::new();
        calc.add(10.0);
        let result = calc.divide(0.0);
        assert!(result.is_err());
        assert_eq!(result.unwrap_err(), "Cannot divide by zero");
    }

    #[test]
    fn test_clear() {
        let mut calc = Calculator::new();
        calc.add(100.0).clear();
        assert_eq!(calc.result(), 0.0);
    }
}
```

---

**下一章预告**：第15章将学习I/O操作，包括文件读写、网络编程和异步I/O。
