# 第11章 并发编程

## 11.1 线程

### 11.1.1 创建线程
```rust
use std::thread;
use std::time::Duration;

fn main() {
    thread::spawn(|| {
        for i in 1..10 {
            println!("hi number {} from the spawned thread!", i);
            thread::sleep(Duration::from_millis(1));
        }
    });

    for i in 1..5 {
        println!("hi number {} from the main thread!", i);
        thread::sleep(Duration::from_millis(1));
    }
}
```

### 11.1.2 等待线程结束
```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..10 {
            println!("hi number {} from the spawned thread!", i);
            thread::sleep(Duration::from_millis(1));
        }
    });

    for i in 1..5 {
        println!("hi number {} from the main thread!", i);
        thread::sleep(Duration::from_millis(1));
    }

    handle.join().unwrap();
}
```

### 11.1.3 move 闭包
```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(move || {
        println!("Here's a vector: {:?}", v);
    });

    handle.join().unwrap();
}
```

## 11.2 消息传递

### 11.2.1 通道
```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let val = String::from("hi");
        tx.send(val).unwrap();
    });

    let received = rx.recv().unwrap();
    println!("Got: {}", received);
}
```

### 11.2.2 多个生产者
```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    let tx1 = tx.clone();
    thread::spawn(move || {
        let vals = vec![
            String::from("hi"),
            String::from("from"),
            String::from("the"),
            String::from("thread"),
        ];

        for val in vals {
            tx1.send(val).unwrap();
            thread::sleep(Duration::from_secs(1));
        }
    });

    thread::spawn(move || {
        let vals = vec![
            String::from("more"),
            String::from("messages"),
            String::from("for"),
            String::from("you"),
        ];

        for val in vals {
            tx.send(val).unwrap();
            thread::sleep(Duration::from_secs(1));
        }
    });

    for received in rx {
        println!("Got: {}", received);
    }
}
```

## 11.3 共享状态

### 11.3.1 Mutex
```rust
use std::sync::Mutex;

fn main() {
    let m = Mutex::new(5);

    {
        let mut num = m.lock().unwrap();
        *num = 6;
    }

    println!("m = {:?}", m);
}
```

### 11.3.2 多线程共享Mutex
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

    println!("Result: {}", *counter.lock().unwrap());
}
```

## 11.4 实践练习

### 练习1：生产者-消费者模型
```rust
use std::sync::{Arc, Mutex, mpsc};
use std::thread;
use std::time::Duration;
use std::collections::VecDeque;

struct Buffer<T> {
    queue: VecDeque<T>,
    capacity: usize,
}

impl<T> Buffer<T> {
    fn new(capacity: usize) -> Self {
        Buffer {
            queue: VecDeque::new(),
            capacity,
        }
    }
    
    fn is_full(&self) -> bool {
        self.queue.len() >= self.capacity
    }
    
    fn is_empty(&self) -> bool {
        self.queue.is_empty()
    }
    
    fn push(&mut self, item: T) -> Result<(), T> {
        if self.is_full() {
            Err(item)
        } else {
            self.queue.push_back(item);
            Ok(())
        }
    }
    
    fn pop(&mut self) -> Option<T> {
        self.queue.pop_front()
    }
}

fn main() {
    let buffer = Arc::new(Mutex::new(Buffer::<i32>::new(5)));
    let (tx, rx) = mpsc::channel();
    
    // 生产者线程
    let producer_buffer = Arc::clone(&buffer);
    let producer_tx = tx.clone();
    
    let producer = thread::spawn(move || {
        for i in 1..=20 {
            loop {
                let mut buf = producer_buffer.lock().unwrap();
                match buf.push(i) {
                    Ok(()) => {
                        println!("生产者生产了: {}", i);
                        producer_tx.send(()).unwrap();
                        break;
                    }
                    Err(_) => {
                        drop(buf);
                        thread::sleep(Duration::from_millis(10));
                    }
                }
            }
            thread::sleep(Duration::from_millis(50));
        }
    });
    
    // 消费者线程
    let consumer_buffer = Arc::clone(&buffer);
    
    let consumer = thread::spawn(move || {
        while rx.recv().is_ok() {
            thread::sleep(Duration::from_millis(100));
            
            let mut buf = consumer_buffer.lock().unwrap();
            if let Some(item) = buf.pop() {
                println!("消费者消费了: {}", item);
            }
        }
    });
    
    producer.join().unwrap();
    drop(tx);
    consumer.join().unwrap();
}
```

---

**下一章预告**：第12章将学习宏编程，了解如何使用和编写Rust宏。
