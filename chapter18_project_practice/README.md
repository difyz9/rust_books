# 第18章 项目实战

## 18.1 项目1：命令行文件搜索工具

### 18.1.1 项目规划
```toml
[package]
name = "file_search"
version = "0.1.0"
edition = "2021"

[dependencies]
clap = { version = "4.0", features = ["derive"] }
regex = "1.7"
walkdir = "2"
colored = "2"
anyhow = "1.0"
```

### 18.1.2 核心实现
```rust
// src/main.rs
use clap::{Parser, Subcommand};
use std::path::PathBuf;
use anyhow::Result;

mod search;
mod config;
mod output;

use search::SearchEngine;
use config::Config;

#[derive(Parser)]
#[command(name = "file_search")]
#[command(about = "A powerful file search tool")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// Search for files by name pattern
    Find {
        /// Pattern to search for
        pattern: String,
        /// Directory to search in
        #[arg(short, long, default_value = ".")]
        dir: PathBuf,
        /// Case insensitive search
        #[arg(short, long)]
        ignore_case: bool,
        /// Use regex pattern
        #[arg(short, long)]
        regex: bool,
        /// Maximum depth to search
        #[arg(short, long)]
        max_depth: Option<usize>,
    },
    /// Search for content within files
    Grep {
        /// Text pattern to search for
        pattern: String,
        /// Directory to search in
        #[arg(short, long, default_value = ".")]
        dir: PathBuf,
        /// File pattern to include
        #[arg(short, long)]
        include: Option<String>,
        /// Case insensitive search
        #[arg(short, long)]
        ignore_case: bool,
        /// Use regex pattern
        #[arg(short, long)]
        regex: bool,
    },
}

#[tokio::main]
async fn main() -> Result<()> {
    let cli = Cli::parse();
    let config = Config::from_cli(&cli);
    let mut search_engine = SearchEngine::new(config);

    match cli.command {
        Commands::Find { pattern, dir, ignore_case, regex, max_depth } => {
            search_engine.find_files(&pattern, &dir, ignore_case, regex, max_depth).await?;
        }
        Commands::Grep { pattern, dir, include, ignore_case, regex } => {
            search_engine.grep_content(&pattern, &dir, include.as_deref(), ignore_case, regex).await?;
        }
    }

    Ok(())
}
```

```rust
// src/search.rs
use walkdir::WalkDir;
use regex::Regex;
use std::path::{Path, PathBuf};
use std::fs;
use anyhow::{Result, Context};
use crate::config::Config;
use crate::output::OutputFormatter;

pub struct SearchEngine {
    config: Config,
    formatter: OutputFormatter,
}

impl SearchEngine {
    pub fn new(config: Config) -> Self {
        SearchEngine {
            config,
            formatter: OutputFormatter::new(),
        }
    }

    pub async fn find_files(
        &mut self,
        pattern: &str,
        dir: &Path,
        ignore_case: bool,
        use_regex: bool,
        max_depth: Option<usize>,
    ) -> Result<()> {
        let regex = if use_regex {
            if ignore_case {
                Regex::new(&format!("(?i){}", pattern))?
            } else {
                Regex::new(pattern)?
            }
        } else {
            let escaped_pattern = regex::escape(pattern);
            if ignore_case {
                Regex::new(&format!("(?i){}", escaped_pattern))?
            } else {
                Regex::new(&escaped_pattern)?
            }
        };

        let mut walker = WalkDir::new(dir);
        if let Some(depth) = max_depth {
            walker = walker.max_depth(depth);
        }

        let mut found_count = 0;
        for entry in walker {
            let entry = entry.context("Failed to read directory entry")?;
            
            if entry.file_type().is_file() {
                if let Some(filename) = entry.file_name().to_str() {
                    if regex.is_match(filename) {
                        self.formatter.print_file_match(entry.path());
                        found_count += 1;
                    }
                }
            }
        }

        self.formatter.print_summary(found_count, "files");
        Ok(())
    }

    pub async fn grep_content(
        &mut self,
        pattern: &str,
        dir: &Path,
        include_pattern: Option<&str>,
        ignore_case: bool,
        use_regex: bool,
    ) -> Result<()> {
        let content_regex = if use_regex {
            if ignore_case {
                Regex::new(&format!("(?i){}", pattern))?
            } else {
                Regex::new(pattern)?
            }
        } else {
            let escaped_pattern = regex::escape(pattern);
            if ignore_case {
                Regex::new(&format!("(?i){}", escaped_pattern))?
            } else {
                Regex::new(&escaped_pattern)?
            }
        };

        let file_filter = if let Some(include) = include_pattern {
            Some(Regex::new(include)?)
        } else {
            None
        };

        let mut found_count = 0;
        for entry in WalkDir::new(dir) {
            let entry = entry.context("Failed to read directory entry")?;
            
            if entry.file_type().is_file() {
                let path = entry.path();
                
                // 检查文件名是否匹配过滤器
                if let Some(ref filter) = file_filter {
                    if let Some(filename) = path.file_name().and_then(|n| n.to_str()) {
                        if !filter.is_match(filename) {
                            continue;
                        }
                    }
                }

                // 搜索文件内容
                if let Ok(content) = fs::read_to_string(path) {
                    let mut line_matches = Vec::new();
                    for (line_num, line) in content.lines().enumerate() {
                        if content_regex.is_match(line) {
                            line_matches.push((line_num + 1, line.to_string()));
                        }
                    }

                    if !line_matches.is_empty() {
                        self.formatter.print_content_matches(path, &line_matches, &content_regex);
                        found_count += line_matches.len();
                    }
                }
            }
        }

        self.formatter.print_summary(found_count, "matches");
        Ok(())
    }
}
```

