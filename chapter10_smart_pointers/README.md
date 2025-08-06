# 第10章 智能指针

## 10.1 智能指针概述

### 10.1.1 什么是智能指针
智能指针是一种数据结构，它们的行为类似指针，但也拥有额外的元数据和功能。智能指针的概念并不是Rust独有的，它们起源于C++，现在存在于其他语言中。

**普通引用与智能指针的区别：**
- 引用只是借用数据的指针
- 智能指针拥有其指向的数据

**常见的智能指针：**
- `Box<T>`：在堆上分配值
- `Rc<T>`：引用计数智能指针，允许多个所有者
- `Ref<T>` 和 `RefMut<T>`：通过 `RefCell<T>` 访问，在运行时而非编译时执行借用检查

### 10.1.2 Deref trait 和 Drop trait
智能指针通常使用结构体实现，并实现了 `Deref` 和 `Drop` trait：
- `Deref` trait 允许智能指针结构体实例表现得像引用一样
- `Drop` trait 允许你自定义当智能指针离开作用域时运行的代码

## 10.2 Box<T> - 堆上数据

### 10.2.1 基本使用和应用场景
```rust
fn main() {
    // 在堆上存储一个i32值
    let b = Box::new(5);
    println!("b = {}", b);
    
    // Box实现了Deref trait，所以可以像引用一样使用
    let x = 5;
    let y = Box::new(x);
    
    assert_eq!(5, x);
    assert_eq!(5, *y);  // 解引用Box
}
```

**使用Box<T>的场景：**
1. 当有一个在编译时未知大小的类型，而又想要在需要确切大小的上下文中使用它的值时
2. 当有大量数据并希望在确保数据不被拷贝的情况下转移所有权的时候
3. 当希望拥有一个值并只关心它的类型是否实现了特定 trait 而不是其具体类型的时候

### 10.2.2 递归类型与Box
```rust
// 没有Box的递归类型会导致编译错误
// enum List {
//     Cons(i32, List),  // 错误：递归类型有无限大小
//     Nil,
// }

// 使用Box解决递归类型问题
#[derive(Debug)]
enum List {
    Cons(i32, Box<List>),
    Nil,
}

use crate::List::{Cons, Nil};

impl List {
    // 创建新列表
    fn new() -> List {
        Nil
    }
    
    // 在列表前面添加元素
    fn prepend(self, elem: i32) -> List {
        Cons(elem, Box::new(self))
    }
    
    // 返回列表长度
    fn len(&self) -> usize {
        match *self {
            Cons(_, ref tail) => 1 + tail.len(),
            Nil => 0
        }
    }
    
    // 返回列表的字符串表示
    fn stringify(&self) -> String {
        match *self {
            Cons(head, ref tail) => {
                format!("{}, {}", head, tail.stringify())
            },
            Nil => {
                format!("Nil")
            },
        }
    }
}

fn main() {
    let mut list = List::new();
    
    list = list.prepend(1);
    list = list.prepend(2);
    list = list.prepend(3);
    
    println!("列表长度: {}", list.len());
    println!("列表内容: {}", list.stringify());
}
```

### 10.2.3 Box的内存布局
```rust
use std::mem;

fn main() {
    let x = 5i32;
    let boxed = Box::new(x);
    
    println!("x的大小: {} bytes", mem::size_of_val(&x));
    println!("Box<i32>的大小: {} bytes", mem::size_of_val(&boxed));
    println!("指针的大小: {} bytes", mem::size_of::<*const i32>());
    
    // Box只是一个指向堆数据的指针
    // 在64位系统上，Box<T>总是8字节大小，不管T是什么
}
```

## 10.3 Rc<T> - 引用计数智能指针

### 10.3.1 共享所有权的需求
有时候，单个值可能有多个所有者。例如，在图数据结构中，多个边可能指向相同的节点，而这个节点从概念上讲为所有指向它的边所拥有。

