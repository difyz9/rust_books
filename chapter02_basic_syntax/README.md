# 第2章 基础语法

## 2.1 变量与可变性

### 2.1.1 变量声明
```rust
fn main() {
    // 不可变变量（默认）
    let x = 5;
    println!("x的值是: {}", x);
    
    // x = 6; // 错误：不能重新赋值给不可变变量
    
    // 可变变量
    let mut y = 5;
    println!("y的值是: {}", y);
    y = 6;
    println!("y的新值是: {}", y);
}
```

### 2.1.2 变量遮蔽（Shadowing）
```rust
fn main() {
    let x = 5;
    let x = x + 1; // 遮蔽之前的x
    {
        let x = x * 2; // 在内部作用域遮蔽
        println!("内部作用域中x的值是: {}", x); // 12
    }
    println!("外部作用域中x的值是: {}", x); // 6
    
    // 遮蔽允许改变类型
    let spaces = "   ";
    let spaces = spaces.len(); // 从&str变为usize
}
```

### 2.1.3 常量
```rust
// 常量必须声明类型，且必须是常量表达式
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
const MAX_POINTS: u32 = 100_000;

fn main() {
    println!("最大分数: {}", MAX_POINTS);
}
```

## 2.2 数据类型

### 2.2.1 标量类型

#### 整数类型
```rust
fn main() {
    // 有符号整数
    let signed_8: i8 = -128;       // -128 到 127
    let signed_16: i16 = -32_768;  // -32,768 到 32,767
    let signed_32: i32 = -2_147_483_648; // 默认整数类型
    let signed_64: i64 = -9_223_372_036_854_775_808;
    let signed_128: i128 = 100;
    let signed_size: isize = 100;  // 取决于架构
    
    // 无符号整数
    let unsigned_8: u8 = 255;      // 0 到 255
    let unsigned_16: u16 = 65_535;
    let unsigned_32: u32 = 4_294_967_295;
    let unsigned_64: u64 = 18_446_744_073_709_551_615;
    let unsigned_128: u128 = 100;
    let unsigned_size: usize = 100; // 通常用于索引
    
    // 整数字面量
    let decimal = 98_222;          // 十进制
    let hex = 0xff;                // 十六进制
    let octal = 0o77;              // 八进制
    let binary = 0b1111_0000;      // 二进制
    let byte = b'A';               // 字节（仅限u8）
}
```

#### 浮点类型
```rust
fn main() {
    let x = 2.0;        // f64（默认）
    let y: f32 = 3.0;   // f32
    
    // 浮点数运算
    let sum = 5.0 + 10.0;
    let difference = 95.5 - 4.3;
    let product = 4.0 * 30.0;
    let quotient = 56.7 / 32.2;
    let remainder = 43.0 % 5.0;
}
```

#### 布尔类型
```rust
fn main() {
    let t = true;
    let f: bool = false; // 显式类型注解
    
    // 布尔运算
    let and = t && f;    // false
    let or = t || f;     // true
    let not = !t;        // false
}
```

#### 字符类型
```rust
fn main() {
    let c = 'z';
    let z: char = 'ℤ'; // 显式类型注解
    let heart_eyed_cat = '😻';
    
    println!("字符: {}, {}, {}", c, z, heart_eyed_cat);
    
    // 字符占用4字节，表示Unicode标量值
    println!("字符'A'的字节数: {}", std::mem::size_of::<char>());
}
```

### 2.2.2 复合类型

#### 元组（Tuple）
```rust
fn main() {
    // 创建元组
    let tup: (i32, f64, u8) = (500, 6.4, 1);
    
    // 解构元组
    let (x, y, z) = tup;
    println!("x: {}, y: {}, z: {}", x, y, z);
    
    // 通过索引访问
    let five_hundred = tup.0;
    let six_point_four = tup.1;
    let one = tup.2;
    
    // 空元组（单元值）
    let unit: () = ();
}
```

#### 数组（Array）
```rust
fn main() {
    // 创建数组
    let a = [1, 2, 3, 4, 5];
    let months = ["January", "February", "March", "April", 
                 "May", "June", "July", "August", "September", 
                 "October", "November", "December"];
    
    // 指定类型和长度
    let a: [i32; 5] = [1, 2, 3, 4, 5];
    
    // 用相同值初始化
    let a = [3; 5]; // [3, 3, 3, 3, 3]
    
    // 访问数组元素
    let first = a[0];
    let second = a[1];
    
    // 数组长度
    println!("数组长度: {}", a.len());
    
    // 数组是栈上的固定大小数据
    println!("数组占用字节数: {}", std::mem::size_of_val(&a));
}
```

## 2.3 函数

