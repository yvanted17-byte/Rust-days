# Day 08 – Enums, Option and match

[⬅ Previous day](../day07-structs/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day09-modules-crates/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 6.1 Defining an Enum](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html)
- [Ch. 6.2 match](https://doc.rust-lang.org/book/ch06-02-match.html)
- [Ch. 6.3 if let](https://doc.rust-lang.org/book/ch06-03-if-let.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Define enums with data
- Use `Option<T>` instead of null
- Match all cases, use `_` and `if let`

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `Enum with data` | `enum Msg { Quit, Move { x: i32, y: i32 }, Write(String) }` |
| `Option<T>` | `Some(value)` or `None` |
| `Exhaustive match` | the compiler forces you to handle every case |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
enum Operation {
    Add(f64, f64),
    Div(f64, f64),
}

fn calculate(op: Operation) -> Option<f64> {
    match op {
        Operation::Add(a, b) => Some(a + b),
        Operation::Div(_, b) if b == 0.0 => None,   // guard
        Operation::Div(a, b) => Some(a / b),
    }
}

fn main() {
    match calculate(Operation::Div(5.0, 0.0)) {
        Some(r) => println!("= {r}"),
        None => println!("Error: division by zero"),
    }
    if let Some(r) = calculate(Operation::Add(2.0, 3.0)) {
        println!("= {r}");
    }
}
```

**What happens here:**

- An `enum` is a type that is **one of several variants**. Variants can carry data.
- `Option<f64>` is either `Some(number)` or `None`. Rust has no `null` – this replaces it.
- `match` must handle **every** variant, otherwise it doesn't compile. This avoids forgotten cases.
- `if b == 0.0` after a pattern is a *guard*: an extra condition.
- `if let` is a short `match` when you only care about one case.

## ✍️ 4. Quick practice (warm-up)

- [ ] Enum `Coin` with value_in_cents (book)
- [ ] `fn plus_one(x: Option<i32>) -> Option<i32>`

## 🛠 5. Mini project: `enum-calculator`

**Goal:** A calculator built around an enum.

Create it inside this folder: `day08-enums-match/enum-calculator/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `enum-calculator/` and run `cargo run` when you have written code.

- [`Cargo.toml`](enum-calculator/Cargo.toml)
- [`src/main.rs`](enum-calculator/src/main.rs)

### Requirements (do them in this order)

1. [ ] `enum Operation { Add(f64, f64), Sub(f64, f64), Mul(f64, f64), Div(f64, f64) }`
2. [ ] `fn calculate(op: Operation) -> Option<f64>` – return `None` for division by zero
3. [ ] Parse input like `3 * 4` into an Operation (split by spaces)
4. [ ] Use `match` to print the result or `Error: division by zero`
5. [ ] Add an `enum Command { Calc(Operation), Help, Quit }` for the main loop

### Example of how it should look

```text
> 3 * 4
= 12
> 5 / 0
Error: division by zero
> help
Use: number op number
> quit
```

### ⭐ Bonus (only if you have time)

Add `Pow(f64, f64)` and `Sqrt(f64)` (None for negative numbers).

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I never used `unwrap()` on user input
- [ ] My match handles every variant
- [ ] I used `if let` at least once
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 08 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day07-structs/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day09-modules-crates/README.md)
