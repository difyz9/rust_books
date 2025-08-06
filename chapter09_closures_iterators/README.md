# 第9章 闭包与迭代器

## 9.1 闭包概述

### 9.1.1 什么是闭包
闭包是可以保存在变量中或作为参数传递给其他函数的匿名函数。闭包可以捕获其定义所在作用域中的值。

```rust
fn main() {
    let x = 4;
    
    // 闭包定义和调用
    let equal_to_x = |z| z == x;  // 捕获环境中的 x
    
    let y = 4;
    assert!(equal_to_x(y));
    
    // 更复杂的闭包
    let add = |a, b| {
        println!("计算 {} + {}", a, b);
        a + b
    };
    
    let result = add(1, 2);
    println!("结果: {}", result);
}
```

### 9.1.2 闭包类型推断和标注
```rust
use std::thread;
use std::time::Duration;

fn main() {
    // 类型推断
    let expensive_closure = |num| {
        println!("计算缓慢...");
        thread::sleep(Duration::from_secs(2));
        num
    };
    
    // 显式类型标注
    let expensive_closure_annotated = |num: u32| -> u32 {
        println!("计算缓慢...");
        thread::sleep(Duration::from_secs(2));
        num
    };
    
    // 不同的语法形式
    fn  add_one_v1   (x: u32) -> u32 { x + 1 }  // 函数
    let add_one_v2 = |x: u32| -> u32 { x + 1 }; // 完整标注的闭包
    let add_one_v3 = |x|             { x + 1 }; // 类型推断的闭包
    let add_one_v4 = |x|               x + 1  ; // 单表达式闭包
}
```

### 9.1.3 闭包捕获环境的方式
```rust
fn main() {
    // 1. 不可变借用
    let list = vec![1, 2, 3];
    println!("调用闭包前: {:?}", list);
    
    let only_borrows = || println!("从闭包中: {:?}", list);
    
    println!("调用闭包前: {:?}", list);
    only_borrows();
    println!("调用闭包后: {:?}", list);
    
    // 2. 可变借用
    let mut list = vec![1, 2, 3];
    println!("调用闭包前: {:?}", list);
    
    let mut borrows_mutably = || list.push(7);
    
    borrows_mutably();
    println!("调用闭包后: {:?}", list);
    
    // 3. 获取所有权
    let list = vec![1, 2, 3];
    println!("调用闭包前: {:?}", list);
    
    thread::spawn(move || println!("从线程中: {:?}", list))
        .join()
        .unwrap();
}
```

## 9.2 Fn 特质

### 9.2.1 三种 Fn 特质
```rust
// FnOnce：只能调用一次，会消费捕获的变量
// FnMut：可调用多次，可以改变环境
// Fn：可调用多次，不能改变环境

fn call_once<F>(f: F) where F: FnOnce() {
    f();
}

fn call_mut<F>(mut f: F) where F: FnMut() {
    f();
    f();
}

fn call_fn<F>(f: F) where F: Fn() {
    f();
    f();
}

fn main() {
    let s = String::from("hello");
    
    // FnOnce - 移动捕获的值
    let fn_once = move || {
        println!("{}", s);
        drop(s);  // 消费 s
    };
    call_once(fn_once);
    
    // FnMut - 可变借用
    let mut counter = 0;
    let mut fn_mut = || {
        counter += 1;
        println!("计数: {}", counter);
    };
    call_mut(fn_mut);
    
    // Fn - 不可变借用
    let message = "Hello, world!";
    let fn_closure = || println!("{}", message);
    call_fn(fn_closure);
}
```

### 9.2.2 实际应用：缓存/记忆化
```rust
use std::collections::HashMap;
use std::hash::Hash;

struct Cacher<T, K, V>
where
    T: Fn(&K) -> V,
    K: Eq + Hash + Clone,
    V: Clone,
{
    calculation: T,
    values: HashMap<K, V>,
}

impl<T, K, V> Cacher<T, K, V>
where
    T: Fn(&K) -> V,
    K: Eq + Hash + Clone,
    V: Clone,
{
    fn new(calculation: T) -> Cacher<T, K, V> {
        Cacher {
            calculation,
            values: HashMap::new(),
        }
    }
    
    fn value(&mut self, arg: K) -> V {
        match self.values.get(&arg) {
            Some(v) => v.clone(),
            None => {
                let v = (self.calculation)(&arg);
                self.values.insert(arg.clone(), v.clone());
                v
            }
        }
    }
}

fn main() {
    let mut expensive_result = Cacher::new(|num: &i32| {
        println!("计算缓慢... {}", num);
        std::thread::sleep(std::time::Duration::from_secs(1));
        num * num
    });
    
    println!("结果: {}", expensive_result.value(10));
    println!("结果: {}", expensive_result.value(10)); // 从缓存中获取
    println!("结果: {}", expensive_result.value(5));
}
```

