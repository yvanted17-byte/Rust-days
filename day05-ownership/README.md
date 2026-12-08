# Day 05 - Ownership

[← Day 04](../day04-control-flow/README.md) | [Overview](../README.md) | [Day 06 →](../day06-references-slices/README.md)

**Time:** about 3 hours (ownership takes a while to click)

## Reading

- [Ch. 4.1 What is Ownership?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)

## Goals

- Know the 3 ownership rules
- Understand move vs clone vs copy
- Understand stack vs heap at a simple level

## Key ideas

| Concept | Meaning |
|---|---|
| Rule 1 | each value has one owner |
| Rule 2 | only one owner at a time |
| Rule 3 | when the owner leaves the scope, the value is dropped |
| Move | after `let b = a;` the old `a` can't be used anymore (for a `String`) |
| Copy types | integers, bool, char are copied, not moved |

## Example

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

- Every value has one owner. When the owner goes out of `{ }`, the value is freed.
- `let b = a;` for a `String` moves it, so `a` can't be used anymore. This prevents freeing memory twice.
- `.clone()` makes a deep copy. That costs time and memory, so only use it when you really need it.
- Simple types (`i32`, `bool`, `char`, `f64`) live on the stack and are just copied.

## Warm-up

- [ ] Write code that moves a String and try to use the old variable. Read the compiler error carefully
- [ ] Fix it once with `.clone()`

## Project: `ownership-lab`

A program that shows ownership in action, with a comment on every step saying who owns what.

Everything goes in [`ownership-lab/`](ownership-lab/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](ownership-lab/Cargo.toml)
- [`src/main.rs`](ownership-lab/src/main.rs)

### Steps

1. [ ] Function `take(s: String)` that prints and takes ownership
2. [ ] Function `give() -> String` that creates and returns a String
3. [ ] Function `take_and_give_back(s: String) -> String`
4. [ ] In `main`, call them and write a comment above each line: who is the owner now?
5. [ ] Add 3 lines that would NOT compile, commented out, each with the compiler error message copied as a comment

### Example

```rust
// s1 owns "hello"
let s1 = give();
// s1 is moved into take(); s1 can't be used anymore
take(s1);
```

### Bonus

Write a short `EXPLANATION.md` in your own words (5-10 sentences) about ownership.

## Checklist

- [ ] I can say the 3 rules without looking
- [ ] I know why `i32` is copied but `String` is moved
- [ ] I read and understood at least 3 compiler errors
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

[← Day 04](../day04-control-flow/README.md) | [Overview](../README.md) | [Day 06 →](../day06-references-slices/README.md)
