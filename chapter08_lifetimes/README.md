# 第8章 生命周期

## 8.1 生命周期概述

### 8.1.1 什么是生命周期
生命周期是Rust确保引用有效性的机制，防止悬垂引用的产生。每个引用都有一个生命周期，即引用保持有效的作用域。

```rust
fn main() {
    let r;                // ---------+-- 'a
                         //          |
    {                    //          |
        let x = 5;       // -+-- 'b  |
        r = &x;          //  |       |
    }                    // -+       |
                         //          |
    println!("r: {}", r); // ---------+
}
// 这段代码无法编译，因为 x 的生命周期 'b 比 r 的生命周期 'a 短
```

### 8.1.2 借用检查器
Rust的借用检查器比较作用域来确保所有的借用都是有效的：

```rust
fn main() {
    let x = 5;            // ----------+-- 'b
                         //           |
    let r = &x;          // --+-- 'a  |
                         //   |       |
    println!("r: {}", r); //   |       |
                         // --+       |
}                        // ----------+
// 这段代码可以编译，因为 x 的生命周期 'b 比 r 的生命周期 'a 长
```

## 8.2 函数中的生命周期

### 8.2.1 生命周期标注语法
```rust
// 生命周期参数名称必须以撇号（'）开头，通常都是小写字母
&i32        // 引用
&'a i32     // 带有显式生命周期的引用
&'a mut i32 // 带有显式生命周期的可变引用

// 生命周期标注不会改变引用的生命周期长短
// 它们只是描述了多个引用生命周期相互的关系
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

fn main() {
    let string1 = String::from("abcd");
    let string2 = "xyz";
    
    let result = longest(string1.as_str(), string2);
    println!("最长的字符串是 {}", result);
}
```

### 8.2.2 生命周期标注的规则
```rust
// 情况1：返回值不是引用，不需要生命周期标注
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();
    
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    
    &s[..]
}

// 情况2：多个引用参数，需要标注
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

// 情况3：返回值与其中一个参数有关
fn first<'a>(x: &'a str, _y: &str) -> &'a str {
    x
}

// 错误示例：不能返回局部变量的引用
/*
fn invalid<'a>() -> &'a str {
    let s = String::from("hello");
    &s  // 错误：s 在函数结束时被释放
}
*/

// 正确做法：返回拥有的数据
fn valid() -> String {
    String::from("hello")
}
```

### 8.2.3 生命周期省略规则
Rust编译器使用三条规则来判断引用何时不需要明确的生命周期标注：

1. **输入生命周期**：每一个引用参数都有它自己的生命周期参数
2. **输出生命周期**：如果只有一个输入生命周期参数，那么它被赋予所有输出生命周期参数
3. **方法生命周期**：如果方法有多个输入生命周期参数并且其中一个参数是 `&self` 或 `&mut self`，说明是个对象的方法，那么所有输出生命周期参数被赋予 `self` 的生命周期

```rust
// 应用规则后
fn first_word(s: &str) -> &str {
    // 实际上是 fn first_word<'a>(s: &'a str) -> &'a str
}

fn longest(x: &str, y: &str) -> &str {
    // 无法应用规则，需要手动标注生命周期
}
```

## 8.3 结构体中的生命周期

### 8.3.1 结构体定义中的生命周期标注
```rust
struct ImportantExcerpt<'a> {
    part: &'a str,
}

impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 {
        3
    }
    
    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("请注意：{}", announcement);
        self.part
    }
}

fn main() {
    let novel = String::from("很久很久以前有一个故事。从前...");
    let first_sentence = novel.split('.').next().expect("Could not find a '.'");
    let i = ImportantExcerpt {
        part: first_sentence,
    };
    
    println!("重要摘录: {}", i.part);
    println!("级别: {}", i.level());
    
    let announcement = "今天是个好日子";
    let returned_part = i.announce_and_return_part(announcement);
    println!("返回的部分: {}", returned_part);
}
```