```rust
// src/output.rs
use colored::*;
use regex::Regex;
use std::path::Path;

pub struct OutputFormatter;

impl OutputFormatter {
    pub fn new() -> Self {
        OutputFormatter
    }

    pub fn print_file_match(&self, path: &Path) {
        println!("{}", path.display().to_string().green());
    }

    pub fn print_content_matches(&self, path: &Path, matches: &[(usize, String)], regex: &Regex) {
        println!("{}", path.display().to_string().blue().bold());
        
        for (line_num, line) in matches {
            let highlighted = self.highlight_matches(line, regex);
            println!("  {}:{} {}", line_num.to_string().yellow(), " ".repeat(4 - line_num.to_string().len()), highlighted);
        }
        println!();
    }

    pub fn print_summary(&self, count: usize, item_type: &str) {
        if count == 0 {
            println!("{}", format!("No {} found", item_type).red());
        } else {
            println!("{}", format!("Found {} {}", count, item_type).green().bold());
        }
    }

    fn highlight_matches(&self, text: &str, regex: &Regex) -> String {
        let mut result = String::new();
        let mut last_match_end = 0;

        for mat in regex.find_iter(text) {
            result.push_str(&text[last_match_end..mat.start()]);
            result.push_str(&text[mat.start()..mat.end()].red().bold().to_string());
            last_match_end = mat.end();
        }
        result.push_str(&text[last_match_end..]);
        result
    }
}
```

## 18.2 项目2：实时日志分析器

### 18.2.1 项目架构
```toml
[package]
name = "log_analyzer"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio = { version = "1.0", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
chrono = { version = "0.4", features = ["serde"] }
regex = "1.7"
clap = { version = "4.0", features = ["derive"] }
tokio-stream = "0.1"
futures = "0.3"
dashmap = "5.4"
```

