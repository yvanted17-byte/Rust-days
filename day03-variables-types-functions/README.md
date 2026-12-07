# Day 03 – Variables, Data Types and Functions

[⬅ Previous day](../day02-guessing-game/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day04-control-flow/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 3.1 Variables and Mutability](https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html)
- [Ch. 3.2 Data Types](https://doc.rust-lang.org/book/ch03-02-data-types.html)
- [Ch. 3.3 Functions](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html)
- [Ch. 3.4 Comments](https://doc.rust-lang.org/book/ch03-04-comments.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Know the basic types (i32, u32, f64, bool, char)
- Use tuples and arrays
- Write functions with parameters and return values

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `Shadowing` | `let x = x + 1;` creates a new variable with the same name |
| `Constants` | `const MAX: u32 = 100;` |
| `Integer overflow` | u8 can only hold 0-255 |
| `Expression vs statement` | a line without `;` returns a value |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
const FACTOR: f64 = 1.8;

fn c_to_f(celsius: f64) -> f64 {
    celsius * FACTOR + 32.0   // no ; → this value is returned
}

fn main() {
    let temp = 36.6;
    let result = c_to_f(temp);
    println!("{:.2} C = {:.2} F", temp, result);

    let point: (i32, f64) = (5, 2.5);   // a tuple
    println!("x = {}, y = {}", point.0, point.1);
}
```

**What happens here:**

- `const` – a value that never changes. Name in CAPITALS, type is required.
- `fn c_to_f(celsius: f64) -> f64` – takes one `f64` (decimal number) and returns an `f64`.
- The last line **without `;`** is the return value. With `;` it would return nothing!
- `{:.2}` – print with 2 decimals.
- A tuple groups different types; read parts with `.0`, `.1`.

## ✍️ 4. Quick practice (warm-up)

- [ ] Create a tuple `(i32, f64, char)` and print each part
- [ ] Write a function `square(n: i32) -> i32`

## 🛠 5. Mini project: `unit-converter`

**Goal:** A menu-based unit converter.

Create it inside this folder: `day03-variables-types-functions/unit-converter/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `unit-converter/` and run `cargo run` when you have written code.

- [`Cargo.toml`](unit-converter/Cargo.toml)
- [`src/main.rs`](unit-converter/src/main.rs)

### Requirements (do them in this order)

1. [ ] Show a menu: 1) °C → °F  2) °F → °C  3) km → miles  4) kg → pounds  5) quit
2. [ ] Write ONE function per conversion, each with a parameter and a return value (`fn c_to_f(c: f64) -> f64`)
3. [ ] Use a `const` for every conversion factor
4. [ ] Loop the menu until the user chooses 5
5. [ ] Print results with 2 decimals: `{:.2}`

### Example of how it should look

```text
1) C->F 2) F->C 3) km->miles 4) kg->lb 5) quit
Choice: 1
Value: 36.6
36.60 C = 97.88 F
```

### ⭐ Bonus (only if you have time)

Add a function that returns a tuple: `fn stats(a: f64, b: f64) -> (f64, f64)` returning sum and average.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I can explain shadowing vs `mut`
- [ ] I know why `fn f() -> i32 { 5 }` works without `return`
- [ ] My converter uses consts and functions
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 03 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day02-guessing-game/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day04-control-flow/README.md)
