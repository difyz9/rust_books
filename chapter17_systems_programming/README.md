# 第17章 系统编程

## 17.1 操作系统接口

### 17.1.1 文件系统操作
```rust
use std::fs::{self, File, OpenOptions};
use std::io::{self, Read, Write};
use std::os::unix::fs::PermissionsExt;
use std::path::Path;

fn file_operations() -> io::Result<()> {
    // 创建文件
    let mut file = File::create("test.txt")?;
    file.write_all(b"Hello, World!")?;
    
    // 获取文件元数据
    let metadata = fs::metadata("test.txt")?;
    println!("File size: {} bytes", metadata.len());
    println!("Is file: {}", metadata.is_file());
    println!("Is dir: {}", metadata.is_dir());
    
    // Unix特定：文件权限
    #[cfg(unix)]
    {
        let permissions = metadata.permissions();
        println!("File mode: {:o}", permissions.mode());
    }
    
    // 目录操作
    fs::create_dir_all("test_dir/sub_dir")?;
    
    // 遍历目录
    for entry in fs::read_dir(".")? {
        let entry = entry?;
        let path = entry.path();
        if path.is_file() {
            println!("File: {:?}", path);
        } else if path.is_dir() {
            println!("Directory: {:?}", path);
        }
    }
    
    // 符号链接
    #[cfg(unix)]
    {
        std::os::unix::fs::symlink("test.txt", "test_link")?;
        let link_metadata = fs::symlink_metadata("test_link")?;
        println!("Is symlink: {}", link_metadata.file_type().is_symlink());
    }
    
    Ok(())
}

fn main() -> io::Result<()> {
    file_operations()
}
```

### 17.1.2 进程管理
```rust
use std::process::{Command, Stdio};
use std::io::{BufRead, BufReader};

fn execute_commands() -> Result<(), Box<dyn std::error::Error>> {
    // 简单命令执行
    let output = Command::new("echo")
        .arg("Hello from child process")
        .output()?;
    
    println!("Status: {}", output.status);
    println!("Stdout: {}", String::from_utf8_lossy(&output.stdout));
    println!("Stderr: {}", String::from_utf8_lossy(&output.stderr));
    
    // 管道通信
    let mut child = Command::new("ls")
        .arg("-la")
        .stdout(Stdio::piped())
        .spawn()?;
    
    if let Some(stdout) = child.stdout.take() {
        let reader = BufReader::new(stdout);
        for line in reader.lines() {
            println!("ls output: {}", line?);
        }
    }
    
    let status = child.wait()?;
    println!("Command finished with status: {}", status);
    
    // 链式命令
    let output = Command::new("sh")
        .arg("-c")
        .arg("echo 'line1\nline2\nline3' | grep line2")
        .output()?;
    
    println!("Grep result: {}", String::from_utf8_lossy(&output.stdout));
    
    Ok(())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    execute_commands()
}
```

## 17.2 进程间通信

### 17.2.1 管道通信
```rust
use std::process::{Command, Stdio};
use std::io::{Write, BufRead, BufReader};

fn pipe_communication() -> Result<(), Box<dyn std::error::Error>> {
    // 创建子进程
    let mut child = Command::new("grep")
        .arg("rust")
        .stdin(Stdio::piped())
        .stdout(Stdio::piped())
        .spawn()?;
    
    // 向子进程写入数据
    if let Some(stdin) = child.stdin.take() {
        let mut stdin = stdin;
        std::thread::spawn(move || {
            writeln!(stdin, "This is a rust program").unwrap();
            writeln!(stdin, "This is a python program").unwrap();
            writeln!(stdin, "Another rust line").unwrap();
        });
    }
    
    // 读取子进程输出
    if let Some(stdout) = child.stdout.take() {
        let reader = BufReader::new(stdout);
        for line in reader.lines() {
            println!("Filtered: {}", line?);
        }
    }
    
    child.wait()?;
    Ok(())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    pipe_communication()
}
```

### 17.2.2 信号处理
```rust
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::Arc;
use std::time::Duration;

static RUNNING: AtomicBool = AtomicBool::new(true);

#[cfg(unix)]
fn setup_signal_handler() {
    use std::os::unix::process;
    
    extern "C" fn signal_handler(_: i32) {
        println!("Received interrupt signal");
        RUNNING.store(false, Ordering::SeqCst);
    }
    
    unsafe {
        libc::signal(libc::SIGINT, signal_handler as usize);
    }
}

fn main() {
    #[cfg(unix)]
    setup_signal_handler();
    
    println!("Running... Press Ctrl+C to stop");
    let mut counter = 0;
    
    while RUNNING.load(Ordering::SeqCst) {
        println!("Working... {}", counter);
        counter += 1;
        std::thread::sleep(Duration::from_secs(1));
    }
    
    println!("Shutting down gracefully");
}
```

