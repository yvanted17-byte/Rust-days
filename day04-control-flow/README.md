# Day 04 – Control Flow: if, loop, while, for

[⬅ Previous day](../day03-variables-types-functions/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day05-ownership/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 3.5 Control Flow](https://doc.rust-lang.org/book/ch03-05-control-flow.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Use `if / else if / else` (also as an expression)
- Use `loop`, `while` and `for` with ranges
- Return a value from a loop with `break value`

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `if as expression` | `let x = if a { 1 } else { 2 };` |
| `Ranges` | `1..10` (10 not included) and `1..=10` |
| `Loop labels` | `'outer: loop { ... break 'outer; }` |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
fn main() {
    for n in 1..=15 {                      // 1 to 15 (15 included)
        let text = if n % 15 == 0 {
            String::from("FizzBuzz")
        } else if n % 3 == 0 {
            String::from("Fizz")
        } else if n % 5 == 0 {
            String::from("Buzz")
        } else {
            n.to_string()
        };
        println!("{text}");
    }

    let mut counter = 0;
    let result = loop {
        counter += 1;
        if counter == 10 { break counter * 2; }   // loop returns 20
    };
    println!("result = {result}");
}
```

**What happens here:**

- `1..=15` – a range including 15. `1..15` would stop at 14.
- `%` – remainder of division. `n % 3 == 0` means 'n is divisible by 3'.
- `if` is an *expression*: it gives back a value we store in `text`. All branches must return the same type.
- `loop` runs forever until `break`. `break value` makes the loop return that value.

## ✍️ 4. Quick practice (warm-up)

- [ ] Print 1 to 100 with FizzBuzz
- [ ] Count down from 10 to 1 with `.rev()`

## 🛠 5. Mini project: `number-tools`

**Goal:** A small toolbox of number programs in one app.

Create it inside this folder: `day04-control-flow/number-tools/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `number-tools/` and run `cargo run` when you have written code.

- [`Cargo.toml`](number-tools/Cargo.toml)
- [`src/main.rs`](number-tools/src/main.rs)

### Requirements (do them in this order)

1. [ ] Menu with 4 tools + quit
2. [ ] Tool 1 FizzBuzz up to N
3. [ ] Tool 2 Multiplication table of N (1..=10), nicely aligned with `{:>4}`
4. [ ] Tool 3 First N Fibonacci numbers (use `u64`)
5. [ ] Tool 4 Is N a prime number? (use a `for` loop and `break`)

### Example of how it should look

```text
Choose: 4
N: 97
97 is a prime number
```

### ⭐ Bonus (only if you have time)

Tool 5: print all primes between 1 and N, 10 per line.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I used every loop type at least once
- [ ] I used `if` as an expression
- [ ] I know the difference between `..` and `..=`
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 04 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day03-variables-types-functions/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day05-ownership/README.md)
