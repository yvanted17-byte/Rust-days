# Day 11 – Error Handling: panic!, Result and ?

[⬅ Previous day](../day10-collections/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day12-generics-traits/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 9.1 panic!](https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html)
- [Ch. 9.2 Result](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html)
- [Ch. 9.3 To panic! or Not](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Know when to panic and when to return Result
- Use `?` to pass errors up
- Write your own error enum

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `Result<T, E>` | `Ok(value)` or `Err(error)` |
| `?` | returns the error early if there is one |
| `unwrap / expect` | OK in examples and tests, not for user input |
| `Box<dyn Error>` | accept any error type in main |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
use std::fs;

#[derive(Debug)]
enum ConfigError {
    FileNotFound,
    MissingKey(String),
}

fn read_port(path: &str) -> Result<String, ConfigError> {
    let text = fs::read_to_string(path)
        .map_err(|_| ConfigError::FileNotFound)?;   // ? = stop here if error
    for line in text.lines() {
        if let Some(value) = line.strip_prefix("port=") {
            return Ok(value.to_string());
        }
    }
    Err(ConfigError::MissingKey("port".to_string()))
}

fn main() {
    match read_port("config.txt") {
        Ok(p) => println!("port {p}"),
        Err(e) => println!("Error: {:?}", e),
    }
}
```

**What happens here:**

- `Result<T, E>` = either `Ok(value)` or `Err(error)`. Errors are normal values in Rust.
- `map_err` converts one error type into your own error type.
- `?` means: 'if this is an `Err`, return it immediately; otherwise give me the value'.
- Your own error enum makes it clear **which** problem happened.

## ✍️ 4. Quick practice (warm-up)

- [ ] Open a file that doesn't exist and handle the error with `match`

## 🛠 5. Mini project: `config-reader`

**Goal:** Read a config file and report every problem clearly.

Create it inside this folder: `day11-error-handling/config-reader/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `config-reader/` and run `cargo run` when you have written code.

- [`Cargo.toml`](config-reader/Cargo.toml)
- [`src/main.rs`](config-reader/src/main.rs)

### Requirements (do them in this order)

1. [ ] Create `config.txt` with lines like `name=MyApp`, `port=8080`, `debug=true`
2. [ ] `fn read_config(path: &str) -> Result<Config, ConfigError>`
3. [ ] `enum ConfigError { FileNotFound, MissingKey(String), InvalidValue(String) }`
4. [ ] Use `?` inside helper functions
5. [ ] `main` prints a friendly message for each error type (no panic!)

### Example of how it should look

```text
Config loaded: MyApp on port 8080 (debug: true)
--- or ---
Error: missing key 'port'
```

### ⭐ Bonus (only if you have time)

Implement `std::fmt::Display` for `ConfigError`.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] No `unwrap()` on file or user input
- [ ] I used `?` at least 3 times
- [ ] I wrote my own error enum
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 11 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day10-collections/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day12-generics-traits/README.md)
