# 30 Days Of Rust: Day 07 - Ownership

[<< Day 06](../06_Day_Control_flow/06_control_flow.md) | [Overview](../README.md) | [Day 08 >>](../08_Day_References_and_borrowing/08_references_and_borrowing.md)

- [Why ownership?](#why-ownership)
- [Stack and heap](#stack-and-heap)
- [The three rules](#the-three-rules)
- [Move](#move)
- [Clone](#clone)
- [Copy types](#copy-types)
- [Ownership and functions](#ownership-and-functions)
- [Reading ownership errors](#reading-ownership-errors)
- [Read more](#read-more)
- [Exercises: Day 07](#exercises-day-07)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: ownership-lab](#project-ownership-lab)
  - [Steps](#steps)
  - [Example](#example)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Why ownership?

Every program has to manage memory: get it when it needs it, and give it back when it's done. Languages solve this in different ways:

- Python, Java and JavaScript use a **garbage collector** that cleans up in the background. Easy, but it costs speed.
- C and C++ make the programmer free memory by hand. Fast, but easy to get wrong: freeing twice, forgetting to free, using memory that was already freed.

Rust does something else: **ownership**. A set of rules that the compiler checks. If the rules are broken, the program doesn't compile. Nothing runs in the background, and the classic memory bugs can't happen.

Ownership is THE Rust topic. It feels strange at first. Today it's fine if it only half clicks. Days 8 and 9 build on it.

## Stack and heap

Two places where values live:

- The **stack** is fast and organised like a pile of plates: last in, first out. Everything on it has a known, fixed size (`i32`, `bool`, `f64`, `char`, tuples and arrays of those).
- The **heap** is for data whose size can change or isn't known in advance, like a `String` that can grow. Getting space on the heap is slower, and someone has to give it back later.

A `String` has two parts: a small part on the stack (pointer, length, capacity) and the actual text on the heap. Ownership is mostly about who is responsible for that heap part.

## The three rules

1. Each value in Rust has an **owner** (a variable).
2. There can only be **one owner at a time**.
3. When the owner goes out of scope, the value is **dropped** (its memory is freed).

```rust
fn main() {
    {
        let s = String::from("hello"); // s is the owner from here
        println!("{s}");
    } // s goes out of scope: the String is dropped automatically
}
```

No `free()`, no garbage collector. The memory is returned exactly when the owner's scope ends.

## Move

What happens when I assign a `String` to another variable?

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1; // the String MOVES from s1 to s2

    // println!("{s1}"); // error: borrow of moved value: `s1`
    println!("{s2}");
}
```

Rust doesn't copy the heap text. It moves ownership to `s2` and makes `s1` invalid. Why? If both were valid, both would try to free the same memory at the end of the scope. That's the "double free" bug, and Rust prevents it at compile time.

## Clone

If I really want two independent copies, I ask for it with `.clone()`:

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone(); // real copy of the heap data

    println!("s1 = {s1}, s2 = {s2}"); // both work
}
```

`clone` costs time and memory, so it's a visible sign: "something expensive happens here". Using it everywhere to make the compiler happy is a beginner habit I want to avoid. Days 8 and 9 show the better way.

## Copy types

Simple stack values are copied instead of moved:

```rust
fn main() {
    let x = 5;
    let y = x; // copy, because i32 is small and lives on the stack
    println!("x = {x}, y = {y}"); // both work
}
```

Types that are copied: all integers, floats, `bool`, `char`, and tuples or arrays that only contain those. They have the `Copy` trait. `String` doesn't.

## Ownership and functions

Passing a value to a function works like assigning it: it moves or copies.

```rust
fn main() {
    let s = String::from("hello");
    takes_ownership(s); // s moves into the function
    // println!("{s}"); // error: s was moved

    let x = 5;
    makes_copy(x); // x is copied
    println!("{x}"); // still works
}

fn takes_ownership(text: String) {
    println!("{text}");
} // text is dropped here

fn makes_copy(n: i32) {
    println!("{n}");
}
```

Returning a value gives ownership back to the caller:

```rust
fn main() {
    let s1 = gives_ownership();
    let s2 = String::from("hi");
    let s3 = takes_and_gives_back(s2); // s2 moves in, the result moves into s3
    println!("{s1} {s3}");
}

fn gives_ownership() -> String {
    String::from("yours")
}

fn takes_and_gives_back(text: String) -> String {
    text
}
```

This works, but passing a value in and back out every time is annoying. Tomorrow's topic, references, solves exactly this.

## Reading ownership errors

The compiler message for a move is very precise. For the `s1`/`s2` example it says that `s1` was moved in one line, used later in another line, and that the move happened because `String` doesn't implement `Copy`. It shows all three places in the code. When I see *borrow of moved value*, I ask:

- Where did the value move? (assignment, function call, loop)
- Do I really need the old variable? If yes: borrow it (Day 08) or, if it's cheap enough, clone it.

## Read more

- [Ch. 4.1 What Is Ownership?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)

## Exercises: Day 07

### Exercises: Level 1

1. Write down the three ownership rules from memory.
2. Move a `String` into another variable and try to print the old one. Read the full error.
3. Fix exercise 2 with `.clone()`.
4. Do the same with an `i32` and explain why there is no error.

### Exercises: Level 2

1. Write a function that takes a `String` and prints its length. Call it, then try to use the string again. Fix it by returning the string from the function.
2. Create a `String` inside a `{ }` block. Where is it dropped?
3. Which of these are `Copy`: `u8`, `String`, `(i32, bool)`, `[f64; 3]`, `(i32, String)`? Test your answers.

### Exercises: Level 3

1. Write a function that takes two `String`s and returns the longer one. Which of the two inputs can still be used after the call?
2. Explain in 3 sentences, in your own words, why Rust moves a `String` instead of copying it.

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

### Checklist

- [ ] I can say the 3 rules without looking
- [ ] I know why `i32` is copied but `String` is moved
- [ ] I read and understood at least 3 compiler errors

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #18](https://github.com/yvanted17-byte/Rust-days/issues/18). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 06](../06_Day_Control_flow/06_control_flow.md) | [Overview](../README.md) | [Day 08 >>](../08_Day_References_and_borrowing/08_references_and_borrowing.md)