```rust
use std::rc::Rc;

#[derive(Debug)]
enum List {
    Cons(i32, Rc<List>),
    Nil,
}

use crate::List::{Cons, Nil};

fn main() {
    let a = Rc::new(Cons(5, Rc::new(Cons(10, Rc::new(Nil)))));
    println!("创建a后的引用计数 = {}", Rc::strong_count(&a));
    
    let b = Cons(3, Rc::clone(&a));
    println!("创建b后的引用计数 = {}", Rc::strong_count(&a));
    
    {
        let c = Cons(4, Rc::clone(&a));
        println!("创建c后的引用计数 = {}", Rc::strong_count(&a));
    }
    
    println!("c超出作用域后的引用计数 = {}", Rc::strong_count(&a));
}
```

### 10.3.2 Rc的使用注意事项
```rust
use std::rc::Rc;

fn main() {
    let data = Rc::new(vec![1, 2, 3, 4, 5]);
    
    // Rc::clone只是增加引用计数，不会深拷贝数据
    let data1 = Rc::clone(&data);
    let data2 = Rc::clone(&data);
    
    println!("引用计数: {}", Rc::strong_count(&data));
    
    // Rc只允许不可变引用
    // data.push(6);  // 错误：不能修改Rc内的数据
    
    // 要修改数据需要结合RefCell
    drop(data1);
    println!("drop data1后的引用计数: {}", Rc::strong_count(&data));
}
```

### 10.3.3 Weak引用避免循环引用
```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

#[derive(Debug)]
struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,
    children: RefCell<Vec<Rc<Node>>>,
}

fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });

    println!("leaf的父节点 = {:?}", leaf.parent.borrow().upgrade());
    println!("leaf的强引用计数 = {}", Rc::strong_count(&leaf));
    println!("leaf的弱引用计数 = {}", Rc::weak_count(&leaf));

    {
        let branch = Rc::new(Node {
            value: 5,
            parent: RefCell::new(Weak::new()),
            children: RefCell::new(vec![Rc::clone(&leaf)]),
        });

        *leaf.parent.borrow_mut() = Rc::downgrade(&branch);

        println!("branch的强引用计数 = {}", Rc::strong_count(&branch));
        println!("branch的弱引用计数 = {}", Rc::weak_count(&branch));

        println!("leaf的强引用计数 = {}", Rc::strong_count(&leaf));
        println!("leaf的弱引用计数 = {}", Rc::weak_count(&leaf));
    }

    println!("leaf的父节点 = {:?}", leaf.parent.borrow().upgrade());
    println!("leaf的强引用计数 = {}", Rc::strong_count(&leaf));
    println!("leaf的弱引用计数 = {}", Rc::weak_count(&leaf));
}
```

## 10.4 RefCell<T> - 内部可变性

### 10.4.1 内部可变性模式
内部可变性是Rust的一个设计模式，它允许你即使在有不可变引用时也可以改变数据，这通常是借用规则所不允许的。

```rust
use std::cell::RefCell;

fn main() {
    let data = RefCell::new(5);
    
    // 获取不可变借用
    let borrowed = data.borrow();
    println!("借用的值: {}", *borrowed);
    
    // 在不可变借用结束后才能获取可变借用
    drop(borrowed);
    
    // 获取可变借用
    let mut borrowed_mut = data.borrow_mut();
    *borrowed_mut += 1;
    drop(borrowed_mut);
    
    println!("修改后的值: {}", *data.borrow());
}
```

### 10.4.2 RefCell的运行时借用检查
```rust
use std::cell::RefCell;

fn main() {
    let data = RefCell::new(5);
    
    let _borrow1 = data.borrow();
    let _borrow2 = data.borrow();  // 多个不可变借用是允许的
    
    // let _borrow_mut = data.borrow_mut();  // 运行时panic！
    // 因为已经有不可变借用存在
    
    drop(_borrow1);
    drop(_borrow2);
    
    let _borrow_mut = data.borrow_mut();  // 现在可以了
}
```