### 18.2.2 核心实现
```rust
// src/main.rs
use clap::{Parser, Subcommand};
use std::path::PathBuf;
use anyhow::Result;

mod analyzer;
mod parser;
mod monitor;
mod stats;
mod config;

use analyzer::LogAnalyzer;
use config::Config;

#[derive(Parser)]
#[command(name = "log_analyzer")]
#[command(about = "Real-time log analysis tool")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// Analyze log file
    Analyze {
        /// Log file path
        file: PathBuf,
        /// Output format (json, text, csv)
        #[arg(short, long, default_value = "text")]
        format: String,
        /// Filter pattern
        #[arg(short, long)]
        pattern: Option<String>,
    },
    /// Monitor log file in real-time
    Monitor {
        /// Log file path
        file: PathBuf,
        /// Update interval in seconds
        #[arg(short, long, default_value = "5")]
        interval: u64,
    },
    /// Generate report
    Report {
        /// Log file path
        file: PathBuf,
        /// Report type (errors, performance, summary)
        #[arg(short, long, default_value = "summary")]
        report_type: String,
        /// Time range in hours
        #[arg(short, long)]
        hours: Option<u64>,
    },
}

#[tokio::main]
async fn main() -> Result<()> {
    let cli = Cli::parse();
    let config = Config::default();
    let mut analyzer = LogAnalyzer::new(config);

    match cli.command {
        Commands::Analyze { file, format, pattern } => {
            analyzer.analyze_file(&file, &format, pattern.as_deref()).await?;
        }
        Commands::Monitor { file, interval } => {
            analyzer.monitor_file(&file, interval).await?;
        }
        Commands::Report { file, report_type, hours } => {
            analyzer.generate_report(&file, &report_type, hours).await?;
        }
    }

    Ok(())
}
```

```rust
// src/analyzer.rs
use std::path::Path;
use std::time::Duration;
use tokio::fs::File;
use tokio::io::{AsyncBufReadExt, BufReader};
use tokio::time::interval;
use anyhow::Result;

use crate::parser::{LogParser, LogEntry};
use crate::stats::Statistics;
use crate::config::Config;

pub struct LogAnalyzer {
    config: Config,
    parser: LogParser,
    stats: Statistics,
}

impl LogAnalyzer {
    pub fn new(config: Config) -> Self {
        LogAnalyzer {
            config,
            parser: LogParser::new(),
            stats: Statistics::new(),
        }
    }

    pub async fn analyze_file(&mut self, file_path: &Path, format: &str, pattern: Option<&str>) -> Result<()> {
        let file = File::open(file_path).await?;
        let reader = BufReader::new(file);
        let mut lines = reader.lines();

        while let Some(line) = lines.next_line().await? {
            if let Some(pattern) = pattern {
                if !line.contains(pattern) {
                    continue;
                }
            }

            if let Ok(entry) = self.parser.parse_line(&line) {
                self.stats.add_entry(&entry);
            }
        }

        match format {
            "json" => self.output_json().await?,
            "csv" => self.output_csv().await?,
            _ => self.output_text().await?,
        }

        Ok(())
    }

    pub async fn monitor_file(&mut self, file_path: &Path, interval_secs: u64) -> Result<()> {
        let mut interval = interval(Duration::from_secs(interval_secs));
        let mut last_position = 0;

        loop {
            interval.tick().await;
            
            let file = File::open(file_path).await?;
            let metadata = file.metadata().await?;
            let current_size = metadata.len();

            if current_size > last_position {
                let mut reader = BufReader::new(file);
                reader.seek(std::io::SeekFrom::Start(last_position)).await?;
                
                let mut lines = reader.lines();
                let mut new_entries = 0;

                while let Some(line) = lines.next_line().await? {
                    if let Ok(entry) = self.parser.parse_line(&line) {
                        self.stats.add_entry(&entry);
                        new_entries += 1;
                    }
                }

                if new_entries > 0 {
                    println!("--- Update at {} ---", chrono::Utc::now().format("%Y-%m-%d %H:%M:%S"));
                    println!("New entries: {}", new_entries);
                    self.print_live_stats();
                }

                last_position = current_size;
            }
        }
    }

    pub async fn generate_report(&mut self, file_path: &Path, report_type: &str, hours: Option<u64>) -> Result<()> {
        self.analyze_file(file_path, "text", None).await?;

        match report_type {
            "errors" => self.generate_error_report(),
            "performance" => self.generate_performance_report(),
            _ => self.generate_summary_report(),
        }

        Ok(())
    }

    async fn output_json(&self) -> Result<()> {
        let json_output = serde_json::to_string_pretty(&self.stats)?;
        println!("{}", json_output);
        Ok(())
    }

    async fn output_csv(&self) -> Result<()> {
        // CSV输出实现
        println!("Level,Count,Percentage");
        for (level, count) in self.stats.get_level_counts() {
            let percentage = (*count as f64 / self.stats.get_total_entries() as f64) * 100.0;
            println!("{},{},{:.2}%", level, count, percentage);
        }
        Ok(())
    }

    async fn output_text(&self) -> Result<()> {
        println!("=== Log Analysis Report ===");
        println!("Total entries: {}", self.stats.get_total_entries());
        println!("\nLevel breakdown:");
        
        for (level, count) in self.stats.get_level_counts() {
            let percentage = (*count as f64 / self.stats.get_total_entries() as f64) * 100.0;
            println!("  {}: {} ({:.2}%)", level, count, percentage);
        }

        println!("\nTop error messages:");
        for (message, count) in self.stats.get_top_errors(5) {
            println!("  {} occurrences: {}", count, message);
        }

        Ok(())
    }

    fn print_live_stats(&self) {
        println!("Total entries: {}", self.stats.get_total_entries());
        for (level, count) in self.stats.get_level_counts() {
            println!("  {}: {}", level, count);
        }
        println!();
    }

    fn generate_error_report(&self) {
        println!("=== Error Report ===");
        for (message, count) in self.stats.get_top_errors(10) {
            println!("{} occurrences: {}", count, message);
        }
    }

    fn generate_performance_report(&self) {
        println!("=== Performance Report ===");
        println!("Log entries per hour: {:.2}", self.stats.get_entries_per_hour());
        println!("Error rate: {:.2}%", self.stats.get_error_rate() * 100.0);
    }

    fn generate_summary_report(&self) {
        println!("=== Summary Report ===");
        println!("Analysis period: {} to {}", 
                 self.stats.get_earliest_timestamp().unwrap_or_default(),
                 self.stats.get_latest_timestamp().unwrap_or_default());
        println!("Total entries: {}", self.stats.get_total_entries());
        println!("Error rate: {:.2}%", self.stats.get_error_rate() * 100.0);
    }
}
```

