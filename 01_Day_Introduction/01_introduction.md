# 30 Days Of Rust: Day 01 - Introduction

[Overview](../README.md) | [Day 02 >>](../02_Day_Guessing_game/02_guessing_game.md)

- [Welcome](#welcome)
- [What is Rust?](#what-is-rust)
- [Installing Rust](#installing-rust)
- [Hello, World!](#hello-world)
- [Cargo](#cargo)
- [Printing with placeholders](#printing-with-placeholders)
- [Comments](#comments)
- [Reading compiler errors](#reading-compiler-errors)
- [Read more](#read-more)
- [Exercises: Day 01](#exercises-day-01)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: greeter](#project-greeter)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Welcome

Day 01 is about getting Rust running and writing the first program. No big theory yet. By the end of today I want to be able to create a project, run it and change it without feeling lost.

## What is Rust?

Rust is a programming language for fast and reliable programs. It was started at Mozilla, and version 1.0 came out in 2015. Today it's used for command line tools, web servers, game engines, operating systems and a lot more.

Three things make Rust special:

- **Fast**: Rust compiles to machine code, like C and C++. There is no garbage collector running in the background.
- **Safe**: the compiler checks how memory is used. Many bugs that crash C programs simply don't compile in Rust.
- **Helpful compiler**: the error messages are long, but they usually tell you exactly what's wrong and how to fix it.

The price for this is that Rust is stricter than Python or JavaScript. The compiler will say "no" a lot in the beginning. That's normal. Reading the error message carefully is a skill I'll practise every day.

## Installing Rust

Rust is installed with a tool called `rustup`. It installs the compiler and keeps it up to date.

1. Go to https://rustup.rs and follow the instructions.
2. On Windows, the installer asks for the Visual Studio C++ Build Tools. Install them, Rust needs them to link programs.
3. Open a **new** terminal and check the installation:

```bash
rustc --version
cargo --version
```

If both commands print a version number, everything works. Later, `rustup update` updates Rust to the newest version.

For the editor I use VS Code with the **rust-analyzer** extension. It shows errors while typing, completes code and shows the type of every variable.

## Hello, World!

The classic first program. Create a file called `main.rs`:

```rust
fn main() {
    println!("Hello, world!");
}
```

Compile and run it in the terminal:

```bash
rustc main.rs
./main        # on Windows: .\main.exe
or
#or a simple
cargo run #with root the document containing your file
```

What's going on here:

- `fn main()` defines a function called `main`. Every Rust program starts in `main`.
- The code of the function goes between `{` and `}`.
- `println!` prints a line of text. The `!` means it is a *macro*, not a normal function. For now that just means: remember the `!`.
- The line ends with `;`. Most lines in Rust end with a semicolon.

## Cargo

Using `rustc` directly is fine for one file. Real projects use **Cargo**, Rust's build tool and package manager. It creates projects, compiles them, runs them and downloads libraries.

Create a new project:

```bash
cargo new hello_cargo
cd hello_cargo
```

Cargo creates this structure:

```text
hello_cargo/
├── Cargo.toml
└── src/
    └── main.rs
```

- `Cargo.toml` is the project's settings file: name, version, Rust edition and dependencies (libraries).
- `src/main.rs` already contains a Hello World program.

The commands I'll use every day:

| Command | What it does |
|---|---|
| `cargo new name` | creates a new project |
| `cargo build` | compiles the project into `target/debug/` |
| `cargo run` | compiles and runs it in one step |
| `cargo check` | only checks if the code compiles (much faster than build) |
| `cargo build --release` | compiles an optimised version into `target/release/` |

Most of the time `cargo run` is all I need.

## Printing with placeholders

`println!` can put values into the text. `{}` is a placeholder:

```rust
fn main() {
    let name = "Yvan";
    let year = 1;

    println!("Hello, {}!", name);
    println!("{} is in year {} of computer science", name, year);
    println!("{name} is in year {year}"); // variable names can go inside the braces
}
```

- `let name = "Yvan";` creates a variable. Day 03 is all about variables.
- The values after the text fill the `{}` placeholders in order.
- `{name}` puts the variable directly into the text. This is shorter and easier to read.
- `print!` works the same way but doesn't add a new line at the end.

## Comments

Comments are notes for humans. The compiler ignores them.

```rust
// This is a comment on its own line.

fn main() {
    println!("Comments are ignored"); // a comment at the end of a line

    /* A block comment
       can go over several lines. */
}
```

I'll mostly use `//`. Later (Day 29) I'll meet `///` doc comments, which turn into documentation.

## Reading compiler errors

Let's make a mistake on purpose. Remove the `;` and the `!`:

```text
fn main() {
    println("Hello")
}
```

`cargo run` now prints an error that says something like *expected function, found macro `println`* and even suggests adding the `!`. The format is always the same:

- the error message on top
- the file and line number (`src/main.rs:2:5` means line 2, column 5)
- the code with the problem underlined
- often a `help:` line with the fix

Getting used to this now saves a lot of time later.

## Read more

- [Ch. 1.1 Installation](https://doc.rust-lang.org/book/ch01-01-installation.html)
- [Ch. 1.2 Hello, World!](https://doc.rust-lang.org/book/ch01-02-hello-world.html)
- [Ch. 1.3 Hello, Cargo!](https://doc.rust-lang.org/book/ch01-03-hello-cargo.html)

## Exercises: Day 01

### Exercises: Level 1

1. Install Rust and check the versions with `rustc --version` and `cargo --version`.
2. Write Hello World in a single file and compile it with `rustc`.
3. Create a project with `cargo new day1` and run it with `cargo run`.
4. Change the message so it prints your name.
5. Run `cargo check`, then `cargo build`, and look at what appears in the `target/` folder.

### Exercises: Level 2

1. Print three lines: your name, your city and your favourite programming language, using three `println!` calls.
2. Print the same three facts in one `println!` with three `{}` placeholders.
3. Remove a `;` on purpose, run `cargo run` and read the error. Then fix it.
4. Write `println("hi")` without the `!` and read what the compiler suggests.

### Exercises: Level 3

1. Use `print!` (without `ln`) three times, then one `println!`. What's the difference in the output?
2. Run `cargo build --release` and compare the size of the files in `target/debug/` and `target/release/`.
3. Find out what `\n` and `\t` do inside a string by printing `"a\tb\nc"`.

## Project: `greeter`

A small program that says hello and prints a few lines about me. Nothing fancy, the point is to get comfortable with Cargo.

Everything goes in [`greeter/`](greeter/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](greeter/Cargo.toml)
- [`src/main.rs`](greeter/src/main.rs)

### Steps

1. [ ] Run `cargo run` once to check that the project builds
2. [ ] Print a welcome banner made of `=` characters
3. [ ] Print your name, your study program and today's goal on 3 separate lines
4. [ ] Use `println!("{}", ...)` with at least 2 placeholders in one line
5. [ ] Print a small ASCII drawing (a box, a house, anything)

### Expected output (roughly)

```text
==============================
  Welcome to my first Rust app
==============================
Name: Yvan | Study: Computer Science
Today's goal: learn Cargo
```

### Bonus

Read your name from the keyboard with `std::io::stdin().read_line` (preview of Day 02).

### Checklist

- [ ] I can explain the difference between `rustc` and `cargo`
- [ ] I know where the compiled program lives (`target/debug/`)
- [ ] `cargo run` works for my greeter

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #12](https://github.com/yvanted17-byte/Rust-days/issues/12). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[Overview](../README.md) | [Day 02 >>](../02_Day_Guessing_game/02_guessing_game.md)
