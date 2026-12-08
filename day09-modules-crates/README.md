# Day 09 - Packages, Crates and Modules

[← Day 08](../day08-enums-match/README.md) | [Overview](../README.md) | [Day 10 →](../day10-collections/README.md)

**Time:** 2-3 hours

## Reading

- [Ch. 7 Managing Growing Projects](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)

## Goals

- Split code into modules and files
- Use `pub`, `use`, `mod`
- Understand binary crate vs library crate

## Key ideas

| Concept | Meaning |
|---|---|
| `mod` | declares a module |
| `crate::` / `super::` | a path that starts at the crate root / at the parent module |
| `pub` | makes things visible outside |
| `use` | brings a path into scope |
| `src/lib.rs` + `src/main.rs` | library and binary in one package |

## Example

```rust
// src/lib.rs
pub mod operations;      // loads src/operations.rs

// src/operations.rs
pub fn add(a: f64, b: f64) -> f64 { a + b }
fn helper() {}           // private: only usable inside this file

// src/main.rs
use calculator_modules::operations;   // crate name with _ instead of -

fn main() {
    println!("{}", operations::add(2.0, 3.0));
}
```

- `mod operations;` tells Rust: 'there is a module in the file `operations.rs`'.
- Everything is private by default. Write `pub` to make it usable from outside.
- `use` creates a shortcut so you don't write the full path every time.
- In `main.rs` the library is used by its package name (`-` becomes `_`).

## Warm-up

- [ ] Recreate the book's restaurant example

## Project: `calculator-modules`

Take the Day 08 calculator and split it into modules and files.

Everything goes in [`calculator-modules/`](calculator-modules/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](calculator-modules/Cargo.toml)
- [`src/main.rs`](calculator-modules/src/main.rs)
- [`src/lib.rs`](calculator-modules/src/lib.rs)
- [`src/operations.rs`](calculator-modules/src/operations.rs)
- [`src/parser.rs`](calculator-modules/src/parser.rs)

### Steps

1. [ ] Put `pub mod operations; pub mod parser;` in `src/lib.rs`
2. [ ] `src/operations.rs`: enum Operation + calculate
3. [ ] `src/parser.rs`: `pub fn parse(line: &str) -> Option<Operation>`
4. [ ] `src/main.rs`: only the input loop, using `use calculator_modules::...`
5. [ ] Everything that main does not need stays private

### Expected folder structure

```text
src/
├── lib.rs
├── main.rs
├── operations.rs
└── parser.rs
```

### Bonus

Add a nested module `operations::advanced` with Pow and Sqrt.

## Checklist

- [ ] main.rs is under 30 lines
- [ ] I can explain `pub` vs private
- [ ] I know the difference between `crate::` and `super::`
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

[← Day 08](../day08-enums-match/README.md) | [Overview](../README.md) | [Day 10 →](../day10-collections/README.md)
