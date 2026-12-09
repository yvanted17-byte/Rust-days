# 30 Days Of Rust: Day 23 - Minigrep

[<< Day 22](../22_Day_Testing/22_testing.md) | [Overview](../README.md) | [Day 24 >>](../24_Day_Closures/24_closures.md)

- [A real command line tool](#a-real-command-line-tool)
- [Reading command line arguments](#reading-command-line-arguments)
- [Reading a file](#reading-a-file)
- [Grouping the configuration](#grouping-the-configuration)
- [Splitting main.rs and lib.rs](#splitting-mainrs-and-librs)
- [The search function, test first](#the-search-function-test-first)
- [Case-insensitive search with an environment variable](#case-insensitive-search-with-an-environment-variable)
- [What this day practises](#what-this-day-practises)
- [Read more](#read-more)
- [Exercises: Day 23](#exercises-day-23)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: minigrep-plus](#project-minigrep-plus)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## A real command line tool

Today I put a lot of the last days together in a real tool: a small version of `grep`, the classic program that searches for a word in a file and prints the matching lines. It follows chapter 12 of the Rust book, which builds it step by step. This lesson gives an overview of the important pieces, the book has the full walk-through.

Usage will look like this:

```bash
cargo run -- searchstring example-filename.txt
```

Everything after `--` goes to my program instead of to Cargo.

## Reading command line arguments

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    println!("{:?}", args);
}
```

- `env::args()` gives the program's arguments. `collect()` puts them into a `Vec<String>`.
- `args[0]` is the program's own name, the real arguments start at `args[1]`.

## Reading a file

```rust
use std::fs;

fn main() {
    match fs::read_to_string("poem.txt") {
        Ok(contents) => println!("With text:\n{contents}"),
        Err(e) => println!("Could not read the file: {e}"),
    }
}
```

`fs::read_to_string` reads a whole file into a `String` and returns a `Result`, because the file might not exist.

## Grouping the configuration

Instead of separate variables, the arguments go into a struct, and creating it can fail:

```rust
use std::env;
use std::process;

struct Config {
    query: String,
    file_path: String,
}

impl Config {
    fn build(args: &[String]) -> Result<Config, &'static str> {
        if args.len() < 3 {
            return Err("not enough arguments");
        }
        let query = args[1].clone();
        let file_path = args[2].clone();
        Ok(Config { query, file_path })
    }
}

fn main() {
    let args: Vec<String> = env::args().collect();

    let config = Config::build(&args).unwrap_or_else(|err| {
        eprintln!("Problem parsing arguments: {err}");
        process::exit(1);
    });

    println!("Searching for {} in {}", config.query, config.file_path);
}
```

- `build` returns a `Result` instead of panicking, so the user gets a clean message.
- `unwrap_or_else` runs the closure on `Err`.
- `eprintln!` prints to **stderr** (the error output) instead of stdout. Error messages belong there, so `cargo run > output.txt` doesn't put errors into the file.
- `process::exit(1)` ends the program with an error code.
- `clone()` is fine here: the strings are tiny, and it keeps the code simple.

## Splitting main.rs and lib.rs

The book moves all logic into `src/lib.rs`, and `main.rs` only:

1. reads the arguments
2. builds the `Config`
3. calls `run` from the library
4. prints errors and exits with an error code

```text
// src/main.rs (sketch)
use minigrep::Config;

fn main() {
    let args: Vec<String> = std::env::args().collect();
    let config = Config::build(&args).unwrap_or_else(|err| { ... });

    if let Err(e) = minigrep::run(config) {
        eprintln!("Application error: {e}");
        std::process::exit(1);
    }
}
```

`run` returns `Result<(), Box<dyn Error>>`. `Box<dyn Error>` means "any kind of error", so `?` works with file errors and others.

## The search function, test first

The heart of the program is a pure function that's easy to test:

```rust
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    let mut results = Vec::new();
    for line in contents.lines() {
        if line.contains(query) {
            results.push(line);
        }
    }
    results
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn one_result() {
        let query = "duct";
        let contents = "\
Rust:
safe, fast, productive.
Pick three.";

        assert_eq!(vec!["safe, fast, productive."], search(query, contents));
    }
}
```

- The returned lines are slices of `contents`, so the result has the lifetime `'a` of `contents` (Day 21 in action).
- `.lines()` goes through a text line by line.
- The `\` after the opening quote stops Rust from putting a newline at the start of the text.

## Case-insensitive search with an environment variable

The book adds a second search that ignores upper and lower case, switched on with an environment variable:

```rust
use std::env;

fn main() {
    let ignore_case = env::var("IGNORE_CASE").is_ok();
    println!("ignore case: {ignore_case}");
}
```

`env::var` returns `Ok` if the variable is set. Run it with `IGNORE_CASE=1 cargo run -- to poem.txt` (on Windows PowerShell: `$Env:IGNORE_CASE=1; cargo run -- to poem.txt`).

The case-insensitive search lowercases both sides before comparing:

```rust
pub fn search_case_insensitive<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    let query = query.to_lowercase();
    let mut results = Vec::new();
    for line in contents.lines() {
        if line.to_lowercase().contains(&query) {
            results.push(line);
        }
    }
    results
}

fn main() {
    let text = "Rust is fun\nI trust you\nno match here";
    println!("{:?}", search_case_insensitive("rUsT", text));
}
```

## What this day practises

Structs, `Result`, `?`, `Box<dyn Error>`, lifetimes, modules (`lib.rs`), tests, stderr and environment variables, all in one small program. If something here feels shaky, that's the day to repeat.

## Read more

- [Ch. 12 An I/O Project: Building a Command Line Program](https://doc.rust-lang.org/book/ch12-00-an-io-project.html)

## Exercises: Day 23

### Exercises: Level 1

1. Write a program that prints all its arguments, one per line, with their position.
2. Write a program that reads a file given as the first argument and prints how many lines it has.
3. Print a usage message to stderr with `eprintln!` when no argument is given.
4. Redirect the output into a file (`cargo run > out.txt`) and check that the error message still appears in the terminal.

### Exercises: Level 2

1. Follow the whole chapter 12 of the book and build `minigrep` step by step.
2. Write 3 more tests for `search`: no match, several matches, an empty query.
3. Make `Config::build` return an error message when the file name doesn't end with `.txt`.

### Exercises: Level 3

1. Add a `--count` option that only prints the number of matches.
2. Print the matching lines with the search word in uppercase.

## Project: `minigrep-plus`

My own version of grep with a few extra flags.

Everything goes in [`minigrep-plus/`](minigrep-plus/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](minigrep-plus/Cargo.toml)
- [`src/main.rs`](minigrep-plus/src/main.rs)
- [`src/lib.rs`](minigrep-plus/src/lib.rs)

### Steps

1. [ ] Everything from the book (search, case-insensitive with `IGNORE_CASE=1`)
2. [ ] Flag `-n` prints line numbers
3. [ ] Flag `-c` prints only the count of matching lines
4. [ ] Flag `-v` prints lines that do NOT match
5. [ ] Tests for every search function

### Expected output (roughly)

```text
$ cargo run -- -n rust poem.txt
3: rust is fun
7: I love rust
```

### Bonus

Support searching several files: `minigrep word a.txt b.txt` and show the file name.

### Checklist

- [ ] All logic is in lib.rs
- [ ] Errors go to stderr
- [ ] Every flag has a test

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #34](https://github.com/yvanted17-byte/Rust-days/issues/34). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 22](../22_Day_Testing/22_testing.md) | [Overview](../README.md) | [Day 24 >>](../24_Day_Closures/24_closures.md)