## 9.3 迭代器

### 9.3.1 创建迭代器
```rust
fn main() {
    let v = vec![1, 2, 3];
    
    // 创建迭代器的方法
    let iter1 = v.iter();        // 不可变引用迭代器
    let iter2 = v.iter().cloned(); // 克隆迭代器
    let iter3 = v.into_iter();   // 获取所有权的迭代器
    
    // 可变引用迭代器
    let mut v_mut = vec![1, 2, 3];
    let iter4 = v_mut.iter_mut();
    
    // 手动迭代
    let v = vec![1, 2, 3];
    let mut iter = v.iter();
    
    println!("{:?}", iter.next()); // Some(1)
    println!("{:?}", iter.next()); // Some(2)
    println!("{:?}", iter.next()); // Some(3)
    println!("{:?}", iter.next()); // None
}
```

### 9.3.2 Iterator 特质
```rust
trait Iterator {
    type Item;
    
    fn next(&mut self) -> Option<Self::Item>;
    
    // 默认实现的方法
    fn size_hint(&self) -> (usize, Option<usize>) { (0, None) }
    fn count(self) -> usize { self.fold(0, |count, _| count + 1) }
    fn collect<B: FromIterator<Self::Item>>(self) -> B;
    // ... 更多方法
}

// 自定义迭代器
struct Counter {
    current: u32,
    max: u32,
}

impl Counter {
    fn new(max: u32) -> Counter {
        Counter { current: 0, max }
    }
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

fn main() {
    let mut counter = Counter::new(5);
    
    while let Some(value) = counter.next() {
        println!("{}", value);
    }
    
    // 使用迭代器方法
    let sum: u32 = Counter::new(5).sum();
    println!("总和: {}", sum);
}
```

### 9.3.3 迭代器适配器
```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // map - 转换每个元素
    let doubled: Vec<i32> = v.iter().map(|x| x * 2).collect();
    println!("翻倍: {:?}", doubled);
    
    // filter - 过滤元素
    let even: Vec<i32> = v.iter().filter(|&x| x % 2 == 0).cloned().collect();
    println!("偶数: {:?}", even);
    
    // enumerate - 添加索引
    for (index, value) in v.iter().enumerate() {
        println!("索引 {}: 值 {}", index, value);
    }
    
    // zip - 合并两个迭代器
    let names = vec!["Alice", "Bob", "Charlie"];
    let ages = vec![25, 30, 35];
    
    for (name, age) in names.iter().zip(ages.iter()) {
        println!("{} 今年 {} 岁", name, age);
    }
    
    // chain - 连接迭代器
    let v1 = vec![1, 2, 3];
    let v2 = vec![4, 5, 6];
    let chained: Vec<i32> = v1.iter().chain(v2.iter()).cloned().collect();
    println!("连接: {:?}", chained);
    
    // take - 取前n个元素
    let first_three: Vec<i32> = v.iter().take(3).cloned().collect();
    println!("前三个: {:?}", first_three);
    
    // skip - 跳过前n个元素
    let skip_two: Vec<i32> = v.iter().skip(2).cloned().collect();
    println!("跳过前两个: {:?}", skip_two);
}
```

### 9.3.4 消费适配器
```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // collect - 收集到集合
    let collected: Vec<i32> = v.iter().cloned().collect();
    
    // reduce/fold - 归约
    let sum = v.iter().fold(0, |acc, x| acc + x);
    println!("总和: {}", sum);
    
    let product = v.iter().fold(1, |acc, x| acc * x);
    println!("乘积: {}", product);
    
    // find - 查找第一个匹配元素
    let found = v.iter().find(|&&x| x > 3);
    println!("第一个大于3的数: {:?}", found);
    
    // any/all - 检查条件
    let has_even = v.iter().any(|&x| x % 2 == 0);
    let all_positive = v.iter().all(|&x| x > 0);
    println!("有偶数: {}, 都是正数: {}", has_even, all_positive);
    
    // partition - 分割
    let (even, odd): (Vec<i32>, Vec<i32>) = v.iter()
        .cloned()
        .partition(|&x| x % 2 == 0);
    println!("偶数: {:?}, 奇数: {:?}", even, odd);
    
    // for_each - 对每个元素执行操作
    v.iter().for_each(|x| println!("处理: {}", x));
}
```

## 9.4 实践练习