## 18.3 项目3：分布式任务队列

### 18.3.1 项目设计
```toml
[package]
name = "task_queue"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio = { version = "1.0", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
uuid = { version = "1.0", features = ["v4"] }
redis = { version = "0.23", features = ["tokio-comp"] }
async-trait = "0.1"
anyhow = "1.0"
clap = { version = "4.0", features = ["derive"] }
chrono = { version = "0.4", features = ["serde"] }
```

### 18.3.2 任务系统实现
```rust
// src/main.rs
use clap::{Parser, Subcommand};
use anyhow::Result;

mod queue;
mod worker;
mod task;
mod scheduler;

use queue::TaskQueue;
use worker::Worker;
use task::{Task, TaskType};

#[derive(Parser)]
#[command(name = "task_queue")]
#[command(about = "Distributed task queue system")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// Start a worker
    Worker {
        /// Worker name
        #[arg(short, long)]
        name: String,
        /// Number of concurrent tasks
        #[arg(short, long, default_value = "4")]
        concurrency: usize,
    },
    /// Submit a task
    Submit {
        /// Task type
        task_type: String,
        /// Task payload (JSON)
        payload: String,
        /// Priority (1-10)
        #[arg(short, long, default_value = "5")]
        priority: u8,
    },
    /// Monitor queue status
    Monitor,
    /// Start scheduler
    Scheduler,
}

#[tokio::main]
async fn main() -> Result<()> {
    let cli = Cli::parse();

    match cli.command {
        Commands::Worker { name, concurrency } => {
            let worker = Worker::new(&name, concurrency).await?;
            worker.start().await?;
        }
        Commands::Submit { task_type, payload, priority } => {
            let queue = TaskQueue::new().await?;
            let task_type = TaskType::from_string(&task_type)?;
            queue.submit_task(task_type, &payload, priority).await?;
            println!("Task submitted successfully");
        }
        Commands::Monitor => {
            let queue = TaskQueue::new().await?;
            queue.monitor().await?;
        }
        Commands::Scheduler => {
            let scheduler = scheduler::Scheduler::new().await?;
            scheduler.start().await?;
        }
    }

    Ok(())
}
```