### 2.3.1 函数定义
```rust
fn main() {
    println!("Hello, world!");
    another_function();
    function_with_parameter(5);
    function_with_multiple_parameters(5, 'h');
}

fn another_function() {
    println!("另一个函数。");
}

fn function_with_parameter(x: i32) {
    println!("x的值是: {}", x);
}

fn function_with_multiple_parameters(value: i32, unit_label: char) {
    println!("度量值是: {}{}", value, unit_label);
}
```

### 2.3.2 函数返回值
```rust
fn main() {
    let x = five();
    println!("x的值是: {}", x);
    
    let y = plus_one(5);
    println!("y的值是: {}", y);
}

// 返回值函数
fn five() -> i32 {
    5 // 没有分号，这是表达式
}

fn plus_one(x: i32) -> i32 {
    x + 1 // 返回表达式的值
}

// 带return语句的函数
fn early_return(x: i32) -> i32 {
    if x < 0 {
        return 0; // 提前返回
    }
    x * 2
}
```

### 2.3.3 语句与表达式
```rust
fn main() {
    // 语句：执行操作但不返回值
    let y = 6; // 这是一个语句
    
    // 表达式：计算并返回值
    let y = {
        let x = 3;
        x + 1 // 表达式，注意没有分号
    };
    
    println!("y的值是: {}", y);
    
    // 函数调用是表达式
    let z = five();
    
    // 宏调用是表达式
    let a = println!("Hello"); // a的值是()
}

fn five() -> i32 {
    5
}
```

## 2.4 控制流

### 2.4.1 if表达式
```rust
fn main() {
    let number = 3;
    
    // 基本if表达式
    if number < 5 {
        println!("条件为真");
    } else {
        println!("条件为假");
    }
    
    // else if
    if number % 4 == 0 {
        println!("数字能被4整除");
    } else if number % 3 == 0 {
        println!("数字能被3整除");
    } else if number % 2 == 0 {
        println!("数字能被2整除");
    } else {
        println!("数字不能被4、3或2整除");
    }
    
    // 在let语句中使用if
    let condition = true;
    let number = if condition { 5 } else { 6 };
    println!("number的值是: {}", number);
}
```

### 2.4.2 循环

#### loop循环
```rust
fn main() {
    let mut counter = 0;
    
    // 无限循环
    let result = loop {
        counter += 1;
        
        if counter == 10 {
            break counter * 2; // 从循环返回值
        }
    };
    
    println!("结果是: {}", result);
    
    // 循环标签
    let mut count = 0;
    'counting_up: loop {
        println!("count = {}", count);
        let mut remaining = 10;
        
        loop {
            println!("remaining = {}", remaining);
            if remaining == 9 {
                break;
            }
            if count == 2 {
                break 'counting_up; // 跳出外层循环
            }
            remaining -= 1;
        }
        
        count += 1;
    }
    println!("结束计数，count = {}", count);
}
```

#### while循环
```rust
fn main() {
    let mut number = 3;
    
    // while条件循环
    while number != 0 {
        println!("{}!", number);
        number -= 1;
    }
    println!("发射！！！");
    
    // 用while遍历数组（不推荐）
    let a = [10, 20, 30, 40, 50];
    let mut index = 0;
    
    while index < 5 {
        println!("值是: {}", a[index]);
        index += 1;
    }
}
```

#### for循环
```rust
fn main() {
    let a = [10, 20, 30, 40, 50];
    
    // for循环遍历数组（推荐）
    for element in a {
        println!("值是: {}", element);
    }
    
    // 使用Range
    for number in 1..4 {
        println!("{}!", number);
    }
    println!("发射！！！");
    
    // 反向Range
    for number in (1..4).rev() {
        println!("{}!", number);
    }
    
    // 带索引的遍历
    for (index, value) in a.iter().enumerate() {
        println!("索引{}的值是: {}", index, value);
    }
}
```

## 2.5 注释

### 2.5.1 普通注释
```rust
fn main() {
    // 这是行注释
    // 多行注释可以这样写
    // 每行都需要//
    
    /* 这是块注释
       可以跨越多行
       但不常用 */
    
    let lucky_number = 7; // 幸运数字
}
```

### 2.5.2 文档注释
```rust
/// 计算两个数的和
/// 
/// # 示例
/// 
/// ```
/// let result = add(2, 3);
/// assert_eq!(result, 5);
/// ```
fn add(a: i32, b: i32) -> i32 {
    a + b
}

//! 这是crate级别的文档注释
//! 通常放在lib.rs或main.rs的顶部

/**
 * 这也是文档注释
 * 但不常用这种形式
 */