### 8.3.2 静态生命周期
```rust
// 'static 生命周期表示能够存活于整个程序期间
let s: &'static str = "我有一个静态生命周期。";

// 字符串字面值都是 'static 的
static HELLO_WORLD: &str = "Hello, world!";

fn main() {
    println!("{}", s);
    println!("{}", HELLO_WORLD);
}

// 大部分情况下，推荐 'static 生命周期都是因为尝试创建一个悬垂引用
// 或者可用的生命周期不匹配
fn example() -> &'static str {
    "这是一个静态字符串"
}
```

## 8.4 生命周期参数的高级用法

### 8.4.1 多个生命周期参数
```rust
fn compare_and_print<'a, 'b>(x: &'a str, y: &'b str) -> &'a str
where
    'b: 'a,  // 'b 必须比 'a 活得更久
{
    println!("比较 '{}' 和 '{}'", x, y);
    if x.len() > y.len() { x } else { x }  // 总是返回 x
}

// 更复杂的例子
struct Context<'a>(&'a str);

struct Parser<'c, 's> {
    context: &'c Context<'s>,
}

impl<'c, 's> Parser<'c, 's> {
    fn parse(&self) -> Result<(), &'s str> {
        Ok(())
    }
}

fn parse_context<'a>(context: &'a Context) -> Result<(), &'a str> {
    Parser { context }.parse()
}
```

### 8.4.2 生命周期子类型
```rust
// 较长的生命周期可以强制转换为较短的生命周期
fn choose_first<'a: 'b, 'b>(first: &'a str, _: &'b str) -> &'b str {
    first  // 'a: 'b 意味着 'a 至少与 'b 存活得一样久
}

// 实际应用
struct StringHolder<'a> {
    data: &'a str,
}

impl<'a> StringHolder<'a> {
    fn get_data(&self) -> &str {  // 返回的生命周期不超过 'a
        self.data
    }
    
    fn get_first_word(&self) -> &str {
        self.data.split_whitespace().next().unwrap_or("")
    }
}
```

### 8.4.3 Higher-Ranked Trait Bounds (HRTB)
```rust
// for<'a> 语法表示对于任何生命周期 'a
fn apply_to_str<F>(f: F) -> String
where
    F: for<'a> Fn(&'a str) -> &'a str,
{
    let s = "hello world";
    f(s).to_string()
}

fn trim_and_return(s: &str) -> &str {
    s.trim()
}

fn main() {
    let result = apply_to_str(trim_and_return);
    println!("结果: {}", result);
    
    // 使用闭包
    let result2 = apply_to_str(|s| &s[0..5]);
    println!("结果2: {}", result2);
}
```

## 8.5 实践练习

### 练习1：引用计数器
```rust
use std::collections::HashMap;

struct RefCounter<'a> {
    data: HashMap<&'a str, usize>,
}

impl<'a> RefCounter<'a> {
    fn new() -> Self {
        RefCounter {
            data: HashMap::new(),
        }
    }
    
    fn increment(&mut self, key: &'a str) {
        *self.data.entry(key).or_insert(0) += 1;
    }
    
    fn get_count(&self, key: &'a str) -> usize {
        self.data.get(key).copied().unwrap_or(0)
    }
    
    fn most_referenced(&self) -> Option<(&'a str, usize)> {
        self.data
            .iter()
            .max_by_key(|(_, &count)| count)
            .map(|(&key, &count)| (key, count))
    }
    
    fn all_counts(&self) -> Vec<(&'a str, usize)> {
        self.data
            .iter()
            .map(|(&key, &count)| (key, count))
            .collect()
    }
}

fn main() {
    let data = vec!["apple", "banana", "apple", "cherry", "banana", "apple"];
    let mut counter = RefCounter::new();
    
    for item in &data {
        counter.increment(item);
    }
    
    println!("所有计数: {:?}", counter.all_counts());
    
    if let Some((key, count)) = counter.most_referenced() {
        println!("最多引用: {} ({} 次)", key, count);
    }
    
    println!("'apple' 的计数: {}", counter.get_count("apple"));
}
```

