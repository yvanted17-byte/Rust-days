# 30 Days Of Rust: Day 29 - Cargo and Crates

[<< Day 28](../28_Day_Patterns/28_patterns.md) | [Overview](../README.md) | [Day 30 >>](../30_Day_Final_project/30_final_project.md)

- [More than build and run](#more-than-build-and-run)
- [Finding and adding crates](#finding-and-adding-crates)
- [Version numbers](#version-numbers)
- [serde: structs to JSON and back](#serde-structs-to-json-and-back)
- [Formatting and linting](#formatting-and-linting)
- [Documentation comments](#documentation-comments)
- [Release builds](#release-builds)
- [Installing tools](#installing-tools)
- [Workspaces](#workspaces)
- [Read more](#read-more)
- [Exercises: Day 29](#exercises-day-29)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: json-notes](#project-json-notes)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## More than build and run

Until now I used Cargo mainly for `cargo new`, `cargo run` and `cargo test`. It can do a lot more: add libraries, check code style, find common mistakes, create documentation and build fast release versions. Today is about the tools around the code, and about using crates from crates.io, which is where Rust really gets productive.

## Finding and adding crates

[crates.io](https://crates.io) is Rust's package registry, with more than 100,000 crates. [docs.rs](https://docs.rs) has the documentation for every one of them. A few very popular ones:

| Crate | What it's for |
|---|---|
| `serde` + `serde_json` | turning structs into JSON (and other formats) and back |
| `clap` | parsing command line arguments |
| `rand` | random numbers |
| `chrono` | dates and times |
| `regex` | regular expressions |
| `reqwest` | HTTP requests |
| `anyhow` | easy error handling in applications |

Adding one:

```bash
cargo add serde --features derive
cargo add serde_json
```

`--features` turns on optional parts of a crate. `serde` needs the `derive` feature for `#[derive(Serialize, Deserialize)]`. After this, `Cargo.toml` contains something like:

```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

## Version numbers

Crates use *semantic versioning*: `MAJOR.MINOR.PATCH`, like `1.4.2`.

- PATCH goes up for bug fixes
- MINOR goes up for new features that don't break old code
- MAJOR goes up for breaking changes

`serde = "1.0"` means "any 1.x version from 1.0 on". Cargo won't jump to 2.0 by itself, because that could break my code. The exact versions used are saved in `Cargo.lock`. `cargo update` updates within the allowed range.

## serde: structs to JSON and back

JSON is the most common text format for data. With `serde`, a struct only needs two derives:

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct Note {
    id: u32,
    title: String,
    tags: Vec<String>,
}

fn main() -> Result<(), serde_json::Error> {
    let note = Note {
        id: 1,
        title: String::from("Learn serde"),
        tags: vec![String::from("rust"), String::from("json")],
    };

    let json = serde_json::to_string_pretty(&note)?; // struct -> JSON text
    println!("{json}");

    let back: Note = serde_json::from_str(&json)?;   // JSON text -> struct
    println!("{:?}", back);
    Ok(())
}
```

The output looks like:

```json
{
  "id": 1,
  "title": "Learn serde",
  "tags": [
    "rust",
    "json"
  ]
}
```

A whole `Vec<Note>` works the same way. Saving data to a file is then just `fs::write(path, json)` and loading is `fs::read_to_string(path)` followed by `serde_json::from_str`.

If the JSON doesn't fit the struct (a missing field, a number where text should be), `from_str` returns an `Err` with a clear message. No crash.

## Formatting and linting

Two tools that come with Rust:

```bash
cargo fmt     # formats all code in the official style
cargo clippy  # finds common mistakes and suggests better code
```

`cargo fmt` ends all discussions about where braces go. `clippy` knows hundreds of patterns, for example:

```rust
fn main() {
    let v = vec![1, 2, 3];
    if v.len() == 0 {           // clippy: use `v.is_empty()` instead
        println!("empty");
    }
    let name = String::from("x");
    let _copy = name.clone();   // fine here, but clippy warns when a clone isn't needed
}
```

I'll run both before every commit from now on. They make my code look like code written by experienced Rust developers.

## Documentation comments

`///` comments above an item become documentation. They support Markdown and can contain examples:

```rust
/// Adds one to the number given.
///
/// # Examples
///
/// ```
/// let five = 5;
/// assert_eq!(6, my_crate::add_one(five));
/// ```
pub fn add_one(x: i32) -> i32 {
    x + 1
}

fn main() {
    println!("{}", add_one(1));
}
```

- `cargo doc --open` builds HTML documentation for my crate and all dependencies and opens it in the browser.
- The code examples in `///` comments are run by `cargo test` as *doc tests*. So the documentation can't silently become wrong.
- `//!` at the top of `lib.rs` documents the whole crate.

## Release builds

```bash
cargo build --release
```

Debug builds compile fast and include checks like overflow detection. Release builds take longer to compile but run much faster (often 10 to 100 times). The program ends up in `target/release/`. For measuring speed, always use release mode.

Build settings can be changed in `Cargo.toml` with *profiles*:

```toml
[profile.dev]
opt-level = 0

[profile.release]
opt-level = 3
```

## Installing tools

Cargo can install programs written in Rust:

```bash
cargo install ripgrep   # a very fast grep, the command is `rg`
```

Many popular command line tools are written in Rust and can be installed this way.

## Workspaces

When a project grows into several crates that belong together, a *workspace* lets them share one `Cargo.lock` and one `target/` folder. A `Cargo.toml` at the top lists the members:

```toml
[workspace]
members = ["app", "core-lib"]
```

Not needed for small projects, but good to recognise when reading bigger repositories.

## Read more

- [Ch. 14 More about Cargo and Crates.io](https://doc.rust-lang.org/book/ch14-00-more-about-cargo.html)
- [serde documentation](https://serde.rs)
- [The Cargo Book](https://doc.rust-lang.org/cargo/)

## Exercises: Day 29

### Exercises: Level 1

1. Run `cargo fmt` and `cargo clippy` on one of your earlier projects. Fix every clippy warning.
2. Add a `///` comment to a function and look at it with `cargo doc --open`.
3. Build a project in release mode and find the program in `target/release/`.
4. Look up the `chrono` crate on docs.rs and find out how to print today's date.

### Exercises: Level 2

1. Turn a struct with 3 fields into JSON with `serde_json::to_string_pretty` and back.
2. Save a `Vec` of structs as JSON into a file and load it again.
3. Write a doc test for a function and run it with `cargo test`.

### Exercises: Level 3

1. Use `clap` with its `derive` feature to parse `--name <NAME>` and `--count <N>` arguments.
2. Load a JSON file with a missing field and print the error message from `serde_json`.

## Project: `json-notes`

A notes app for the terminal that saves everything in a JSON file, so the notes are still there after closing the program.

Everything goes in [`json-notes/`](json-notes/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](json-notes/Cargo.toml)
- [`src/main.rs`](json-notes/src/main.rs)

### Steps

1. [ ] Add the crates: `cargo add serde --features derive` and `cargo add serde_json`
2. [ ] `#[derive(Serialize, Deserialize, Debug)] struct Note { id: u32, title: String, body: String, tags: Vec<String> }`
3. [ ] Load `notes.json` at start. If the file doesn't exist yet, start with an empty list
4. [ ] Commands: `add`, `list`, `show <id>`, `delete <id>`, `tag <tag>` (all notes with that tag), `quit`
5. [ ] Save to `notes.json` after every change, with `to_string_pretty`
6. [ ] No `unwrap()` on file or JSON operations, and `cargo clippy` shows no warnings

### Expected output (roughly)

```text
> add
Title: Rust ideas
Body: build a weather app
Tags (comma separated): rust, ideas
Saved note 1
> list
1  Rust ideas  [rust, ideas]
> tag ideas
1  Rust ideas
> quit
```

### Bonus

Add a `search <word>` command that looks in titles and bodies, and use the `chrono` crate to save the date each note was created.

### Checklist

- [ ] Notes are still there after restarting the program
- [ ] I added crates with `cargo add`
- [ ] My code is formatted with `cargo fmt` and clippy is happy

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #40](https://github.com/yvanted17-byte/Rust-days/issues/40). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 28](../28_Day_Patterns/28_patterns.md) | [Overview](../README.md) | [Day 30 >>](../30_Day_Final_project/30_final_project.md)