### 练习1：函数式数据处理
```rust
#[derive(Debug, Clone)]
struct Student {
    name: String,
    age: u32,
    grades: Vec<f64>,
}

impl Student {
    fn new(name: String, age: u32, grades: Vec<f64>) -> Self {
        Student { name, age, grades }
    }
    
    fn average_grade(&self) -> f64 {
        if self.grades.is_empty() {
            0.0
        } else {
            self.grades.iter().sum::<f64>() / self.grades.len() as f64
        }
    }
}

fn analyze_students(students: Vec<Student>) {
    println!("=== 学生数据分析 ===");
    
    // 1. 过滤出成绩优秀的学生（平均分 >= 85）
    let excellent_students: Vec<_> = students
        .iter()
        .filter(|student| student.average_grade() >= 85.0)
        .collect();
    
    println!("优秀学生 (平均分 >= 85):");
    excellent_students.iter().for_each(|student| {
        println!("  {}: {:.2}", student.name, student.average_grade());
    });
    
    // 2. 计算所有学生的总体平均分
    let overall_average = students
        .iter()
        .map(|student| student.average_grade())
        .fold(0.0, |acc, grade| acc + grade) / students.len() as f64;
    
    println!("总体平均分: {:.2}", overall_average);
    
    // 3. 找到年龄最大和最小的学生
    let oldest = students.iter().max_by_key(|student| student.age);
    let youngest = students.iter().min_by_key(|student| student.age);
    
    if let Some(old) = oldest {
        println!("年龄最大: {} ({} 岁)", old.name, old.age);
    }
    if let Some(young) = youngest {
        println!("年龄最小: {} ({} 岁)", young.name, young.age);
    }
    
    // 4. 按年龄分组统计
    let (adults, minors): (Vec<_>, Vec<_>) = students
        .iter()
        .partition(|student| student.age >= 18);
    
    println!("成年学生: {} 人, 未成年学生: {} 人", adults.len(), minors.len());
    
    // 5. 成绩分布
    let all_grades: Vec<f64> = students
        .iter()
        .flat_map(|student| student.grades.iter())
        .cloned()
        .collect();
    
    let grade_ranges = [
        (90.0..=100.0, "A"),
        (80.0..90.0, "B"),
        (70.0..80.0, "C"),
        (60.0..70.0, "D"),
        (0.0..60.0, "F"),
    ];
    
    println!("成绩分布:");
    for (range, letter) in grade_ranges.iter() {
        let count = all_grades
            .iter()
            .filter(|&&grade| range.contains(&grade))
            .count();
        println!("  {}: {} 个", letter, count);
    }
}

fn main() {
    let students = vec![
        Student::new("Alice".to_string(), 20, vec![95.0, 87.0, 92.0]),
        Student::new("Bob".to_string(), 19, vec![78.0, 82.0, 85.0]),
        Student::new("Charlie".to_string(), 17, vec![88.0, 91.0, 89.0]),
        Student::new("Diana".to_string(), 21, vec![76.0, 79.0, 83.0]),
        Student::new("Eve".to_string(), 18, vec![93.0, 96.0, 94.0]),
    ];
    
    analyze_students(students);
}
```

