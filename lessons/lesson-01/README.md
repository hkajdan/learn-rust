# Lesson 01: Getting Started with Rust

**Prerequisites:** Basic programming knowledge (you have this from C++, C#, Python, TypeScript)

**Estimated Time:** 1-2 hours

## Objectives

By the end of this lesson, you should be able to:
- Install Rust and understand the toolchain
- Create and run a basic Rust program
- Understand the basic structure of a Rust project
- Compare Rust's compilation model to interpreted languages you know

## Key Concepts

### Rust Installation and Toolchain

Rust provides a comprehensive toolchain including:
- `rustc`: The Rust compiler
- `cargo`: Rust's build system and package manager
- `rustup`: Toolchain manager for installing and updating Rust

### Basic Rust Program Structure

A minimal Rust program has a specific structure that differs from languages you know:
- `fn main()` as the entry point (similar to C/C++/C#)
- Explicit `println!` macro for output (different from Python/TypeScript)
- Semicolons and blocks like C-family languages

### Cargo: Rust's Build System

Cargo handles:
- Project creation and management
- Dependency management
- Building, testing, and running your code
- This is more comprehensive than npm/yarn or pip

## Exercises

### Exercise 00: Basic Syntax Reference

**Objective:** Understand the minimal Rust program structure

```rust
// Basic Rust program structure
fn main() {
    // println! is a macro (note the !)
    println!("Hello, Rust!");
    
    // This is a comment
    // Variables are immutable by default
    let message = "Welcome to Rust";
    println!("{}", message);
}
```

### Exercise 01: Install Rust and Create Your First Project

**Objective:** Set up your Rust development environment and create a basic project

**Task:** 
1. Install Rust using rustup
2. Create a new Rust project using cargo
3. Run your first Rust program

**Requirements:**
- Install Rust toolchain using `rustup`
- Create a new project with `cargo new`
- Build and run the project
- Modify the default "Hello World" to include your name

**Hints:**
- Use `rustup --help` to see installation options
- `cargo new project_name` creates a new project
- `cargo run` builds and runs your project
- Check the official Rust installation guide if you encounter issues

**Solution Approach:**
1. Install Rust: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
2. Create project: `cargo new hello_rust`
3. Navigate to project: `cd hello_rust`
4. Modify `src/main.rs` to include your name
5. Run: `cargo run`

### Exercise 02: Explore Cargo Commands

**Objective:** Learn basic cargo commands for project management

**Task:** Experiment with different cargo commands and understand what they do

**Requirements:**
- Run `cargo build` and observe the output
- Run `cargo check` and understand the difference from `cargo build`
- Run `cargo run` and see how it combines building and running
- Try `cargo --help` to see available commands

## Resources

- [Rust Installation Guide](https://www.rust-lang.org/tools/install)
- [Cargo Documentation](https://doc.rust-lang.org/cargo/)
- [The Rust Book - Getting Started](https://doc.rust-lang.org/book/ch01-00-getting-started.html)

## Checklist

- [ ] Completed Exercise 00 (Basic Syntax)
- [ ] Completed Exercise 01 (Installation and First Project)
- [ ] Completed Exercise 02 (Cargo Commands)
- [ ] Successfully ran a Rust program
- [ ] Understood the basic project structure

## Reflection Questions

1. How does Rust's installation process compare to setting up Python or Node.js environments?
2. What similarities and differences do you notice between Rust's project structure and C#/TypeScript projects?
3. How does the compilation process feel compared to interpreted languages you've used?