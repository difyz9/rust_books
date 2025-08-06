# 第12章 宏编程

## 12.1 声明式宏

### 12.1.1 macro_rules!
```rust
macro_rules! say_hello {
    () => {
        println!("Hello!");
    };
}

macro_rules! create_function {
    ($func_name:ident) => {
        fn $func_name() {
            println!("You called {:?}()", stringify!($func_name));
        }
    };
}

fn main() {
    say_hello!();
    
    create_function!(foo);
    create_function!(bar);
    
    foo();
    bar();
}
```

### 12.1.2 模式匹配
```rust
macro_rules! vec_new {
    ( $( $x:expr ),* ) => {
        {
            let mut temp_vec = Vec::new();
            $(
                temp_vec.push($x);
            )*
            temp_vec
        }
    };
}

fn main() {
    let v = vec_new![1, 2, 3, 4, 5];
    println!("{:?}", v);
}
```

## 12.2 过程宏

### 12.2.1 自定义derive
```rust
// 在 Cargo.toml 中
// [lib]
// proc-macro = true

// [dependencies]
// syn = "2.0"
// quote = "1.0"
// proc-macro2 = "1.0"

use proc_macro::TokenStream;
use quote::quote;
use syn;

#[proc_macro_derive(HelloMacro)]
pub fn hello_macro_derive(input: TokenStream) -> TokenStream {
    let ast = syn::parse(input).unwrap();
    impl_hello_macro(&ast)
}

fn impl_hello_macro(ast: &syn::DeriveInput) -> TokenStream {
    let name = &ast.ident;
    let gen = quote! {
        impl HelloMacro for #name {
            fn hello_macro() {
                println!("Hello, Macro! My name is {}!", stringify!(#name));
            }
        }
    };
    gen.into()
}
```

### 12.2.2 属性宏
```rust
#[proc_macro_attribute]
pub fn route(args: TokenStream, input: TokenStream) -> TokenStream {
    // 处理属性参数和函数
    input
}
```

### 12.2.3 函数式宏
```rust
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
    // 处理类似 SQL 的语法
    input
}
```

## 12.3 实践练习

### 练习1：自定义Debug宏
```rust
macro_rules! debug_print {
    ($val:expr) => {
        println!("[DEBUG] {} = {:?}", stringify!($val), $val);
    };
    ($($val:expr),+ $(,)?) => {
        $(
            println!("[DEBUG] {} = {:?}", stringify!($val), $val);
        )+
    };
}

fn main() {
    let x = 42;
    let y = "hello";
    let z = vec![1, 2, 3];
    
    debug_print!(x);
    debug_print!(y, z);
}
```

---

**下一章预告**：第13章将学习包管理与Cargo的高级用法。