### 练习2：自定义迭代器
```rust
use std::collections::VecDeque;

// 斐波那契数列迭代器
struct Fibonacci {
    current: u64,
    next: u64,
}

impl Fibonacci {
    fn new() -> Self {
        Fibonacci { current: 0, next: 1 }
    }
}

impl Iterator for Fibonacci {
    type Item = u64;
    
    fn next(&mut self) -> Option<Self::Item> {
        let current = self.current;
        self.current = self.next;
        self.next = current + self.next;
        Some(current)
    }
}

// 滑动窗口迭代器
struct SlidingWindow<I, T> {
    inner: I,
    window: VecDeque<T>,
    size: usize,
}

impl<I, T> SlidingWindow<I, T>
where
    I: Iterator<Item = T>,
    T: Clone,
{
    fn new(mut inner: I, size: usize) -> Self {
        let mut window = VecDeque::new();
        
        // 填充初始窗口
        for _ in 0..size {
            if let Some(item) = inner.next() {
                window.push_back(item);
            } else {
                break;
            }
        }
        
        SlidingWindow { inner, window, size }
    }
}

impl<I, T> Iterator for SlidingWindow<I, T>
where
    I: Iterator<Item = T>,
    T: Clone,
{
    type Item = Vec<T>;
    
    fn next(&mut self) -> Option<Self::Item> {
        if self.window.len() < self.size {
            None
        } else {
            let result = self.window.iter().cloned().collect();
            
            // 移除第一个元素，添加新元素
            self.window.pop_front();
            if let Some(next_item) = self.inner.next() {
                self.window.push_back(next_item);
            }
            
            Some(result)
        }
    }
}

// 扩展 Iterator trait
trait IteratorExt: Iterator {
    fn sliding_window(self, size: usize) -> SlidingWindow<Self, Self::Item>
    where
        Self: Sized,
        Self::Item: Clone,
    {
        SlidingWindow::new(self, size)
    }
}

impl<I: Iterator> IteratorExt for I {}

fn main() {
    println!("=== 斐波那契数列 ===");
    let fib: Vec<u64> = Fibonacci::new().take(10).collect();
    println!("前10个斐波那契数: {:?}", fib);
    
    println!("\n=== 滑动窗口 ===");
    let data = vec![1, 2, 3, 4, 5, 6, 7, 8, 9];
    let windows: Vec<Vec<i32>> = data.iter().cloned().sliding_window(3).collect();
    
    println!("原数据: {:?}", data);
    println!("大小为3的滑动窗口:");
    for (i, window) in windows.iter().enumerate() {
        println!("  窗口 {}: {:?}", i, window);
    }
    
    // 计算滑动平均
    let averages: Vec<f64> = data
        .iter()
        .cloned()
        .sliding_window(3)
        .map(|window| {
            let sum: i32 = window.iter().sum();
            sum as f64 / window.len() as f64
        })
        .collect();
    
    println!("滑动平均: {:?}", averages);
    
    println!("\n=== 组合使用 ===");
    // 使用斐波那契数列的滑动窗口
    let fib_windows: Vec<Vec<u64>> = Fibonacci::new()
        .take(8)
        .sliding_window(3)
        .collect();
    
    println!("斐波那契数列的滑动窗口:");
    for (i, window) in fib_windows.iter().enumerate() {
        println!("  窗口 {}: {:?}", i, window);
    }
}
```