### 10.4.3 Rc<RefCell<T>>组合
```rust
use std::cell::RefCell;
use std::rc::Rc;

#[derive(Debug)]
enum List {
    Cons(Rc<RefCell<i32>>, Rc<List>),
    Nil,
}

use crate::List::{Cons, Nil};

fn main() {
    let value = Rc::new(RefCell::new(5));

    let a = Rc::new(Cons(Rc::clone(&value), Rc::new(Nil)));
    let b = Cons(Rc::new(RefCell::new(3)), Rc::clone(&a));
    let c = Cons(Rc::new(RefCell::new(4)), Rc::clone(&a));

    *value.borrow_mut() += 10;

    println!("修改后 a = {:?}", a);
    println!("修改后 b = {:?}", b);
    println!("修改后 c = {:?}", c);
}
```

## 10.5 并发智能指针

### 10.5.1 Arc<T> - 原子引用计数
```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3, 4, 5]);
    let mut handles = vec![];

    for i in 0..3 {
        let data = Arc::clone(&data);
        let handle = thread::spawn(move || {
            println!("线程 {} 看到的数据: {:?}", i, data);
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }
}
```

### 10.5.2 Mutex<T> - 互斥锁
```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();
            *num += 1;
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("结果: {}", *counter.lock().unwrap());
}
```

## 10.6 实践练习

### 练习1：实现双向链表
```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

type NodeRef<T> = Rc<RefCell<Node<T>>>;
type NodeWeakRef<T> = Weak<RefCell<Node<T>>>;

#[derive(Debug)]
struct Node<T> {
    data: T,
    next: Option<NodeRef<T>>,
    prev: Option<NodeWeakRef<T>>,
}

#[derive(Debug)]
struct DoublyLinkedList<T> {
    head: Option<NodeRef<T>>,
    tail: Option<NodeWeakRef<T>>,
    size: usize,
}

impl<T> Node<T> {
    fn new(data: T) -> NodeRef<T> {
        Rc::new(RefCell::new(Node {
            data,
            next: None,
            prev: None,
        }))
    }
}

impl<T> DoublyLinkedList<T> {
    fn new() -> Self {
        DoublyLinkedList {
            head: None,
            tail: None,
            size: 0,
        }
    }

    fn push_front(&mut self, data: T) {
        let new_node = Node::new(data);
        
        match self.head.take() {
            Some(old_head) => {
                old_head.borrow_mut().prev = Some(Rc::downgrade(&new_node));
                new_node.borrow_mut().next = Some(old_head);
            }
            None => {
                self.tail = Some(Rc::downgrade(&new_node));
            }
        }
        
        self.head = Some(new_node);
        self.size += 1;
    }

    fn len(&self) -> usize {
        self.size
    }
}

fn main() {
    let mut list = DoublyLinkedList::new();
    list.push_front(1);
    list.push_front(2);
    list.push_front(3);
    
    println!("链表长度: {}", list.len());
    println!("链表结构: {:?}", list);
}
```

### 练习2：共享计数器
```rust
use std::sync::{Arc, Mutex};
use std::thread;
use std::time::Duration;

struct SharedCounter {
    value: Arc<Mutex<i32>>,
}

impl SharedCounter {
    fn new() -> Self {
        SharedCounter {
            value: Arc::new(Mutex::new(0)),
        }
    }
    
    fn increment(&self) {
        let mut val = self.value.lock().unwrap();
        *val += 1;
        println!("计数器增加，当前值: {}", *val);
    }
    
    fn get_value(&self) -> i32 {
        *self.value.lock().unwrap()
    }
    
    fn clone_handle(&self) -> SharedCounter {
        SharedCounter {
            value: Arc::clone(&self.value),
        }
    }
}

fn main() {
    let counter = SharedCounter::new();
    let mut handles = vec![];

    for i in 0..5 {
        let counter_clone = counter.clone_handle();
        let handle = thread::spawn(move || {
            for _ in 0..3 {
                counter_clone.increment();
                thread::sleep(Duration::from_millis(100));
            }
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("最终计数值: {}", counter.get_value());
}
```