```rust
// src/task.rs
use serde::{Deserialize, Serialize};
use uuid::Uuid;
use chrono::{DateTime, Utc};
use std::fmt;

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Task {
    pub id: Uuid,
    pub task_type: TaskType,
    pub payload: String,
    pub priority: u8,
    pub created_at: DateTime<Utc>,
    pub scheduled_at: Option<DateTime<Utc>>,
    pub attempts: u32,
    pub max_attempts: u32,
    pub status: TaskStatus,
    pub worker_id: Option<String>,
    pub error_message: Option<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum TaskType {
    EmailSend,
    ImageProcess,
    DataBackup,
    ReportGenerate,
    Custom(String),
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum TaskStatus {
    Pending,
    Processing,
    Completed,
    Failed,
    Retrying,
}

impl Task {
    pub fn new(task_type: TaskType, payload: String, priority: u8) -> Self {
        Task {
            id: Uuid::new_v4(),
            task_type,
            payload,
            priority,
            created_at: Utc::now(),
            scheduled_at: None,
            attempts: 0,
            max_attempts: 3,
            status: TaskStatus::Pending,
            worker_id: None,
            error_message: None,
        }
    }

    pub fn should_retry(&self) -> bool {
        self.attempts < self.max_attempts && matches!(self.status, TaskStatus::Failed)
    }

    pub fn mark_processing(&mut self, worker_id: String) {
        self.status = TaskStatus::Processing;
        self.worker_id = Some(worker_id);
        self.attempts += 1;
    }

    pub fn mark_completed(&mut self) {
        self.status = TaskStatus::Completed;
    }

    pub fn mark_failed(&mut self, error: String) {
        self.status = if self.should_retry() {
            TaskStatus::Retrying
        } else {
            TaskStatus::Failed
        };
        self.error_message = Some(error);
    }
}

impl TaskType {
    pub fn from_string(s: &str) -> anyhow::Result<Self> {
        match s {
            "email" => Ok(TaskType::EmailSend),
            "image" => Ok(TaskType::ImageProcess),
            "backup" => Ok(TaskType::DataBackup),
            "report" => Ok(TaskType::ReportGenerate),
            _ => Ok(TaskType::Custom(s.to_string())),
        }
    }
}

impl fmt::Display for TaskType {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            TaskType::EmailSend => write!(f, "email"),
            TaskType::ImageProcess => write!(f, "image"),
            TaskType::DataBackup => write!(f, "backup"),
            TaskType::ReportGenerate => write!(f, "report"),
            TaskType::Custom(name) => write!(f, "{}", name),
        }
    }
}
```

