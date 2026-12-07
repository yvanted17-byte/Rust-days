# Day 05 – Ownership (the most important Rust idea)

[⬅ Previous day](../day04-control-flow/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day06-references-slices/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 4.1 What is Ownership?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Know the 3 ownership rules
- Understand move vs clone vs copy
- Understand stack vs heap at a simple level

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `Rule 1` | each value has one owner |
| `Rule 2` | only one owner at a time |
| `Rule 3` | when the owner leaves the scope, the value is dropped |
| `Move` | `let b = a;` – `a` is no longer valid for String |
| `Copy types` | integers, bool, char are copied, not moved |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
fn take(s: String) {           // s becomes the owner
    println!("I own: {s}");
}                               // s is dropped (memory freed) here

fn main() {
    let a = String::from("hello"); // a owns "hello"
    let b = a;                     // MOVE: now b is the owner
    // println!("{a}");           // ERROR: a is no longer valid

    let c = b.clone();             // real copy of the data
    take(b);                       // b moves into the function
    println!("{c}");               // c still works

    let x = 5;
    let y = x;                     // i32 is COPIED, not moved
    println!("{x} {y}");           // both work
}
```

**What happens here:**

- Every value has **one owner**. When the owner goes out of `{ }`, the value is freed.
- `let b = a;` for a `String` **moves** it – `a` can't be used anymore. This prevents freeing memory twice.
- `.clone()` makes a deep copy – costs time and memory, so use it only when needed.
- Simple types (`i32`, `bool`, `char`, `f64`) live on the stack and are just **copied**.

## ✍️ 4. Quick practice (warm-up)

- [ ] Write code that moves a String and try to use the old variable. Read the compiler error carefully
- [ ] Fix it once with `.clone()`

## 🛠 5. Mini project: `ownership-lab`

**Goal:** A program that SHOWS ownership with comments explaining each step.

Create it inside this folder: `day05-ownership/ownership-lab/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `ownership-lab/` and run `cargo run` when you have written code.

- [`Cargo.toml`](ownership-lab/Cargo.toml)
- [`src/main.rs`](ownership-lab/src/main.rs)

### Requirements (do them in this order)

1. [ ] Function `take(s: String)` that prints and takes ownership
2. [ ] Function `give() -> String` that creates and returns a String
3. [ ] Function `take_and_give_back(s: String) -> String`
4. [ ] In `main`, call them and write a comment above each line: who is the owner now?
5. [ ] Add 3 lines that would NOT compile, commented out, each with the compiler error message copied as a comment

### Example of how it should look

```text
// s1 owns "hello"
let s1 = give();
// s1 is moved into take(); s1 can't be used anymore
take(s1);
```

### ⭐ Bonus (only if you have time)

Write a short `EXPLANATION.md` in your own words (5-10 sentences) about ownership.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I can say the 3 rules without looking
- [ ] I know why `i32` is copied but `String` is moved
- [ ] I read and understood at least 3 compiler errors
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 05 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day04-control-flow/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day06-references-slices/README.md)
