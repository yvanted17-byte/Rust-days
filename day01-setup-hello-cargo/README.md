# Day 01 – Setup, Hello World and Cargo

[🏠 Overview](../README.md) · [Next day ➡](../day02-guessing-game/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 1.1 Installation](https://doc.rust-lang.org/book/ch01-01-installation.html)
- [Ch. 1.2 Hello, World!](https://doc.rust-lang.org/book/ch01-02-hello-world.html)
- [Ch. 1.3 Hello, Cargo!](https://doc.rust-lang.org/book/ch01-03-hello-cargo.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Install Rust with rustup and check it with `rustc --version`
- Create, build and run a project with Cargo
- Understand what `main`, `println!` and `Cargo.toml` are

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `rustup` | the tool that installs and updates Rust |
| `cargo new / build / run / check` | create, compile, run, quickly check a project |
| `fn main()` | the program starts here |
| `println!` | a macro (the `!`) that prints text |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
fn main() {
    let name = "Yvan";
    println!("Hello, {}!", name);
    println!("{} + {} = {}", 2, 3, 2 + 3);
}
```

**What happens here:**

- `fn main()` – the program always starts here.
- `let name = "Yvan";` – creates a variable (a box with a name).
- `println!` – prints a line. The `!` means it is a *macro*, not a normal function.
- `{}` – a placeholder. Rust puts the values after the comma into the `{}` in order.

## ✍️ 4. Quick practice (warm-up)

- [ ] Run `cargo new hello` and run it
- [ ] Change the message and run again
- [ ] Run `cargo check` and see that it is faster than `cargo build`

## 🛠 5. Mini project: `greeter`

**Goal:** A small program that greets you and prints facts about the program.

Create it inside this folder: `day01-setup-hello-cargo/greeter/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `greeter/` and run `cargo run` when you have written code.

- [`Cargo.toml`](greeter/Cargo.toml)
- [`src/main.rs`](greeter/src/main.rs)

### Requirements (do them in this order)

1. [ ] `cargo new greeter`
2. [ ] Print a welcome banner made of `=` characters
3. [ ] Print your name, your study program and today's goal on 3 separate lines
4. [ ] Use `println!("{}", ...)` with at least 2 placeholders in one line
5. [ ] Print a small ASCII drawing (a box, a house, anything)

### Example of how it should look

```text
==============================
  Welcome to my first Rust app
==============================
Name: Yvan | Study: Computer Science
Today's goal: learn Cargo
```

### ⭐ Bonus (only if you have time)

Read your name from the keyboard with `std::io::stdin().read_line` (preview of Day 2).

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I can explain the difference between `rustc` and `cargo`
- [ ] I know where the compiled program lives (`target/debug/`)
- [ ] `cargo run` works for my greeter
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 01 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[🏠 Overview](../README.md) · [Next day ➡](../day02-guessing-game/README.md)