## 17.3 内存管理

### 17.3.1 内存映射文件
```rust
use std::fs::File;
use std::io::{self, Write};

#[cfg(unix)]
use std::os::unix::io::AsRawFd;

#[cfg(unix)]
fn memory_mapped_file() -> io::Result<()> {
    use libc::{mmap, munmap, PROT_READ, PROT_WRITE, MAP_SHARED};
    
    // 创建文件
    let mut file = File::create("mmap_test.txt")?;
    let data = b"Hello, memory mapped world!";
    file.write_all(data)?;
    
    // 内存映射
    let fd = file.as_raw_fd();
    let file_size = data.len();
    
    unsafe {
        let ptr = mmap(
            std::ptr::null_mut(),
            file_size,
            PROT_READ | PROT_WRITE,
            MAP_SHARED,
            fd,
            0,
        );
        
        if ptr == libc::MAP_FAILED {
            return Err(io::Error::last_os_error());
        }
        
        // 读取映射的内存
        let slice = std::slice::from_raw_parts(ptr as *const u8, file_size);
        println!("Memory mapped content: {}", String::from_utf8_lossy(slice));
        
        // 修改映射的内存
        let slice_mut = std::slice::from_raw_parts_mut(ptr as *mut u8, file_size);
        slice_mut[0] = b'h'; // 将'H'改为'h'
        
        // 解除映射
        munmap(ptr, file_size);
    }
    
    // 验证文件内容已更改
    let modified_content = std::fs::read_to_string("mmap_test.txt")?;
    println!("Modified file content: {}", modified_content);
    
    Ok(())
}

#[cfg(not(unix))]
fn memory_mapped_file() -> io::Result<()> {
    println!("Memory mapping example is Unix-specific");
    Ok(())
}

fn main() -> io::Result<()> {
    memory_mapped_file()
}
```

## 17.4 系统调用包装

### 17.4.1 系统信息获取
```rust
use std::io;

#[cfg(unix)]
fn get_system_info() -> Result<(), Box<dyn std::error::Error>> {
    use libc::{uname, utsname};
    
    let mut info: utsname = unsafe { std::mem::zeroed() };
    
    unsafe {
        if uname(&mut info) == 0 {
            let sysname = std::ffi::CStr::from_ptr(info.sysname.as_ptr())
                .to_string_lossy();
            let nodename = std::ffi::CStr::from_ptr(info.nodename.as_ptr())
                .to_string_lossy();
            let release = std::ffi::CStr::from_ptr(info.release.as_ptr())
                .to_string_lossy();
            let version = std::ffi::CStr::from_ptr(info.version.as_ptr())
                .to_string_lossy();
            let machine = std::ffi::CStr::from_ptr(info.machine.as_ptr())
                .to_string_lossy();
            
            println!("System: {}", sysname);
            println!("Node: {}", nodename);
            println!("Release: {}", release);
            println!("Version: {}", version);
            println!("Machine: {}", machine);
        } else {
            return Err("uname failed".into());
        }
    }
    
    Ok(())
}

#[cfg(not(unix))]
fn get_system_info() -> Result<(), Box<dyn std::error::Error>> {
    println!("System info example is Unix-specific");
    Ok(())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    get_system_info()
}
```

## 17.5 线程和同步原语

### 17.5.1 低级线程操作
```rust
use std::sync::{Arc, Mutex, Condvar};
use std::thread;
use std::time::Duration;

struct ThreadPool {
    workers: Vec<Worker>,
    sender: std::sync::mpsc::Sender<Job>,
}

type Job = Box<dyn FnOnce() + Send + 'static>;

impl ThreadPool {
    fn new(size: usize) -> ThreadPool {
        assert!(size > 0);
        
        let (sender, receiver) = std::sync::mpsc::channel();
        let receiver = Arc::new(Mutex::new(receiver));
        let mut workers = Vec::with_capacity(size);
        
        for id in 0..size {
            workers.push(Worker::new(id, Arc::clone(&receiver)));
        }
        
        ThreadPool { workers, sender }
    }
    
    fn execute<F>(&self, f: F)
    where
        F: FnOnce() + Send + 'static,
    {
        let job = Box::new(f);
        self.sender.send(job).unwrap();
    }
}

struct Worker {
    id: usize,
    thread: Option<thread::JoinHandle<()>>,
}

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<std::sync::mpsc::Receiver<Job>>>) -> Worker {
        let thread = thread::spawn(move || {
            loop {
                let job = receiver.lock().unwrap().recv().unwrap();
                println!("Worker {} got a job; executing.", id);
                job();
            }
        });
        
        Worker {
            id,
            thread: Some(thread),
        }
    }
}

// 条件变量示例
fn condition_variable_example() {
    let pair = Arc::new((Mutex::new(false), Condvar::new()));
    let pair2 = Arc::clone(&pair);
    
    // 工作线程
    thread::spawn(move || {
        let (lock, cvar) = &*pair2;
        let mut started = lock.lock().unwrap();
        
        // 模拟工作
        thread::sleep(Duration::from_secs(2));
        
        *started = true;
        println!("Work completed, notifying main thread");
        cvar.notify_one();
    });
    
    // 主线程等待
    let (lock, cvar) = &*pair;
    let mut started = lock.lock().unwrap();
    while !*started {
        println!("Waiting for work to complete...");
        started = cvar.wait(started).unwrap();
    }
    
    println!("Work is done!");
}

fn main() {
    let pool = ThreadPool::new(4);
    
    for i in 0..8 {
        pool.execute(move || {
            println!("Task {} is running", i);
            thread::sleep(Duration::from_secs(1));
            println!("Task {} completed", i);
        });
    }
    
    thread::sleep(Duration::from_secs(3));
    
    condition_variable_example();
}
```