fn multiply(a: i32, b: i32) -> i32 {
    a * b
}
```

## 2.6 实践练习

### 练习1：温度转换器
```rust
fn main() {
    let celsius = 25.0;
    let fahrenheit = celsius_to_fahrenheit(celsius);
    println!("{}°C = {}°F", celsius, fahrenheit);
    
    let fahrenheit = 77.0;
    let celsius = fahrenheit_to_celsius(fahrenheit);
    println!("{}°F = {}°C", fahrenheit, celsius);
}

fn celsius_to_fahrenheit(c: f64) -> f64 {
    c * 9.0 / 5.0 + 32.0
}

fn fahrenheit_to_celsius(f: f64) -> f64 {
    (f - 32.0) * 5.0 / 9.0
}
```

### 练习2：斐波那契数列
```rust
fn main() {
    let n = 10;
    println!("前{}个斐波那契数:", n);
    
    for i in 0..n {
        println!("F({}) = {}", i, fibonacci(i));
    }
}

fn fibonacci(n: u32) -> u32 {
    if n <= 1 {
        n
    } else {
        fibonacci(n - 1) + fibonacci(n - 2)
    }
}

// 优化版本（迭代）
fn fibonacci_iterative(n: u32) -> u32 {
    if n <= 1 {
        return n;
    }
    
    let mut a = 0;
    let mut b = 1;
    
    for _ in 2..=n {
        let temp = a + b;
        a = b;
        b = temp;
    }
    
    b
}
```

### 练习3：猜数字游戏基础版
```rust
fn main() {
    let secret_number = 42;
    let mut attempts = 0;
    let max_attempts = 5;
    
    println!("猜数字游戏！");
    println!("我想了一个1到100之间的数字。");
    
    loop {
        attempts += 1;
        
        if attempts > max_attempts {
            println!("你已经用完了所有机会！答案是{}", secret_number);
            break;
        }
        
        // 模拟用户输入（实际应该从控制台读取）
        let guess = simulate_user_input(attempts);
        println!("第{}次猜测: {}", attempts, guess);
        
        if guess < secret_number {
            println!("太小了！");
        } else if guess > secret_number {
            println!("太大了！");
        } else {
            println!("恭喜！你猜对了！用了{}次尝试。", attempts);
            break;
        }
    }
}

// 模拟用户输入的函数
fn simulate_user_input(attempt: i32) -> i32 {
    match attempt {
        1 => 50,
        2 => 30,
        3 => 40,
        4 => 45,
        5 => 42,
        _ => 42,
    }
}
```

## 2.7 常见错误与解决

### 2.7.1 类型不匹配
```rust
// 错误示例
fn main() {
    let x = 5;
    let y = "5";
    // let sum = x + y; // 错误：不能将整数和字符串相加
}

// 正确做法
fn main() {
    let x = 5;
    let y = "5";
    let y_num: i32 = y.parse().expect("不是有效数字");
    let sum = x + y_num;
    println!("和是: {}", sum);
}
```

### 2.7.2 整数溢出
```rust
fn main() {
    // 在debug模式下会panic，在release模式下会wrap around
    let mut x: u8 = 255;
    // x += 1; // 可能会溢出
    
    // 安全的处理方法
    x = x.saturating_add(1); // 达到最大值时保持不变
    println!("x = {}", x);
    
    // 或者检查溢出
    match x.checked_add(1) {
        Some(val) => println!("结果: {}", val),
        None => println!("溢出了！"),
    }
}
```

### 2.7.3 数组索引越界
```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    
    // 危险：可能越界
    // let element = a[10]; // 运行时panic
    
    // 安全的访问方法
    match a.get(10) {
        Some(value) => println!("值是: {}", value),
        None => println!("索引越界"),
    }
    
    // 或者在已知范围内安全访问
    for i in 0..a.len() {
        println!("a[{}] = {}", i, a[i]);
    }
}
```

## 2.8 最佳实践

### 2.8.1 命名约定
```rust
// 变量和函数：snake_case
let user_name = "Alice";
fn calculate_total() {}

// 常量：SCREAMING_SNAKE_CASE
const MAX_RETRY_COUNT: u32 = 3;

// 类型：PascalCase（后续章节会学到）
struct UserProfile {}
enum Status {}
```

### 2.8.2 代码风格
```rust
fn main() {
    // 使用有意义的变量名
    let temperature_celsius = 25.0;
    let user_age = 30;
    
    // 适当使用空行分组相关代码
    let width = 10;
    let height = 20;
    let area = width * height;
    
    println!("面积是: {}", area);
    
    // 复杂条件时使用临时变量
    let is_adult = user_age >= 18;
    let has_permission = true;
    
    if is_adult && has_permission {
        println!("允许访问");
    }
}
```

---

**下一章预告**：第3章将学习Rust最重要的概念——所有权系统，这是Rust内存安全的核心机制。
