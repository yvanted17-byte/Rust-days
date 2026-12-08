# Day 11 - Error Handling: panic!, Result and ?

[← Day 10](../day10-collections/README.md) | [Overview](../README.md) | [Day 12 →](../day12-generics-traits/README.md)

**Time:** about 3 hours

## Reading

- [Ch. 9.1 panic!](https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html)
- [Ch. 9.2 Result](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html)
- [Ch. 9.3 To panic! or Not](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html)

## Goals

- Know when to panic and when to return Result
- Use `?` to pass errors up
- Write your own error enum

## Key ideas

| Concept | Meaning |
|---|---|
| `Result<T, E>` | `Ok(value)` or `Err(error)` |
| `?` | returns the error early if there is one |
| `unwrap` / `expect` | OK in examples and tests, not for user input |
| `Box<dyn Error>` | accept any error type in main |

## Example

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

- `Result<T, E>` = either `Ok(value)` or `Err(error)`. Errors are normal values in Rust.
- `map_err` converts one error type into your own error type.
- `?` means: 'if this is an `Err`, return it immediately; otherwise give me the value'.
- Your own error enum makes it clear which problem happened.

## Warm-up

- [ ] Open a file that doesn't exist and handle the error with `match`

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

## Checklist

- [ ] No `unwrap()` on file or user input
- [ ] I used `?` at least 3 times
- [ ] I wrote my own error enum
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

[← Day 10](../day10-collections/README.md) | [Overview](../README.md) | [Day 12 →](../day12-generics-traits/README.md)