### 练习2：文本分析器
```rust
struct TextAnalyzer<'a> {
    text: &'a str,
}

impl<'a> TextAnalyzer<'a> {
    fn new(text: &'a str) -> Self {
        TextAnalyzer { text }
    }
    
    fn word_count(&self) -> usize {
        self.text.split_whitespace().count()
    }
    
    fn char_count(&self) -> usize {
        self.text.chars().count()
    }
    
    fn longest_word(&self) -> Option<&'a str> {
        self.text
            .split_whitespace()
            .max_by_key(|word| word.len())
    }
    
    fn words(&self) -> impl Iterator<Item = &'a str> {
        self.text.split_whitespace()
    }
    
    fn lines(&self) -> impl Iterator<Item = &'a str> {
        self.text.lines()
    }
    
    fn find_word(&self, target: &str) -> Option<&'a str> {
        self.text
            .split_whitespace()
            .find(|&word| word.eq_ignore_ascii_case(target))
    }
    
    fn words_starting_with(&self, prefix: &str) -> Vec<&'a str> {
        self.text
            .split_whitespace()
            .filter(|word| word.starts_with(prefix))
            .collect()
    }
}

struct AnalysisResult<'a> {
    original_text: &'a str,
    word_count: usize,
    char_count: usize,
    longest_word: Option<&'a str>,
    lines: Vec<&'a str>,
}

impl<'a> AnalysisResult<'a> {
    fn print_summary(&self) {
        println!("文本分析结果:");
        println!("原文: \"{}\"", self.original_text);
        println!("单词数: {}", self.word_count);
        println!("字符数: {}", self.char_count);
        
        if let Some(word) = self.longest_word {
            println!("最长单词: \"{}\" ({} 字符)", word, word.len());
        }
        
        println!("行数: {}", self.lines.len());
        for (i, line) in self.lines.iter().enumerate() {
            println!("  第 {} 行: \"{}\"", i + 1, line);
        }
    }
}

fn analyze_text<'a>(text: &'a str) -> AnalysisResult<'a> {
    let analyzer = TextAnalyzer::new(text);
    
    AnalysisResult {
        original_text: text,
        word_count: analyzer.word_count(),
        char_count: analyzer.char_count(),
        longest_word: analyzer.longest_word(),
        lines: analyzer.lines().collect(),
    }
}

fn main() {
    let text = "Hello world!\nThis is a sample text.\nIt has multiple lines and words.";
    
    let result = analyze_text(text);
    result.print_summary();
    
    let analyzer = TextAnalyzer::new(text);
    
    println!("\n查找 'sample': {:?}", analyzer.find_word("sample"));
    println!("以 'This' 开头的单词: {:?}", analyzer.words_starting_with("This"));
    
    println!("\n所有单词:");
    for word in analyzer.words() {
        println!("  {}", word);
    }
}
```

