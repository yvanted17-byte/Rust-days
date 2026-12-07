# Day 09 – Packages, Crates and Modules

[⬅ Previous day](../day08-enums-match/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day10-collections/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 7 Managing Growing Projects](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Split code into modules and files
- Use `pub`, `use`, `mod`
- Understand binary crate vs library crate

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `mod` | declares a module |
| `pub` | makes things visible outside |
| `use` | brings a path into scope |
| `src/lib.rs + src/main.rs` | library and binary in one package |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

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

**What happens here:**

- `mod operations;` tells Rust: 'there is a module in the file `operations.rs`'.
- Everything is **private by default**. Write `pub` to make it usable from outside.
- `use` creates a shortcut so you don't write the full path every time.
- In `main.rs` the library is used by its package name (`-` becomes `_`).

## ✍️ 4. Quick practice (warm-up)

- [ ] Recreate the book's restaurant example

## 🛠 5. Mini project: `calculator-modules`

**Goal:** Refactor your Day 8 calculator into a clean project structure.

Create it inside this folder: `day09-modules-crates/calculator-modules/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `calculator-modules/` and run `cargo run` when you have written code.

- [`Cargo.toml`](calculator-modules/Cargo.toml)
- [`src/main.rs`](calculator-modules/src/main.rs)
- [`src/lib.rs`](calculator-modules/src/lib.rs)
- [`src/operations.rs`](calculator-modules/src/operations.rs)
- [`src/parser.rs`](calculator-modules/src/parser.rs)

### Requirements (do them in this order)

1. [ ] Create `src/lib.rs` with `pub mod operations; pub mod parser;`
2. [ ] `src/operations.rs`: enum Operation + calculate
3. [ ] `src/parser.rs`: `pub fn parse(line: &str) -> Option<Operation>`
4. [ ] `src/main.rs`: only the input loop, using `use calculator_modules::...`
5. [ ] Everything that main does not need stays private

### Example of how it should look

```text
src/
├── lib.rs
├── main.rs
├── operations.rs
└── parser.rs
```

### ⭐ Bonus (only if you have time)

Add a nested module `operations::advanced` with Pow and Sqrt.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] main.rs is under 30 lines
- [ ] I can explain `pub` vs private
- [ ] I know the difference between `crate::` and `super::`
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 09 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day08-enums-match/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day10-collections/README.md)