## 17.6 性能分析和调试

### 17.6.1 性能监控
```rust
use std::time::{Duration, Instant};
use std::collections::HashMap;

struct PerformanceMonitor {
    timers: HashMap<String, Instant>,
    durations: HashMap<String, Vec<Duration>>,
}

impl PerformanceMonitor {
    fn new() -> Self {
        PerformanceMonitor {
            timers: HashMap::new(),
            durations: HashMap::new(),
        }
    }
    
    fn start_timer(&mut self, name: &str) {
        self.timers.insert(name.to_string(), Instant::now());
    }
    
    fn stop_timer(&mut self, name: &str) {
        if let Some(start_time) = self.timers.remove(name) {
            let duration = start_time.elapsed();
            self.durations
                .entry(name.to_string())
                .or_insert_with(Vec::new)
                .push(duration);
        }
    }
    
    fn report(&self) {
        for (name, durations) in &self.durations {
            let total: Duration = durations.iter().sum();
            let avg = total / durations.len() as u32;
            let min = durations.iter().min().unwrap();
            let max = durations.iter().max().unwrap();
            
            println!("Timer '{}': {} calls", name, durations.len());
            println!("  Total: {:?}", total);
            println!("  Average: {:?}", avg);
            println!("  Min: {:?}", min);
            println!("  Max: {:?}", max);
        }
    }
}

// CPU使用率监控（简化版）
fn get_cpu_usage() -> Result<f64, Box<dyn std::error::Error>> {
    let contents = std::fs::read_to_string("/proc/stat")?;
    let first_line = contents.lines().next().unwrap();
    let values: Vec<u64> = first_line
        .split_whitespace()
        .skip(1)
        .map(|s| s.parse().unwrap())
        .collect();
    
    let idle = values[3];
    let total: u64 = values.iter().sum();
    let usage = 100.0 * (total - idle) as f64 / total as f64;
    
    Ok(usage)
}

fn memory_usage() -> Result<(u64, u64), Box<dyn std::error::Error>> {
    let contents = std::fs::read_to_string("/proc/meminfo")?;
    let mut total = 0;
    let mut available = 0;
    
    for line in contents.lines() {
        if line.starts_with("MemTotal:") {
            total = line
                .split_whitespace()
                .nth(1)
                .unwrap()
                .parse::<u64>()?;
        } else if line.starts_with("MemAvailable:") {
            available = line
                .split_whitespace()
                .nth(1)
                .unwrap()
                .parse::<u64>()?;
        }
    }
    
    Ok((total, available))
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut monitor = PerformanceMonitor::new();
    
    // 测试不同操作的性能
    for i in 0..5 {
        monitor.start_timer("vector_creation");
        let _vec: Vec<i32> = (0..1000000).collect();
        monitor.stop_timer("vector_creation");
        
        monitor.start_timer("computation");
        let _result: i32 = (0..100000).map(|x| x * x).sum();
        monitor.stop_timer("computation");
    }
    
    monitor.report();
    
    // 系统资源监控
    #[cfg(target_os = "linux")]
    {
        match get_cpu_usage() {
            Ok(usage) => println!("CPU Usage: {:.2}%", usage),
            Err(e) => eprintln!("Error getting CPU usage: {}", e),
        }
        
        match memory_usage() {
            Ok((total, available)) => {
                let used = total - available;
                let usage_percent = 100.0 * used as f64 / total as f64;
                println!("Memory Usage: {:.2}% ({} KB used, {} KB total)", 
                         usage_percent, used, total);
            }
            Err(e) => eprintln!("Error getting memory usage: {}", e),
        }
    }
    
    Ok(())
}
```