### 练习3：函数组合和流水线处理
```rust
use std::collections::HashMap;

// 数据处理流水线
trait Pipeline<T> {
    fn process(self, input: T) -> T;
}

struct TextProcessor {
    operations: Vec<Box<dyn Fn(String) -> String>>,
}

impl TextProcessor {
    fn new() -> Self {
        TextProcessor {
            operations: Vec::new(),
        }
    }
    
    fn add_operation<F>(mut self, op: F) -> Self
    where
        F: Fn(String) -> String + 'static,
    {
        self.operations.push(Box::new(op));
        self
    }
    
    fn trim(self) -> Self {
        self.add_operation(|s| s.trim().to_string())
    }
    
    fn to_lowercase(self) -> Self {
        self.add_operation(|s| s.to_lowercase())
    }
    
    fn to_uppercase(self) -> Self {
        self.add_operation(|s| s.to_uppercase())
    }
    
    fn replace_chars(self, from: char, to: char) -> Self {
        self.add_operation(move |s| s.replace(from, &to.to_string()))
    }
    
    fn filter_words<F>(self, predicate: F) -> Self
    where
        F: Fn(&str) -> bool + 'static,
    {
        self.add_operation(move |s| {
            s.split_whitespace()
                .filter(|word| predicate(word))
                .collect::<Vec<_>>()
                .join(" ")
        })
    }
    
    fn execute(self, input: String) -> String {
        self.operations
            .into_iter()
            .fold(input, |acc, op| op(acc))
    }
}

// 数值处理流水线
struct NumberProcessor<T> {
    operations: Vec<Box<dyn Fn(T) -> T>>,
}

impl<T> NumberProcessor<T>
where
    T: Clone + 'static,
{
    fn new() -> Self {
        NumberProcessor {
            operations: Vec::new(),
        }
    }
    
    fn add_operation<F>(mut self, op: F) -> Self
    where
        F: Fn(T) -> T + 'static,
    {
        self.operations.push(Box::new(op));
        self
    }
    
    fn execute(self, input: T) -> T {
        self.operations
            .into_iter()
            .fold(input, |acc, op| op(acc))
    }
}

impl NumberProcessor<f64> {
    fn add(self, value: f64) -> Self {
        self.add_operation(move |x| x + value)
    }
    
    fn multiply(self, value: f64) -> Self {
        self.add_operation(move |x| x * value)
    }
    
    fn square(self) -> Self {
        self.add_operation(|x| x * x)
    }
    
    fn sqrt(self) -> Self {
        self.add_operation(|x| x.sqrt())
    }
    
    fn abs(self) -> Self {
        self.add_operation(|x| x.abs())
    }
}

// 集合处理工具
fn process_data<T, F, R>(data: Vec<T>, processor: F) -> Vec<R>
where
    F: Fn(T) -> R,
{
    data.into_iter().map(processor).collect()
}

fn group_by<T, K, F>(data: Vec<T>, key_fn: F) -> HashMap<K, Vec<T>>
where
    K: Eq + std::hash::Hash,
    F: Fn(&T) -> K,
{
    let mut groups = HashMap::new();
    
    for item in data {
        let key = key_fn(&item);
        groups.entry(key).or_insert_with(Vec::new).push(item);
    }
    
    groups
}

fn main() {
    println!("=== 文本处理流水线 ===");
    
    let text_processor = TextProcessor::new()
        .trim()
        .to_lowercase()
        .replace_chars('-', ' ')
        .filter_words(|word| word.len() > 2);
    
    let input_text = "  Hello-World-This-Is-A-Test  ";
    let result = text_processor.execute(input_text.to_string());
    println!("输入: '{}'", input_text);
    println!("输出: '{}'", result);
    
    println!("\n=== 数值处理流水线 ===");
    
    let number_processor = NumberProcessor::new()
        .add(10.0)
        .multiply(2.0)
        .square()
        .sqrt();
    
    let numbers = vec![-5.0, 0.0, 3.0, 7.0, 12.0];
    let processed_numbers: Vec<f64> = numbers
        .iter()
        .map(|&x| number_processor.clone().execute(x))
        .collect();
    
    println!("原始数值: {:?}", numbers);
    println!("处理后: {:?}", processed_numbers);
    
    println!("\n=== 数据分组处理 ===");
    
    #[derive(Debug, Clone)]
    struct Person {
        name: String,
        age: u32,
        department: String,
    }
    
    let people = vec![
        Person { name: "Alice".to_string(), age: 25, department: "Engineering".to_string() },
        Person { name: "Bob".to_string(), age: 30, department: "Marketing".to_string() },
        Person { name: "Charlie".to_string(), age: 28, department: "Engineering".to_string() },
        Person { name: "Diana".to_string(), age: 35, department: "HR".to_string() },
        Person { name: "Eve".to_string(), age: 27, department: "Marketing".to_string() },
    ];
    
    // 按部门分组
    let by_department = group_by(people.clone(), |p| p.department.clone());
    
    println!("按部门分组:");
    for (dept, members) in by_department {
        println!("  {}: {} 人", dept, members.len());
        for person in members {
            println!("    {} ({}岁)", person.name, person.age);
        }
    }
    
    // 按年龄段分组
    let by_age_group = group_by(people, |p| {
        match p.age {
            0..=25 => "青年",
            26..=35 => "中年",
            _ => "老年",
        }
    });
    
    println!("\n按年龄段分组:");
    for (age_group, members) in by_age_group {
        let avg_age = members.iter().map(|p| p.age).sum::<u32>() as f64 / members.len() as f64;
        println!("  {}: {} 人, 平均年龄: {:.1}岁", age_group, members.len(), avg_age);
    }
}

// 实现 Clone for NumberProcessor (简化版本)
impl<T> Clone for NumberProcessor<T> {
    fn clone(&self) -> Self {
        // 注意：这只是一个简化的实现，实际中闭包不能直接clone
        // 在实际应用中，你可能需要不同的设计
        NumberProcessor::new()
    }
}
```

## 9.5 性能考虑

### 9.5.1 零成本抽象
```rust
// 迭代器在编译时会被优化为等效的循环
fn traditional_loop(v: &[i32]) -> i32 {
    let mut sum = 0;
    for i in 0..v.len() {
        sum += v[i];
    }
    sum
}

fn iterator_version(v: &[i32]) -> i32 {
    v.iter().sum()  // 编译后性能与上面相同
}

// 复杂的迭代器链也会被优化
fn complex_processing(v: &[i32]) -> Vec<i32> {
    v.iter()
        .filter(|&&x| x > 0)
        .map(|x| x * 2)
        .filter(|&&x| x < 100)
        .cloned()
        .collect()
}
```

### 9.5.2 惰性求值
```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // 迭代器适配器是惰性的，只有在调用消费适配器时才会执行
    let iter = v.iter()
        .map(|x| {
            println!("处理: {}", x);  // 这不会立即执行
            x * 2
        });
    
    println!("创建了迭代器");
    
    // 只有在这里才会真正执行上面的map
    let collected: Vec<i32> = iter.collect();
    println!("结果: {:?}", collected);
}
```

---

**下一章预告**：第10章将学习智能指针，了解Box、Rc、RefCell等高级内存管理工具。