```rust
// src/worker.rs
use tokio::time::{sleep, Duration};
use anyhow::Result;
use async_trait::async_trait;

use crate::task::{Task, TaskType, TaskStatus};
use crate::queue::TaskQueue;

pub struct Worker {
    id: String,
    concurrency: usize,
    queue: TaskQueue,
}

impl Worker {
    pub async fn new(name: &str, concurrency: usize) -> Result<Self> {
        Ok(Worker {
            id: format!("worker-{}-{}", name, uuid::Uuid::new_v4()),
            concurrency,
            queue: TaskQueue::new().await?,
        })
    }

    pub async fn start(&self) -> Result<()> {
        println!("Starting worker {} with concurrency {}", self.id, self.concurrency);

        let mut handles = Vec::new();

        for i in 0..self.concurrency {
            let worker_id = format!("{}-{}", self.id, i);
            let queue = self.queue.clone();
            
            let handle = tokio::spawn(async move {
                let processor = TaskProcessor::new();
                loop {
                    match queue.get_next_task(&worker_id).await {
                        Ok(Some(mut task)) => {
                            println!("Worker {} processing task {}", worker_id, task.id);
                            
                            match processor.process_task(&mut task).await {
                                Ok(_) => {
                                    task.mark_completed();
                                    println!("Worker {} completed task {}", worker_id, task.id);
                                }
                                Err(e) => {
                                    task.mark_failed(e.to_string());
                                    println!("Worker {} failed task {}: {}", worker_id, task.id, e);
                                }
                            }
                            
                            if let Err(e) = queue.update_task(&task).await {
                                eprintln!("Failed to update task status: {}", e);
                            }
                        }
                        Ok(None) => {
                            // 没有任务，等待一段时间
                            sleep(Duration::from_secs(1)).await;
                        }
                        Err(e) => {
                            eprintln!("Error getting task: {}", e);
                            sleep(Duration::from_secs(5)).await;
                        }
                    }
                }
            });
            
            handles.push(handle);
        }

        // 等待所有工作线程
        for handle in handles {
            if let Err(e) = handle.await {
                eprintln!("Worker thread error: {}", e);
            }
        }

        Ok(())
    }
}

struct TaskProcessor;

impl TaskProcessor {
    fn new() -> Self {
        TaskProcessor
    }

    async fn process_task(&self, task: &mut Task) -> Result<()> {
        match &task.task_type {
            TaskType::EmailSend => self.process_email_task(task).await,
            TaskType::ImageProcess => self.process_image_task(task).await,
            TaskType::DataBackup => self.process_backup_task(task).await,
            TaskType::ReportGenerate => self.process_report_task(task).await,
            TaskType::Custom(name) => self.process_custom_task(task, name).await,
        }
    }

    async fn process_email_task(&self, task: &Task) -> Result<()> {
        // 模拟邮件发送
        let payload: serde_json::Value = serde_json::from_str(&task.payload)?;
        let email = payload["email"].as_str().unwrap_or("unknown");
        
        println!("Sending email to: {}", email);
        sleep(Duration::from_secs(2)).await; // 模拟处理时间
        println!("Email sent successfully");
        
        Ok(())
    }

    async fn process_image_task(&self, task: &Task) -> Result<()> {
        // 模拟图像处理
        let payload: serde_json::Value = serde_json::from_str(&task.payload)?;
        let image_path = payload["path"].as_str().unwrap_or("unknown");
        
        println!("Processing image: {}", image_path);
        sleep(Duration::from_secs(5)).await; // 模拟处理时间
        println!("Image processed successfully");
        
        Ok(())
    }

    async fn process_backup_task(&self, task: &Task) -> Result<()> {
        // 模拟数据备份
        println!("Starting data backup");
        sleep(Duration::from_secs(10)).await; // 模拟处理时间
        println!("Backup completed successfully");
        
        Ok(())
    }

    async fn process_report_task(&self, task: &Task) -> Result<()> {
        // 模拟报告生成
        let payload: serde_json::Value = serde_json::from_str(&task.payload)?;
        let report_type = payload["type"].as_str().unwrap_or("unknown");
        
        println!("Generating {} report", report_type);
        sleep(Duration::from_secs(3)).await; // 模拟处理时间
        println!("Report generated successfully");
        
        Ok(())
    }

    async fn process_custom_task(&self, task: &Task, task_name: &str) -> Result<()> {
        println!("Processing custom task: {}", task_name);
        sleep(Duration::from_secs(1)).await; // 模拟处理时间
        println!("Custom task completed");
        
        Ok(())
    }
}
```

## 18.4 最佳实践总结

### 18.4.1 代码组织
```rust
// 项目结构示例
/*
src/
├── main.rs          // 程序入口
├── lib.rs           // 库入口
├── config/          // 配置管理
│   ├── mod.rs
│   └── settings.rs
├── models/          // 数据模型
│   ├── mod.rs
│   ├── user.rs
│   └── task.rs
├── handlers/        // 业务逻辑
│   ├── mod.rs
│   ├── auth.rs
│   └── tasks.rs
├── services/        // 服务层
│   ├── mod.rs
│   ├── database.rs
│   └── queue.rs
├── utils/           // 工具函数
│   ├── mod.rs
│   ├── crypto.rs
│   └── validation.rs
└── tests/           // 测试
    ├── integration.rs
    └── common/
        └── mod.rs
*/
```

