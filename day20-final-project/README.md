# Day 20 - Final Project: Todo CLI

[← Day 19](../day19-patterns/README.md) | [Overview](../README.md)

**Time:** 5-6 hours, split over two sessions if needed

## Reading

- [Ch. 18 Object-Oriented Programming Features](https://doc.rust-lang.org/book/ch18-00-oop.html) (skim it)
- [Ch. 21 Final Project: Building a Multithreaded Web Server](https://doc.rust-lang.org/book/ch21-00-final-project-a-web-server.html) (optional)

## Goals

- Combine everything: structs, enums, errors, collections, modules, tests
- Save and load data from a file
- Write a real README for a project

## Key ideas

| Concept | Meaning |
|---|---|
| Project structure | `lib.rs` + modules + `main.rs` |
| Persistence | save state to a file and load it at start |
| Documentation | `///` doc comments and `cargo doc --open` |

## Example

```rust
// src/task.rs
#[derive(Debug, Clone, PartialEq)]
pub enum Priority { Low, Medium, High }

#[derive(Debug, Clone)]
pub struct Task { pub id: u32, pub text: String, pub done: bool, pub priority: Priority }

impl Task {
    /// Turns a task into one line for the file: `1|false|H|Buy milk`
    pub fn to_line(&self) -> String {
        let p = match self.priority { Priority::Low => "L", Priority::Medium => "M", Priority::High => "H" };
        format!("{}|{}|{}|{}", self.id, self.done, p, self.text)
    }
}

// src/storage.rs
use std::fs;
use crate::task::Task;

pub fn save(path: &str, tasks: &[Task]) -> std::io::Result<()> {
    let lines: Vec<String> = tasks.iter().map(|t| t.to_line()).collect();
    fs::write(path, lines.join("\n"))
}
```

- Split the project: `task.rs` (data), `storage.rs` (file), `commands.rs` (user commands), `errors.rs` (error type), `main.rs` (loop only).
- `///` is a doc comment. `cargo doc --open` turns these comments into a website.
- `to_line` / a matching `from_line` function convert a task to text and back. This is how data survives a restart.
- `std::io::Result<()>`: returns nothing on success, an error if writing fails. Use `?` in callers.

## Warm-up

- [ ] Plan the project on paper first: which structs, which enums, which modules?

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

## Checklist

- [ ] Data survives a restart
- [ ] 10+ tests pass
- [ ] No `unwrap()` on user input or files
- [ ] README explains how to use it
- [ ] I can explain today's topic out loud in 2 minutes (presenting practice)
- [ ] Code is committed and pushed

## My notes

**Finished on:**

**What I learned (in my own words):**

- 

**What was hard:**

- 

**Open questions:**

- 

---

[← Day 19](../day19-patterns/README.md) | [Overview](../README.md)
