# 30 Days Of Rust: Day 18 - Error Handling

[<< Day 17](../17_Day_Hash_maps/17_hash_maps.md) | [Overview](../README.md) | [Day 19 >>](../19_Day_Generics/19_generics.md)

- [Two kinds of errors](#two-kinds-of-errors)
- [panic!](#panic)
- [Result](#result)
- [Reacting to different errors](#reacting-to-different-errors)
- [unwrap and expect](#unwrap-and-expect)
- [The ? operator](#the--operator)
- [Making my own error type](#making-my-own-error-type)
- [Option and Result together](#option-and-result-together)
- [When to panic and when to return Result](#when-to-panic-and-when-to-return-result)
- [Read more](#read-more)
- [Exercises: Day 18](#exercises-day-18)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: config-reader](#project-config-reader)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Two kinds of errors

Rust splits errors into two groups:

- **Unrecoverable** errors are bugs: something that should never happen, like reading index 10 of a 3-element array. The program stops with `panic!`.
- **Recoverable** errors are normal problems: a file is missing, the user typed letters instead of a number. The program should handle them. Rust uses the `Result` type for these.

Rust has no exceptions. Errors are just values that functions return.

## panic!

```text
fn main() {
    panic!("crash and burn");
}
```

This prints the message, the file and line, and stops the program. Panics also happen when code breaks a rule at runtime:

```text
let v = vec![1, 2, 3];
v[99]; // panic: index out of bounds: the len is 3 but the index is 99
```

Running with `RUST_BACKTRACE=1 cargo run` shows the list of function calls that led to the panic. That helps to find where it came from.

## Result

For errors that can happen in normal use, functions return a `Result`:

```rust
enum Result<T, E> {
    Ok(T),  // success, with the value
    Err(E), // failure, with the error
}
```

Like `Option`, it's an enum, and `Ok` and `Err` can be used directly. Opening a file returns a `Result`:

```rust
use std::fs::File;

fn main() {
    let result = File::open("hello.txt");

    match result {
        Ok(file) => println!("opened: {:?}", file),
        Err(error) => println!("could not open the file: {error}"),
    }
}
```

## Reacting to different errors

The error value tells me what went wrong. I can react differently to each kind:

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    match File::open("hello.txt") {
        Ok(_) => println!("file exists"),
        Err(e) => match e.kind() {
            ErrorKind::NotFound => println!("file not found, maybe create it?"),
            ErrorKind::PermissionDenied => println!("no permission"),
            other => println!("other problem: {other:?}"),
        },
    }
}
```

## unwrap and expect

Shortcuts that turn an `Err` into a panic:

```rust
fn main() {
    let n: i32 = "42".parse().unwrap();                 // panics on Err
    let m: i32 = "7".parse().expect("should be a number"); // panics with my message
    println!("{n} {m}");
}
```

When are they OK?

- in quick experiments and examples
- in tests
- when I know for sure it can't fail, and `expect` explains why

With user input or files, they're not OK. The user typing `abc` should not crash my program.

## The ? operator

Usually a function that hits an error shouldn't decide what to do. It should hand the error to its caller. Doing that with `match` is long:

```rust
use std::fs;
use std::io;

fn read_username_long() -> Result<String, io::Error> {
    let text = match fs::read_to_string("username.txt") {
        Ok(t) => t,
        Err(e) => return Err(e),
    };
    Ok(text.trim().to_string())
}

fn main() {
    println!("{:?}", read_username_long());
}
```

The `?` operator does exactly that in one character:

```rust
use std::fs;
use std::io;

fn read_username() -> Result<String, io::Error> {
    let text = fs::read_to_string("username.txt")?; // on Err: return the error right away
    Ok(text.trim().to_string())
}

fn main() {
    match read_username() {
        Ok(name) => println!("Hello, {name}"),
        Err(e) => println!("Error: {e}"),
    }
}
```

- `?` after a `Result`: if it's `Ok`, take the value out and continue. If it's `Err`, return the error from the function.
- `?` only works in functions that return a `Result` (or `Option`, for `Option` values).
- `main` can return a `Result` too: `fn main() -> Result<(), Box<dyn std::error::Error>>`. Then `?` works in `main`.

## Making my own error type

For my own programs, an enum is a clean way to list everything that can go wrong:

```rust
use std::fmt;

#[derive(Debug)]
enum AgeError {
    NotANumber(String),
    TooOld(u32),
}

impl fmt::Display for AgeError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AgeError::NotANumber(text) => write!(f, "'{text}' is not a number"),
            AgeError::TooOld(age) => write!(f, "{age} is too old to be true"),
        }
    }
}

fn parse_age(input: &str) -> Result<u32, AgeError> {
    let age: u32 = input
        .trim()
        .parse()
        .map_err(|_| AgeError::NotANumber(input.trim().to_string()))?;
    if age > 130 {
        return Err(AgeError::TooOld(age));
    }
    Ok(age)
}

fn main() {
    for input in ["25", "abc", "200"] {
        match parse_age(input) {
            Ok(age) => println!("age: {age}"),
            Err(e) => println!("error: {e}"),
        }
    }
}
```

- `map_err` turns one error type into another (here: the parse error into my `AgeError`), so `?` can return it.
- Implementing `Display` decides how the error looks with `{}`. Without it I could only print with `{:?}`.

## Option and Result together

They are similar, and there are methods to convert:

```rust
fn main() {
    let maybe: Option<i32> = Some(3);
    let res: Result<i32, &str> = maybe.ok_or("no value"); // Option -> Result
    let back: Option<i32> = res.ok();                     // Result -> Option
    println!("{:?} {:?}", res, back);
}
```

## When to panic and when to return Result

- If the problem is caused by a **bug** in my code (a broken promise, impossible state): panic.
- If the problem can **happen in normal use** (bad input, missing file, no network): return a `Result`.

## Read more

- [Ch. 9.1 Unrecoverable Errors with panic!](https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html)
- [Ch. 9.2 Recoverable Errors with Result](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html)
- [Ch. 9.3 To panic! or Not to panic!](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html)

## Exercises: Day 18

### Exercises: Level 1

1. Parse `"123"` and `"12a"` into `i32` and handle both results with `match`.
2. Try to open a file that doesn't exist and print a friendly message instead of crashing.
3. Write a program that panics with your own message, then run it with `RUST_BACKTRACE=1`.
4. Write `fn divide(a: f64, b: f64) -> Result<f64, String>` that returns an error for division by zero.

### Exercises: Level 2

1. Write `fn read_number(text: &str) -> Result<i32, std::num::ParseIntError>` that uses `?`.
2. Write a function that reads a file and returns the number of lines, using `?`.
3. Make `main` return `Result<(), Box<dyn std::error::Error>>` and use `?` inside it.

### Exercises: Level 3

1. Create an error enum `LoginError { EmptyName, ShortPassword(usize), WrongPassword }` with a `Display` implementation and a `login` function that returns `Result<(), LoginError>`.
2. Write a function that adds up all numbers in a file (one per line) and stops at the first bad line, reporting the line number.

## Project: `config-reader`

Read a config file and give a clear message for every kind of problem, without crashing.

Everything goes in [`config-reader/`](config-reader/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](config-reader/Cargo.toml)
- [`src/main.rs`](config-reader/src/main.rs)

### Steps

1. [ ] Create `config.txt` with lines like `name=MyApp`, `port=8080`, `debug=true`
2. [ ] `fn read_config(path: &str) -> Result<Config, ConfigError>`
3. [ ] `enum ConfigError { FileNotFound, MissingKey(String), InvalidValue(String) }`
4. [ ] Use `?` inside helper functions
5. [ ] `main` prints a friendly message for each error type (no panic!)

### Expected output (roughly)

```text
Config loaded: MyApp on port 8080 (debug: true)
--- or ---
Error: missing key 'port'
```

### Bonus

Implement `std::fmt::Display` for `ConfigError`.

### Checklist

- [ ] No `unwrap()` on file or user input
- [ ] I used `?` at least 3 times
- [ ] I wrote my own error enum

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #29](https://github.com/yvanted17-byte/Rust-days/issues/29). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 17](../17_Day_Hash_maps/17_hash_maps.md) | [Overview](../README.md) | [Day 19 >>](../19_Day_Generics/19_generics.md)
