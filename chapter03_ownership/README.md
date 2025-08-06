# 第3章 所有权系统

## 3.1 所有权概念

### 3.1.1 什么是所有权
所有权是Rust最独特和最重要的特性，它使Rust能够在不需要垃圾回收器的情况下保证内存安全。

**所有权规则：**
1. Rust中的每一个值都有一个被称为其所有者（owner）的变量
2. 值在任意时刻有且仅有一个所有者
3. 当所有者（变量）离开作用域，这个值将被丢弃

```rust
fn main() {
    {                      // s 在这里无效，它尚未声明
        let s = "hello";   // 从此处起，s 开始有效
        
        // 使用 s
        println!("{}", s);
    }                      // 此作用域已结束，s 不再有效
}
```

### 3.1.2 内存分配方式

#### 栈内存
```rust
fn main() {
    // 这些都存储在栈上
    let x = 5;
    let y = x; // 复制 x 的值给 y
    
    println!("x = {}, y = {}", x, y); // 两个都可以使用
}
```

#### 堆内存
```rust
fn main() {
    // String 类型存储在堆上
    let s1 = String::from("hello");
    let s2 = s1; // s1 的所有权移动到 s2
    
    // println!("{}", s1); // 错误！s1 已经无效
    println!("{}", s2); // 正确
}
```

### 3.1.3 移动（Move）
```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1; // 移动，不是复制
    
    // s1 现在无效，只有 s2 有效
    println!("{}", s2);
    
    // 这会导致编译错误：
    // println!("{}", s1);
}

// 函数调用也会发生移动
fn takes_ownership(some_string: String) {
    println!("{}", some_string);
} // some_string 离开作用域，内存被释放

fn main() {
    let s = String::from("hello");
    takes_ownership(s); // s 的所有权移动到函数
    
    // println!("{}", s); // 错误！s 已无效
}
```

### 3.1.4 克隆（Clone）
```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone(); // 深拷贝
    
    println!("s1 = {}, s2 = {}", s1, s2); // 两个都可以使用
}
```

### 3.1.5 Copy特征
```rust
fn main() {
    // 实现了 Copy trait 的类型会被复制而不是移动
    let x = 5;
    let y = x; // 复制，x 仍然有效
    
    println!("x = {}, y = {}", x, y);
    
    // 实现 Copy 的类型：
    // - 所有整数类型
    // - 布尔类型
    // - 所有浮点数类型
    // - 字符类型
    // - 元组（如果其包含的类型都实现了Copy）
    let tuple = (5, true, 'a');
    let another_tuple = tuple; // 复制
    println!("{:?} {:?}", tuple, another_tuple);
}
```

## 3.2 引用与借用

### 3.2.1 不可变引用
```rust
fn main() {
    let s1 = String::from("hello");
    
    let len = calculate_length(&s1); // 传递引用
    
    println!("'{}'的长度是{}。", s1, len); // s1 仍然有效
}

fn calculate_length(s: &String) -> usize { // s 是对 String 的引用
    s.len()
} // s 离开作用域，但它并不拥有引用的值，所以值不会被丢弃
```

### 3.2.2 可变引用
```rust
fn main() {
    let mut s = String::from("hello");
    
    change(&mut s); // 传递可变引用
    
    println!("{}", s); // 输出 "hello, world"
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}
```

### 3.2.3 引用的规则
```rust
fn main() {
    let mut s = String::from("hello");
    
    // 规则1：在任意给定时间，要么只能有一个可变引用，要么只能有多个不可变引用
    
    // 正确：多个不可变引用
    let r1 = &s;
    let r2 = &s;
    println!("{} and {}", r1, r2);
    
    // 正确：一个可变引用（r1和r2不再使用）
    let r3 = &mut s;
    println!("{}", r3);
    
    // 错误示例：
    // let r1 = &s;      // 不可变引用
    // let r2 = &mut s;  // 可变引用
    // println!("{}, {}", r1, r2); // 错误！
}
```

### 3.2.4 悬垂引用
```rust
// 这个函数会产生编译错误
fn dangle() -> &String { // 返回一个字符串的引用
    let s = String::from("hello"); // s 是一个新字符串
    
    &s // 返回字符串 s 的引用
} // s 离开作用域，被丢弃。其内存被释放。
  // 危险！返回的引用指向已释放的内存

// 正确的做法：
fn no_dangle() -> String {
    let s = String::from("hello");
    s // 直接返回 String，所有权被移动
}
```

## 3.3 切片（Slice）

### 3.3.1 字符串切片
```rust
fn main() {
    let s = String::from("hello world");
    
    // 字符串切片
    let hello = &s[0..5];   // 或 &s[..5]
    let world = &s[6..11];  // 或 &s[6..]
    let whole = &s[..];     // 整个字符串
    
    println!("{}", hello); // "hello"
    println!("{}", world); // "world"
    println!("{}", whole); // "hello world"
    
    // 字符串字面量就是切片
    let s = "Hello, world!"; // s 的类型是 &str
}
```

