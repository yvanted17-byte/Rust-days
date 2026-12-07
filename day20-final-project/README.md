# Day 20 – Final Project: Todo CLI with file storage

[⬅ Previous day](../day19-patterns/README.md) · [🏠 Overview](../README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 17 OOP features (skim)](https://doc.rust-lang.org/book/ch17-00-oop.html)
- [Ch. 21 Final Project: Web Server (optional)](https://doc.rust-lang.org/book/ch21-00-final-project-a-web-server.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Combine everything: structs, enums, errors, collections, modules, tests
- Save and load data from a file
- Write a real README for a project

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `Project structure` | lib.rs + modules + main.rs |
| `Persistence` | save state to a file and load it at start |
| `Documentation` | `///` doc comments and `cargo doc --open` |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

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

**What happens here:**

- Split the project: `task.rs` (data), `storage.rs` (file), `commands.rs` (user commands), `main.rs` (loop only).
- `///` is a **doc comment** – `cargo doc --open` turns it into a website.
- `to_line` / a matching `from_line` function convert a task to text and back. This is how data survives a restart.
- `std::io::Result<()>` – returns nothing on success, an error if writing fails. Use `?` in callers.

## ✍️ 4. Quick practice (warm-up)

- [ ] Plan the project on paper first: which structs, which enums, which modules?

## 🛠 5. Mini project: `todo-cli`

**Goal:** A todo app you can actually use every day.

Create it inside this folder: `day20-final-project/todo-cli/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `todo-cli/` and run `cargo run` when you have written code.

- [`Cargo.toml`](todo-cli/Cargo.toml)
- [`src/main.rs`](todo-cli/src/main.rs)
- [`src/lib.rs`](todo-cli/src/lib.rs)
- [`src/task.rs`](todo-cli/src/task.rs)
- [`src/storage.rs`](todo-cli/src/storage.rs)
- [`src/commands.rs`](todo-cli/src/commands.rs)
- [`src/errors.rs`](todo-cli/src/errors.rs)

### Requirements (do them in this order)

1. [ ] Commands: `add <text>`, `list`, `done <id>`, `remove <id>`, `clear-done`, `quit`
2. [ ] `struct Task { id: u32, text: String, done: bool, priority: Priority }` with `enum Priority { Low, Medium, High }`
3. [ ] Save to `tasks.txt` after every change and load at start (simple format: `id|done|priority|text`)
4. [ ] Custom error enum + `?` for all file and parse errors
5. [ ] Modules: `task.rs`, `storage.rs`, `commands.rs`
6. [ ] At least 10 tests
7. [ ] A project README with usage examples

### Example of how it should look

```text
> add Learn lifetimes --high
Added task 3
> list
[ ] 1 (M) Buy milk
[x] 2 (L) Call mom
[ ] 3 (H) Learn lifetimes
```

### ⭐ Bonus (only if you have time)

Use the `serde` + `serde_json` crates to store tasks as JSON, or `clap` for argument parsing.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] Data survives a restart
- [ ] 10+ tests pass
- [ ] No `unwrap()` on user input or files
- [ ] README explains how to use it
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 20 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day19-patterns/README.md) · [🏠 Overview](../README.md)