### 18.4.2 错误处理模式
```rust
use anyhow::{Result, Context};
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("Database connection failed")]
    DatabaseConnection,
    
    #[error("Invalid configuration: {message}")]
    InvalidConfig { message: String },
    
    #[error("Task execution failed: {task_id}")]
    TaskExecution { task_id: String },
    
    #[error(transparent)]
    Other(#[from] anyhow::Error),
}

// 使用Result类型进行错误传播
pub async fn process_user_request(user_id: &str) -> Result<String, AppError> {
    let user = fetch_user(user_id)
        .await
        .context("Failed to fetch user")?;
    
    let result = process_user_data(&user)
        .await
        .context("Failed to process user data")?;
    
    Ok(result)
}

// 在main函数中处理顶层错误
#[tokio::main]
async fn main() {
    if let Err(e) = run().await {
        eprintln!("Application error: {}", e);
        
        // 打印错误链
        let mut source = e.source();
        while let Some(err) = source {
            eprintln!("Caused by: {}", err);
            source = err.source();
        }
        
        std::process::exit(1);
    }
}
```

### 18.4.3 配置管理
```rust
use serde::{Deserialize, Serialize};
use std::fs;
use anyhow::Result;

#[derive(Debug, Serialize, Deserialize)]
pub struct AppConfig {
    pub server: ServerConfig,
    pub database: DatabaseConfig,
    pub logging: LoggingConfig,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct ServerConfig {
    pub host: String,
    pub port: u16,
    pub workers: usize,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct DatabaseConfig {
    pub url: String,
    pub max_connections: u32,
    pub timeout: u64,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct LoggingConfig {
    pub level: String,
    pub file: Option<String>,
}

impl AppConfig {
    pub fn load() -> Result<Self> {
        // 优先级：环境变量 > 配置文件 > 默认值
        let config_path = std::env::var("CONFIG_PATH")
            .unwrap_or_else(|_| "config.toml".to_string());
        
        let config_str = fs::read_to_string(&config_path)
            .or_else(|_| {
                println!("Config file not found, using defaults");
                Ok(Self::default_config())
            })?;
        
        let mut config: AppConfig = toml::from_str(&config_str)?;
        
        // 环境变量覆盖
        if let Ok(port) = std::env::var("PORT") {
            config.server.port = port.parse()?;
        }
        
        if let Ok(db_url) = std::env::var("DATABASE_URL") {
            config.database.url = db_url;
        }
        
        Ok(config)
    }
    
    fn default_config() -> String {
        r#"
[server]
host = "127.0.0.1"
port = 8080
workers = 4

[database]
url = "postgresql://localhost/myapp"
max_connections = 10
timeout = 30

[logging]
level = "info"
        "#.to_string()
    }
}
```

### 18.4.4 性能优化技巧
```rust
use std::sync::Arc;
use tokio::sync::RwLock;
use dashmap::DashMap;

// 1. 使用合适的数据结构
pub struct OptimizedCache<K, V> {
    data: DashMap<K, V>,  // 并发友好的HashMap
    max_size: usize,
}

// 2. 减少内存分配
pub fn process_large_dataset(data: &[u8]) -> Vec<u8> {
    let mut result = Vec::with_capacity(data.len()); // 预分配容量
    // 处理逻辑...
    result
}

// 3. 使用零拷贝技术
use bytes::Bytes;

pub async fn handle_large_response(data: Bytes) -> Result<()> {
    // 直接使用Bytes，避免不必要的拷贝
    send_response(data).await
}

// 4. 批量处理
pub async fn batch_process_items<T>(items: Vec<T>, batch_size: usize) -> Result<()> {
    for chunk in items.chunks(batch_size) {
        // 批量处理，减少系统调用
        process_batch(chunk).await?;
    }
    Ok(())
}

// 5. 连接池管理
use sqlx::PgPool;

pub struct DatabaseService {
    pool: PgPool,
}

impl DatabaseService {
    pub async fn new(database_url: &str) -> Result<Self> {
        let pool = PgPool::connect(database_url).await?;
        Ok(DatabaseService { pool })
    }
    
    pub async fn get_user(&self, id: i64) -> Result<Option<User>> {
        // 复用连接池中的连接
        let user = sqlx::query_as!(User, "SELECT * FROM users WHERE id = $1", id)
            .fetch_optional(&self.pool)
            .await?;
        Ok(user)
    }
}
```

---

**结语**：通过这18章的学习，你已经掌握了Rust编程的核心概念和实际应用技能。继续实践和探索，你将能够构建出高性能、安全可靠的Rust应用程序！