### 练习3：缓存系统
```rust
use std::collections::HashMap;

trait CacheKey {
    fn cache_key(&self) -> String;
}

impl CacheKey for str {
    fn cache_key(&self) -> String {
        self.to_string()
    }
}

impl CacheKey for String {
    fn cache_key(&self) -> String {
        self.clone()
    }
}

impl CacheKey for i32 {
    fn cache_key(&self) -> String {
        self.to_string()
    }
}

struct Cache<'a, T> {
    data: HashMap<String, &'a T>,
    access_count: HashMap<String, usize>,
}

impl<'a, T> Cache<'a, T> {
    fn new() -> Self {
        Cache {
            data: HashMap::new(),
            access_count: HashMap::new(),
        }
    }
    
    fn insert<K: CacheKey>(&mut self, key: K, value: &'a T) {
        let key_str = key.cache_key();
        self.data.insert(key_str.clone(), value);
        self.access_count.insert(key_str, 0);
    }
    
    fn get<K: CacheKey>(&mut self, key: K) -> Option<&'a T> {
        let key_str = key.cache_key();
        if let Some(value) = self.data.get(&key_str) {
            *self.access_count.entry(key_str).or_insert(0) += 1;
            Some(*value)
        } else {
            None
        }
    }
    
    fn remove<K: CacheKey>(&mut self, key: K) -> Option<&'a T> {
        let key_str = key.cache_key();
        self.access_count.remove(&key_str);
        self.data.remove(&key_str)
    }
    
    fn contains_key<K: CacheKey>(&self, key: K) -> bool {
        self.data.contains_key(&key.cache_key())
    }
    
    fn access_count<K: CacheKey>(&self, key: K) -> usize {
        self.access_count
            .get(&key.cache_key())
            .copied()
            .unwrap_or(0)
    }
    
    fn most_accessed(&self) -> Option<(String, usize)> {
        self.access_count
            .iter()
            .max_by_key(|(_, &count)| count)
            .map(|(key, &count)| (key.clone(), count))
    }
    
    fn statistics(&self) -> CacheStats {
        CacheStats {
            total_entries: self.data.len(),
            total_accesses: self.access_count.values().sum(),
            average_accesses: if self.data.is_empty() {
                0.0
            } else {
                self.access_count.values().sum::<usize>() as f64 / self.data.len() as f64
            },
        }
    }
}

struct CacheStats {
    total_entries: usize,
    total_accesses: usize,
    average_accesses: f64,
}

impl CacheStats {
    fn print(&self) {
        println!("缓存统计:");
        println!("  总条目数: {}", self.total_entries);
        println!("  总访问次数: {}", self.total_accesses);
        println!("  平均访问次数: {:.2}", self.average_accesses);
    }
}

fn main() {
    // 创建一些数据
    let data1 = "Hello, world!";
    let data2 = "Rust is awesome!";
    let data3 = "Lifetimes are powerful!";
    let number_data = 42;
    
    let mut cache = Cache::new();
    
    // 插入数据
    cache.insert("greeting", &data1);
    cache.insert("rust_fact", &data2);
    cache.insert("lifetime_fact", &data3);
    cache.insert(123, &number_data);
    
    // 访问数据
    println!("首次访问:");
    if let Some(value) = cache.get("greeting") {
        println!("greeting: {}", value);
    }
    
    // 多次访问同一数据
    for _ in 0..5 {
        cache.get("greeting");
    }
    
    for _ in 0..3 {
        cache.get("rust_fact");
    }
    
    cache.get(123);
    cache.get(123);
    
    println!("\n访问统计:");
    println!("'greeting' 访问次数: {}", cache.access_count("greeting"));
    println!("'rust_fact' 访问次数: {}", cache.access_count("rust_fact"));
    println!("123 访问次数: {}", cache.access_count(123));
    
    if let Some((key, count)) = cache.most_accessed() {
        println!("最多访问的键: {} ({} 次)", key, count);
    }
    
    println!();
    cache.statistics().print();
    
    // 检查是否包含键
    println!("\n包含检查:");
    println!("包含 'greeting': {}", cache.contains_key("greeting"));
    println!("包含 'nonexistent': {}", cache.contains_key("nonexistent"));
    
    // 移除数据
    if let Some(removed) = cache.remove("greeting") {
        println!("\n移除了 'greeting': {}", removed);
    }
    
    println!("移除后包含 'greeting': {}", cache.contains_key("greeting"));
}
```

## 8.6 生命周期的最佳实践

### 8.6.1 何时使用生命周期标注
```rust
// 1. 当函数返回引用时
fn get_first_word<'a>(text: &'a str) -> &'a str {
    text.split_whitespace().next().unwrap_or("")
}

// 2. 当结构体包含引用时
struct Container<'a> {
    data: &'a str,
}

// 3. 当需要明确引用关系时
fn choose<'a>(first: &'a str, second: &'a str, condition: bool) -> &'a str {
    if condition { first } else { second }
}
```

### 8.6.2 避免过度使用生命周期标注
```rust
// 不必要的生命周期标注
fn bad_example<'a>(s: &'a str) {
    println!("{}", s);  // 函数不返回引用，不需要生命周期标注
}

// 简化版本
fn good_example(s: &str) {
    println!("{}", s);
}
```

### 8.6.3 使用 'static 的场景
```rust
// 1. 字符串字面值
const MESSAGE: &'static str = "Hello, world!";

// 2. 全局数据
static COUNTER: std::sync::atomic::AtomicUsize = std::sync::atomic::AtomicUsize::new(0);

// 3. 需要存储到全局状态的引用
fn store_reference(r: &'static str) {
    // 存储引用到全局变量
}
```

---

**下一章预告**：第9章将学习闭包与迭代器，这些函数式编程特性让Rust代码更加简洁和高效。