### 3.3.2 字符串切片的实际应用
```rust
fn first_word(s: &String) -> &str {
    let bytes = s.as_bytes();
    
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    
    &s[..]
}

fn main() {
    let mut s = String::from("hello world");
    
    let word = first_word(&s); // word 得到值 "hello"
    
    // s.clear(); // 错误！不能在有不可变引用时清空字符串
    
    println!("第一个单词是: {}", word);
}
```

### 3.3.3 改进的函数签名
```rust
// 更好的函数签名：接受 &str 而不是 &String
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();
    
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    
    &s[..]
}

fn main() {
    let my_string = String::from("hello world");
    
    // first_word 适用于 String 的完整切片
    let word = first_word(&my_string[..]);
    
    let my_string_literal = "hello world";
    
    // first_word 适用于字符串字面量的切片
    let word = first_word(&my_string_literal[..]);
    
    // 因为字符串字面量就是字符串切片，
    // 这样写也可以，即不使用切片语法！
    let word = first_word(my_string_literal);
}
```

### 3.3.4 其他类型的切片
```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    
    let slice = &a[1..3]; // 类型是 &[i32]
    
    assert_eq!(slice, &[2, 3]);
    
    // 遍历切片
    for element in slice {
        println!("{}", element);
    }
}
```

## 3.4 所有权与函数

### 3.4.1 传递所有权给函数
```rust
fn main() {
    let s = String::from("hello");  // s 进入作用域
    
    takes_ownership(s);             // s 的值移动到函数里...
                                    // ... 所以到这里不再有效
    
    let x = 5;                      // x 进入作用域
    
    makes_copy(x);                  // x 应该移动函数里，
                                    // 但 i32 是 Copy 的，所以
                                    // 后面可继续使用 x
    
} // 这里, x 先移出了作用域，然后是 s。但因为 s 的值已被移走，
  // 所以不会有特殊操作

fn takes_ownership(some_string: String) { // some_string 进入作用域
    println!("{}", some_string);
} // 这里，some_string 移出作用域并调用 `drop` 方法。占用的内存被释放

fn makes_copy(some_integer: i32) { // some_integer 进入作用域
    println!("{}", some_integer);
} // 这里，some_integer 移出作用域。不会有特殊操作
```

### 3.4.2 返回值与作用域
```rust
fn main() {
    let s1 = gives_ownership();         // gives_ownership 将返回值
                                        // 移给 s1
    
    let s2 = String::from("hello");     // s2 进入作用域
    
    let s3 = takes_and_gives_back(s2);  // s2 被移动到
                                        // takes_and_gives_back 中,
                                        // 它也将返回值移给 s3
} // 这里, s3 移出作用域并被丢弃。s2 也移出作用域，但已被移走，
  // 所以什么也不会发生。s1 移出作用域并被丢弃

fn gives_ownership() -> String {             // gives_ownership 将返回值移动给
                                             // 调用它的函数
    let some_string = String::from("yours"); // some_string 进入作用域
    
    some_string                              // 返回 some_string 并移出给调用的函数
}

// takes_and_gives_back 将传入字符串并返回该值
fn takes_and_gives_back(a_string: String) -> String { // a_string 进入作用域
    
    a_string  // 返回 a_string 并移出给调用的函数
}
```

### 3.4.3 使用引用避免移动
```rust
fn main() {
    let s1 = String::from("hello");
    
    let (s2, len) = calculate_length(s1);
    
    println!("'{}'的长度是{}。", s2, len);
}

fn calculate_length(s: String) -> (String, usize) {
    let length = s.len(); // len() 返回字符串的长度
    
    (s, length)
}

// 更好的方式：使用引用
fn main() {
    let s1 = String::from("hello");
    
    let len = calculate_length(&s1);
    
    println!("'{}'的长度是{}。", s1, len);
}

fn calculate_length(s: &String) -> usize {
    s.len()
}
```

## 3.5 实践练习

### 练习1：字符串处理
```rust
// 编写一个函数，返回字符串中最后一个单词
fn last_word(s: &str) -> &str {
    let bytes = s.as_bytes();
    
    // 从后往前查找空格
    for (i, &item) in bytes.iter().enumerate().rev() {
        if item == b' ' {
            return &s[i + 1..];
        }
    }
    
    // 如果没有空格，整个字符串就是一个单词
    s
}

fn main() {
    let sentence = "The quick brown fox";
    let last = last_word(sentence);
    println!("最后一个单词是: '{}'", last);
    
    let single_word = "hello";
    let last = last_word(single_word);
    println!("最后一个单词是: '{}'", last);
}
```

### 练习2：数组切片操作
```rust
// 找到数组中的最大值和最小值
fn find_min_max(nums: &[i32]) -> (i32, i32) {
    if nums.is_empty() {
        panic!("数组不能为空");
    }
    
    let mut min = nums[0];
    let mut max = nums[0];
    
    for &num in nums {
        if num < min {
            min = num;
        }
        if num > max {
            max = num;
        }
    }
    
    (min, max)
}

fn main() {
    let numbers = [3, 1, 4, 1, 5, 9, 2, 6, 5, 3];
    let (min, max) = find_min_max(&numbers);
    println!("最小值: {}, 最大值: {}", min, max);
    
    // 测试切片
    let slice = &numbers[2..7];
    let (min, max) = find_min_max(slice);
    println!("切片的最小值: {}, 最大值: {}", min, max);
}
```