## 17.7 实践练习

### 练习1：系统监控工具
```rust
use std::fs;
use std::thread;
use std::time::{Duration, Instant};
use std::collections::VecDeque;

#[derive(Debug, Clone)]
struct SystemStats {
    timestamp: Instant,
    cpu_usage: f64,
    memory_used: u64,
    memory_total: u64,
    processes: usize,
}

struct SystemMonitor {
    history: VecDeque<SystemStats>,
    max_history: usize,
}

impl SystemMonitor {
    fn new(max_history: usize) -> Self {
        SystemMonitor {
            history: VecDeque::new(),
            max_history,
        }
    }
    
    fn collect_stats(&mut self) -> Result<(), Box<dyn std::error::Error>> {
        let stats = SystemStats {
            timestamp: Instant::now(),
            cpu_usage: self.get_cpu_usage()?,
            memory_used: self.get_memory_usage()?.0,
            memory_total: self.get_memory_usage()?.1,
            processes: self.count_processes()?,
        };
        
        self.history.push_back(stats);
        if self.history.len() > self.max_history {
            self.history.pop_front();
        }
        
        Ok(())
    }
    
    fn get_cpu_usage(&self) -> Result<f64, Box<dyn std::error::Error>> {
        // 简化的CPU使用率计算
        #[cfg(target_os = "linux")]
        {
            let contents = fs::read_to_string("/proc/loadavg")?;
            let load = contents
                .split_whitespace()
                .next()
                .unwrap()
                .parse::<f64>()?;
            Ok(load * 100.0 / num_cpus::get() as f64)
        }
        
        #[cfg(not(target_os = "linux"))]
        Ok(0.0)
    }
    
    fn get_memory_usage(&self) -> Result<(u64, u64), Box<dyn std::error::Error>> {
        #[cfg(target_os = "linux")]
        {
            let contents = fs::read_to_string("/proc/meminfo")?;
            let mut total = 0;
            let mut available = 0;
            
            for line in contents.lines() {
                if line.starts_with("MemTotal:") {
                    total = line
                        .split_whitespace()
                        .nth(1)
                        .unwrap()
                        .parse::<u64>()?;
                } else if line.starts_with("MemAvailable:") {
                    available = line
                        .split_whitespace()
                        .nth(1)
                        .unwrap()
                        .parse::<u64>()?;
                }
            }
            
            Ok((total - available, total))
        }
        
        #[cfg(not(target_os = "linux"))]
        Ok((0, 0))
    }
    
    fn count_processes(&self) -> Result<usize, Box<dyn std::error::Error>> {
        #[cfg(target_os = "linux")]
        {
            let entries = fs::read_dir("/proc")?;
            let count = entries
                .filter_map(|entry| entry.ok())
                .filter(|entry| {
                    entry.file_name()
                        .to_string_lossy()
                        .chars()
                        .all(|c| c.is_ascii_digit())
                })
                .count();
            Ok(count)
        }
        
        #[cfg(not(target_os = "linux"))]
        Ok(0)
    }
    
    fn print_current_stats(&self) {
        if let Some(stats) = self.history.back() {
            println!("=== System Monitor ===");
            println!("CPU Usage: {:.1}%", stats.cpu_usage);
            println!("Memory: {:.1}% ({} KB / {} KB)", 
                     100.0 * stats.memory_used as f64 / stats.memory_total as f64,
                     stats.memory_used,
                     stats.memory_total);
            println!("Processes: {}", stats.processes);
            println!("Timestamp: {:?}", stats.timestamp);
            println!();
        }
    }
    
    fn print_summary(&self) {
        if self.history.is_empty() {
            return;
        }
        
        let cpu_avg = self.history.iter()
            .map(|s| s.cpu_usage)
            .sum::<f64>() / self.history.len() as f64;
        
        let memory_avg = self.history.iter()
            .map(|s| 100.0 * s.memory_used as f64 / s.memory_total as f64)
            .sum::<f64>() / self.history.len() as f64;
        
        println!("=== Summary (last {} samples) ===", self.history.len());
        println!("Average CPU Usage: {:.1}%", cpu_avg);
        println!("Average Memory Usage: {:.1}%", memory_avg);
    }
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut monitor = SystemMonitor::new(10);
    
    println!("Starting system monitor... Press Ctrl+C to stop");
    
    for i in 0..20 {
        monitor.collect_stats()?;
        monitor.print_current_stats();
        
        if i % 5 == 4 {
            monitor.print_summary();
        }
        
        thread::sleep(Duration::from_secs(2));
    }
    
    Ok(())
}
```

---

**下一章预告**：第18章将进行项目实战，综合运用前面学到的所有知识构建完整的应用程序。