## 10.7 性能考虑和最佳实践

### 10.7.1 智能指针的性能开销
```rust
use std::time::Instant;

fn benchmark_box_vs_stack() {
    let iterations = 1_000_000;
    
    // 栈分配
    let start = Instant::now();
    for _ in 0..iterations {
        let _x = 42i32;
    }
    let stack_duration = start.elapsed();
    
    // 堆分配
    let start = Instant::now();
    for _ in 0..iterations {
        let _x = Box::new(42i32);
    }
    let heap_duration = start.elapsed();
    
    println!("栈分配时间: {:?}", stack_duration);
    println!("堆分配时间: {:?}", heap_duration);
    println!("堆分配慢了: {:.2}倍", 
             heap_duration.as_nanos() as f64 / stack_duration.as_nanos() as f64);
}

fn main() {
    benchmark_box_vs_stack();
}
```

### 10.7.2 选择正确的智能指针
```rust
// 选择指南：
// 1. 单一所有者，堆分配：Box<T>
// 2. 多个所有者，单线程：Rc<T>
// 3. 多个所有者，多线程：Arc<T>
// 4. 内部可变性，单线程：RefCell<T>
// 5. 内部可变性，多线程：Mutex<T>

use std::cell::RefCell;
use std::rc::Rc;
use std::sync::{Arc, Mutex};

fn examples() {
    // 单一所有者
    let _single_owner: Box<i32> = Box::new(42);
    
    // 多个所有者，单线程
    let _multi_owner_st: Rc<RefCell<i32>> = Rc::new(RefCell::new(42));
    
    // 多个所有者，多线程
    let _multi_owner_mt: Arc<Mutex<i32>> = Arc::new(Mutex::new(42));
}
```

---

**下一章预告**：第11章将学习并发编程，包括线程、消息传递和共享状态并发。
        println!("count after creating c = {}", Rc::strong_count(&a));
    }
    
    println!("count after c goes out of scope = {}", Rc::strong_count(&a));
}
```

## 10.3 RefCell<T> - 内部可变性

### 10.3.1 运行时借用检查
```rust
use std::cell::RefCell;

fn main() {
    let value = RefCell::new(5);
    
    *value.borrow_mut() += 10;
    println!("value: {:?}", value);
}
```

### 10.3.2 与Rc结合使用
```rust
use std::rc::Rc;
use std::cell::RefCell;

#[derive(Debug)]
enum List {
    Cons(Rc<RefCell<i32>>, Rc<List>),
    Nil,
}

use crate::List::{Cons, Nil};

fn main() {
    let value = Rc::new(RefCell::new(5));
    
    let a = Rc::new(Cons(Rc::clone(&value), Rc::new(Nil)));
    let b = Cons(Rc::new(RefCell::new(3)), Rc::clone(&a));
    let c = Cons(Rc::new(RefCell::new(4)), Rc::clone(&a));
    
    *value.borrow_mut() += 10;
    
    println!("a after = {:?}", a);
    println!("b after = {:?}", b);
    println!("c after = {:?}", c);
}
```

## 10.4 循环引用和内存泄漏

### 10.4.1 Weak<T>
```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

#[derive(Debug)]
struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,
    children: RefCell<Vec<Rc<Node>>>,
}

fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });
    
    println!("leaf parent = {:?}", leaf.parent.borrow().upgrade());
    
    let branch = Rc::new(Node {
        value: 5,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![Rc::clone(&leaf)]),
    });
    
    *leaf.parent.borrow_mut() = Rc::downgrade(&branch);
    
    println!("leaf parent = {:?}", leaf.parent.borrow().upgrade());
}
```

---

**下一章预告**：第11章将学习并发编程，掌握线程、消息传递和共享状态。
