# 30 Days Of Rust: Day 30 - Final Project

[<< Day 29](../29_Day_Cargo_and_crates/29_cargo_and_crates.md) | [Overview](../README.md)

- [The last day](#the-last-day)
- [Planning before coding](#planning-before-coding)
- [A structure that works](#a-structure-that-works)
- [Saving tasks in a simple text format](#saving-tasks-in-a-simple-text-format)
- [One error type for the whole app](#one-error-type-for-the-whole-app)
- [Testing the important parts](#testing-the-important-parts)
- [Writing the project README](#writing-the-project-readme)
- [Looking back](#looking-back)
- [What comes next](#what-comes-next)
- [Read more](#read-more)
- [Exercises: Day 30](#exercises-day-30)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: todo-cli](#project-todo-cli)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## The last day

29 days ago this started with `println!("Hello, world!")`. Today everything comes together in one real project: a todo app with structs, enums, error handling, collections, modules, file storage and tests. It's bigger than the other projects, so it's fine to split it over two or three sessions.

After the project, this lesson ends with a look back and ideas for what comes next.

## Planning before coding

For a bigger project, a few minutes of planning save hours later. Before writing code, I answer these questions on paper:

1. **What can the user do?** List every command.
2. **What data is there?** Which structs and enums, and which fields do they have?
3. **What can go wrong?** Missing file, broken file, bad input, unknown id. Each one becomes an error variant.
4. **How is the code split?** Which module is responsible for what?

## A structure that works

The structure from Day 14 and Day 23 scales well:

```text
todo-cli/
├── Cargo.toml
└── src/
    ├── main.rs      // input loop only: read a line, call commands, print results
    ├── lib.rs       // declares the modules
    ├── task.rs      // Task struct, Priority enum, converting to and from text
    ├── storage.rs   // loading and saving the file
    ├── commands.rs  // what each command does
    └── errors.rs    // the error enum and its Display implementation
```

The rule: `main.rs` talks to the user, the library does the work. Everything in the library can be tested without typing anything.

## Saving tasks in a simple text format

Without extra crates, one line per task is enough. The fields are separated by `|`:

```text
1|false|M|Buy milk
2|true|L|Call mom
```

Turning a task into a line and back:

```rust
#[derive(Debug, Clone, PartialEq)]
pub enum Priority {
    Low,
    Medium,
    High,
}

#[derive(Debug, Clone, PartialEq)]
pub struct Task {
    pub id: u32,
    pub text: String,
    pub done: bool,
    pub priority: Priority,
}

impl Task {
    pub fn to_line(&self) -> String {
        let p = match self.priority {
            Priority::Low => "L",
            Priority::Medium => "M",
            Priority::High => "H",
        };
        format!("{}|{}|{}|{}", self.id, self.done, p, self.text)
    }

    pub fn from_line(line: &str) -> Option<Task> {
        let parts: Vec<&str> = line.splitn(4, '|').collect();
        let [id, done, priority, text] = parts[..] else {
            return None;
        };
        let priority = match priority {
            "L" => Priority::Low,
            "M" => Priority::Medium,
            "H" => Priority::High,
            _ => return None,
        };
        Some(Task {
            id: id.parse().ok()?,
            done: done.parse().ok()?,
            priority,
            text: text.to_string(),
        })
    }
}

fn main() {
    let t = Task { id: 1, text: String::from("Buy milk"), done: false, priority: Priority::Medium };
    let line = t.to_line();
    println!("{line}");
    assert_eq!(Task::from_line(&line), Some(t));
}
```

- `splitn(4, '|')` splits into at most 4 parts, so a `|` inside the task text doesn't break anything.
- `let ... else` and `?` make the parsing short: any broken part returns `None`.
- The last line checks that converting there and back gives the same task. That's a perfect first unit test.

## One error type for the whole app

```rust
use std::fmt;

#[derive(Debug)]
pub enum TodoError {
    Io(std::io::Error),
    BadLine(usize),
    UnknownId(u32),
    UnknownCommand(String),
}

impl fmt::Display for TodoError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            TodoError::Io(e) => write!(f, "file problem: {e}"),
            TodoError::BadLine(n) => write!(f, "line {n} in the file is broken"),
            TodoError::UnknownId(id) => write!(f, "there is no task {id}"),
            TodoError::UnknownCommand(c) => write!(f, "unknown command '{c}', try 'help'"),
        }
    }
}

impl From<std::io::Error> for TodoError {
    fn from(e: std::io::Error) -> Self {
        TodoError::Io(e)
    }
}

fn main() {
    println!("{}", TodoError::UnknownId(7));
}
```

Implementing `From<std::io::Error>` lets `?` convert file errors into `TodoError` automatically. So in a function returning `Result<_, TodoError>`, `fs::read_to_string(path)?` just works.

## Testing the important parts

Good candidates for tests:

- `to_line` and `from_line` give back the same task
- `from_line` returns `None` for broken lines
- adding a task gives it the next free id
- `done` and `remove` with an unknown id return `Err(TodoError::UnknownId(..))`
- saving and loading a list gives the same list (use a temporary file name in the test)

## Writing the project README

A real project needs a README that tells a stranger in one minute what it is and how to use it. A simple structure:

```text
# todo-cli

A small todo app for the terminal, written in Rust.

## Usage
cargo run

## Commands
add <text> [--low|--high]   add a task
list                        show all tasks
done <id>                   mark a task as done
...

## How it works
Tasks are saved in tasks.txt, one task per line.
```

## Looking back

In 30 days I went through:

| Days | Topics |
|---|---|
| 1-6 | setup, Cargo, variables, types, functions, control flow |
| 7-9 | ownership, borrowing, slices: the heart of Rust |
| 10-13 | structs, methods, enums, `match`, `Option` |
| 14-18 | modules, vectors, strings, hash maps, error handling |
| 19-23 | generics, traits, lifetimes, testing, a real CLI tool |
| 24-27 | closures, iterators, smart pointers, threads |
| 28-30 | patterns, crates, and this final project |

## What comes next

Some ideas for after the 30 days:

- **Rustlings**: small exercises that repeat everything, good for a few minutes a day ([github.com/rust-lang/rustlings](https://github.com/rust-lang/rustlings))
- **The rest of the book**: async programming (chapter 17), advanced features (chapter 20) and the web server project (chapter 21)
- **Rust by Example**: short examples for every topic ([doc.rust-lang.org/rust-by-example](https://doc.rust-lang.org/rust-by-example/))
- **Build something I actually need**: a CLI tool for uni, a small web API with `axum`, a game with `macroquad` or `bevy`
- **Read other people's code**: small crates on GitHub, and how they structure their projects
- **Exercism Rust track**: exercises with feedback from mentors ([exercism.org/tracks/rust](https://exercism.org/tracks/rust))

## Read more

- [Ch. 18 Object-Oriented Programming Features](https://doc.rust-lang.org/book/ch18-00-oop.html) (skim it)
- [Ch. 21 Final Project: Building a Multithreaded Web Server](https://doc.rust-lang.org/book/ch21-00-final-project-a-web-server.html) (optional)

## Exercises: Day 30

### Exercises: Level 1

1. Plan the todo app on paper: commands, structs, enums, errors and modules.
2. Write `to_line` and `from_line` and a test that checks they fit together.
3. Write the `Display` implementation for your error enum.

### Exercises: Level 2

1. Write 3 tests for broken lines that `from_line` must reject.
2. Implement `From<std::io::Error>` for your error type and use `?` with a file operation.
3. Write the project README before finishing the code. Does it make you change any command?

### Exercises: Level 3

1. Read chapter 21 of the book and build the web server.
2. Write a short text (half a page) about what was hardest in these 30 days and how you got past it. Practise presenting it out loud in 2 minutes.

## Project: `todo-cli`

A todo app I can actually use every day. This is where everything from the last 19 days comes together.

Everything goes in [`todo-cli/`](todo-cli/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](todo-cli/Cargo.toml)
- [`src/main.rs`](todo-cli/src/main.rs)
- [`src/lib.rs`](todo-cli/src/lib.rs)
- [`src/task.rs`](todo-cli/src/task.rs)
- [`src/storage.rs`](todo-cli/src/storage.rs)
- [`src/commands.rs`](todo-cli/src/commands.rs)
- [`src/errors.rs`](todo-cli/src/errors.rs)

### Steps

1. [ ] Commands: `add <text>` (optional `--low` or `--high`, default is medium), `list`, `done <id>`, `remove <id>`, `clear-done`, `quit`
2. [ ] `struct Task { id: u32, text: String, done: bool, priority: Priority }` with `enum Priority { Low, Medium, High }`
3. [ ] Save to `tasks.txt` after every change and load at start (simple format: `id|done|priority|text`)
4. [ ] Own error enum in `errors.rs`, and `?` for all file and parse errors
5. [ ] Modules: `task.rs`, `storage.rs`, `commands.rs`, `errors.rs`, all declared in `lib.rs`
6. [ ] At least 10 tests
7. [ ] A project README with usage examples

### Expected output (roughly)

```text
> add Learn lifetimes --high
Added task 3
> list
[ ] 1 (M) Buy milk
[x] 2 (L) Call mom
[ ] 3 (H) Learn lifetimes
```

### Bonus

Use the `serde` + `serde_json` crates to store tasks as JSON, or `clap` for argument parsing.

### Checklist

- [ ] Data survives a restart
- [ ] 10+ tests pass
- [ ] No `unwrap()` on user input or files
- [ ] README explains how to use it

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #41](https://github.com/yvanted17-byte/Rust-days/issues/41). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 29](../29_Day_Cargo_and_crates/29_cargo_and_crates.md) | [Overview](../README.md)
