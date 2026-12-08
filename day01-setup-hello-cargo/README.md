# Day 01 - Setup, Hello World and Cargo

[Overview](../README.md) | [Day 02 →](../day02-guessing-game/README.md)

**Time:** about 2 hours

## Reading

- [Ch. 1.1 Installation](https://doc.rust-lang.org/book/ch01-01-installation.html)
- [Ch. 1.2 Hello, World!](https://doc.rust-lang.org/book/ch01-02-hello-world.html)
- [Ch. 1.3 Hello, Cargo!](https://doc.rust-lang.org/book/ch01-03-hello-cargo.html)

## Goals

- Install Rust with rustup and check it with `rustc --version`
- Create, build and run a project with Cargo
- Understand what `main`, `println!` and `Cargo.toml` are

## Key ideas

| Concept | Meaning |
|---|---|
| `rustup` | the tool that installs and updates Rust |
| `cargo new` / `build` / `run` / `check` | create, compile, run, quickly check a project |
| `fn main()` | the program starts here |
| `println!` | a macro (the `!`) that prints text |

## Example

```rust
fn main() {
    let name = "Yvan";
    println!("Hello, {}!", name);
    println!("{} + {} = {}", 2, 3, 2 + 3);
}
```

- `fn main()`: the program always starts here.
- `let name = "Yvan";`: creates a variable (a box with a name).
- `println!`: prints a line. The `!` means it is a *macro*, not a normal function.
- `{}`: a placeholder. Rust puts the values after the comma into the `{}` in order.

## Warm-up

- [ ] Run `cargo new hello` and run it
- [ ] Change the message and run again
- [ ] Run `cargo check` and see that it is faster than `cargo build`

## Project: `greeter`

A small program that says hello and prints a few lines about me. Nothing fancy, the point is to get comfortable with Cargo.

Everything goes in [`greeter/`](greeter/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](greeter/Cargo.toml)
- [`src/main.rs`](greeter/src/main.rs)

### Steps

1. [ ] Run `cargo run` once to check that the project builds
2. [ ] Print a welcome banner made of `=` characters
3. [ ] Print your name, your study program and today's goal on 3 separate lines
4. [ ] Use `println!("{}", ...)` with at least 2 placeholders in one line
5. [ ] Print a small ASCII drawing (a box, a house, anything)

### Expected output (roughly)

```text
==============================
  Welcome to my first Rust app
==============================
Name: Yvan | Study: Computer Science
Today's goal: learn Cargo
```

### Bonus

Read your name from the keyboard with `std::io::stdin().read_line` (preview of Day 02).

## Checklist

- [ ] I can explain the difference between `rustc` and `cargo`
- [ ] I know where the compiled program lives (`target/debug/`)
- [ ] `cargo run` works for my greeter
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

[Overview](../README.md) | [Day 02 →](../day02-guessing-game/README.md)
