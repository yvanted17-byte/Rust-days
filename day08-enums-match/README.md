# Day 08 - Enums, Option and match

[← Day 07](../day07-structs/README.md) | [Overview](../README.md) | [Day 09 →](../day09-modules-crates/README.md)

**Time:** 2-3 hours

## Reading

- [Ch. 6.1 Defining an Enum](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html)
- [Ch. 6.2 match](https://doc.rust-lang.org/book/ch06-02-match.html)
- [Ch. 6.3 if let](https://doc.rust-lang.org/book/ch06-03-if-let.html)

## Goals

- Define enums with data
- Use `Option<T>` instead of null
- Match all cases, use `_` and `if let`

## Key ideas

| Concept | Meaning |
|---|---|
| Enum with data | `enum Msg { Quit, Move { x: i32, y: i32 }, Write(String) }` |
| `Option<T>` | `Some(value)` or `None` |
| Exhaustive match | the compiler forces you to handle every case |

## Example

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

- An `enum` is a type that is one of several variants. Variants can carry data.
- `Option<f64>` is either `Some(number)` or `None`. Rust has no `null`, this is what you use instead.
- `match` must handle every variant, otherwise it doesn't compile. This avoids forgotten cases.
- `if b == 0.0` after a pattern is a *guard*: an extra condition.
- `if let` is a short `match` when you only care about one case.

## Warm-up

- [ ] Enum `Coin` with value_in_cents (book)
- [ ] `fn plus_one(x: Option<i32>) -> Option<i32>`

## Project: `enum-calculator`

A calculator where every operation is an enum variant.

Everything goes in [`enum-calculator/`](enum-calculator/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](enum-calculator/Cargo.toml)
- [`src/main.rs`](enum-calculator/src/main.rs)

### Steps

1. [ ] `enum Operation { Add(f64, f64), Sub(f64, f64), Mul(f64, f64), Div(f64, f64) }`
2. [ ] `fn calculate(op: Operation) -> Option<f64>` that returns `None` for division by zero
3. [ ] Parse input like `3 * 4` into an Operation (split by spaces)
4. [ ] Use `match` to print the result or `Error: division by zero`
5. [ ] Add an `enum Command { Calc(Operation), Help, Quit }` for the main loop

### Expected output (roughly)

```text
> 3 * 4
= 12
> 5 / 0
Error: division by zero
> help
Use: number op number
> quit
```

### Bonus

Add `Pow(f64, f64)` and `Sqrt(f64)` (None for negative numbers).

## Checklist

- [ ] I never used `unwrap()` on user input
- [ ] My match handles every variant
- [ ] I used `if let` at least once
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

[← Day 07](../day07-structs/README.md) | [Overview](../README.md) | [Day 09 →](../day09-modules-crates/README.md)