### 练习3：所有权转移示例
```rust
// 创建一个函数，接受一个字符串向量，返回最长的字符串
fn find_longest_string(strings: Vec<String>) -> Option<String> {
    if strings.is_empty() {
        return None;
    }
    
    let mut longest = String::new();
    
    for string in strings {
        if string.len() > longest.len() {
            longest = string; // 所有权转移
        }
    }
    
    Some(longest)
}

// 更好的版本：使用引用
fn find_longest_string_ref(strings: &[String]) -> Option<&String> {
    if strings.is_empty() {
        return None;
    }
    
    let mut longest = &strings[0];
    
    for string in strings {
        if string.len() > longest.len() {
            longest = string;
        }
    }
    
    Some(longest)
}

fn main() {
    let strings = vec![
        String::from("hello"),
        String::from("world"),
        String::from("rust"),
        String::from("programming"),
    ];
    
    // 使用引用版本，保持所有权
    if let Some(longest) = find_longest_string_ref(&strings) {
        println!("最长的字符串是: '{}'", longest);
    }
    
    // strings 仍然可以使用
    println!("字符串数量: {}", strings.len());
}
```

### 练习4：复杂的借用场景
```rust
struct Person {
    name: String,
    age: u32,
}

impl Person {
    fn new(name: String, age: u32) -> Person {
        Person { name, age }
    }
    
    // 返回对名字的引用
    fn get_name(&self) -> &str {
        &self.name
    }
    
    // 修改年龄
    fn set_age(&mut self, age: u32) {
        self.age = age;
    }
    
    // 获取介绍信息
    fn introduce(&self) -> String {
        format!("我叫{}，今年{}岁", self.name, self.age)
    }
}

fn main() {
    let mut person = Person::new(String::from("Alice"), 25);
    
    // 获取名字的引用
    let name = person.get_name();
    println!("姓名: {}", name);
    
    // 修改年龄
    person.set_age(26);
    
    // 获取介绍
    let intro = person.introduce();
    println!("{}", intro);
}
```

## 3.6 常见错误与解决方案

### 3.6.1 借用检查器错误
```rust
// 错误示例
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &s;      // 不可变借用
    let r2 = &mut s;  // 可变借用 - 错误！
    
    println!("{}, {}", r1, r2);
}

// 正确做法
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &s;      // 不可变借用
    println!("{}", r1); // r1 的最后使用
    
    let r2 = &mut s;  // 可变借用 - 现在可以了
    r2.push_str(" world");
    println!("{}", r2);
}
```

### 3.6.2 移动后使用
```rust
// 错误示例
fn main() {
    let s = String::from("hello");
    let t = s;        // s 被移动
    println!("{}", s); // 错误：s 已经无效
}

// 解决方案1：使用克隆
fn main() {
    let s = String::from("hello");
    let t = s.clone(); // 深拷贝
    println!("{} {}", s, t); // 都可以使用
}

// 解决方案2：使用引用
fn main() {
    let s = String::from("hello");
    let t = &s;       // 借用而不是移动
    println!("{} {}", s, t); // 都可以使用
}
```

## 3.7 高级话题

### 3.7.1 生命周期标注预览
```rust
// 这个函数有生命周期问题（将在后续章节详细学习）
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

fn main() {
    let string1 = String::from("long string is long");
    let string2 = "xyz";
    
    let result = longest(string1.as_str(), string2);
    println!("最长的字符串是 {}", result);
}
```

### 3.7.2 智能指针预览
```rust
use std::rc::Rc;

fn main() {
    // Rc 允许多个所有者（将在后续章节学习）
    let data = Rc::new(String::from("shared data"));
    let data1 = Rc::clone(&data);
    let data2 = Rc::clone(&data);
    
    println!("引用计数: {}", Rc::strong_count(&data));
}
```

## 3.8 最佳实践

### 3.8.1 何时使用移动 vs 借用
```rust
// 当你需要转移所有权时使用移动
fn process_and_take_ownership(data: String) {
    // 处理数据
    println!("处理: {}", data);
    // data 在这里被释放
}

// 当你只需要读取数据时使用不可变借用
fn process_read_only(data: &String) {
    println!("读取: {}", data);
    // 不获取所有权
}

// 当你需要修改数据时使用可变借用
fn process_and_modify(data: &mut String) {
    data.push_str(" (已处理)");
}

fn main() {
    let mut s = String::from("数据");
    
    process_read_only(&s);    // 借用
    process_and_modify(&mut s); // 可变借用
    process_read_only(&s);    // 再次借用
    
    // 最后转移所有权
    process_and_take_ownership(s);
    // s 现在无效
}
```

---

**下一章预告**：第4章将学习结构体与枚举，了解如何创建自定义数据类型来更好地组织和表示数据。
