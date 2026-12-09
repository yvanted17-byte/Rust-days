# 30 Days Of Rust: Day 08 - References and Borrowing

[<< Day 07](../07_Day_Ownership/07_ownership.md) | [Overview](../README.md) | [Day 09 >>](../09_Day_Slices/09_slices.md)

- [The problem from yesterday](#the-problem-from-yesterday)
- [References](#references)
- [Mutable references](#mutable-references)
- [The borrowing rules](#the-borrowing-rules)
- [When a borrow ends](#when-a-borrow-ends)
- [Dangling references](#dangling-references)
- [Dereferencing](#dereferencing)
- [Read more](#read-more)
- [Exercises: Day 08](#exercises-day-08)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: name-tools](#project-name-tools)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## The problem from yesterday

Passing a `String` to a function moves it. To keep using it, I had to return it again:

```rust
fn main() {
    let s1 = String::from("hello");
    let (s2, len) = calculate_length(s1);
    println!("The length of '{s2}' is {len}.");
}

fn calculate_length(s: String) -> (String, usize) {
    let length = s.len();
    (s, length)
}
```

That's a lot of work just to read a value. References fix this.

## References

A reference lets a function **use** a value without **owning** it. It's written with `&`:

```rust
fn main() {
    let s1 = String::from("hello");
    let len = calculate_length(&s1); // pass a reference
    println!("The length of '{s1}' is {len}."); // s1 still works
}

fn calculate_length(s: &String) -> usize {
    s.len()
} // s goes out of scope, but it doesn't own the String, so nothing is dropped
```

- `&s1` creates a reference to `s1`.
- `s: &String` means the function receives a reference to a `String`.
- Creating a reference is called **borrowing**. Like borrowing a book: I can read it, but I have to give it back, and it's not mine to throw away.

## Mutable references

A normal reference only allows reading. Trying to change through it fails:

```text
fn change(s: &String) {
    s.push_str(", world"); // error: cannot borrow `*s` as mutable
}
```

To allow changes, use a **mutable reference** `&mut`. The variable itself must be `mut` too:

```rust
fn main() {
    let mut s = String::from("hello");
    change(&mut s);
    println!("{s}"); // hello, world
}

fn change(text: &mut String) {
    text.push_str(", world");
}
```

I already used this on Day 02: `read_line(&mut guess)` borrows `guess` mutably so it can write into it.

## The borrowing rules

At any moment, I can have **either**:

- any number of immutable references (`&T`), **or**
- exactly one mutable reference (`&mut T`).

Never both at the same time.

```text
fn main() {
    let mut s = String::from("hello");
    let r1 = &mut s;
    let r2 = &mut s; // error: cannot borrow `s` as mutable more than once at a time
    println!("{r1}, {r2}");
}
```

```text
fn main() {
    let mut s = String::from("hello");
    let r1 = &s;
    let r2 = &mut s; // error: cannot borrow `s` as mutable because it is also borrowed as immutable
    println!("{r1}, {r2}");
}
```

Why so strict? If one part of the code reads a value while another part changes it, the reader can get garbage. This is called a *data race*, and it's one of the hardest bugs to find. Rust makes it a compile error.

## When a borrow ends

A reference only counts as "active" until its last use, not until the end of the block. So this works:

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;
    let r2 = &s;
    println!("{r1} and {r2}"); // last use of r1 and r2

    let r3 = &mut s; // fine, r1 and r2 are not used anymore
    r3.push('!');
    println!("{r3}");
}
```

## Dangling references

A dangling reference points to memory that was already freed. In Rust these can't exist:

```text
fn dangle() -> &String { // error: missing lifetime specifier
    let s = String::from("hello");
    &s
} // s is dropped here, so the reference would point to nothing
```

The fix is to return the `String` itself, which moves ownership out:

```rust
fn no_dangle() -> String {
    let s = String::from("hello");
    s
}

fn main() {
    println!("{}", no_dangle());
}
```

## Dereferencing

To change the value behind a mutable reference to a number, use `*`:

```rust
fn main() {
    let mut points = 10;
    add_bonus(&mut points);
    println!("{points}"); // 15
}

fn add_bonus(p: &mut i32) {
    *p += 5; // *p means: the value p points to
}
```

For methods like `push_str` Rust does this automatically, that's why `text.push_str(...)` worked without `*`.

## Read more

- [Ch. 4.2 References and Borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)

## Exercises: Day 08

### Exercises: Level 1

1. Write `fn print_text(s: &String)` and call it twice with the same string.
2. Write `fn add_exclamation(s: &mut String)` that adds `!` to the end.
3. Create two mutable references to the same string at the same time and read the error.
4. Write `fn double(n: &mut i32)` that doubles a number using `*`.

### Exercises: Level 2

1. Write `fn count_spaces(s: &String) -> usize` without taking ownership.
2. Change the order of the lines in the "When a borrow ends" example so that it no longer compiles. Explain why.
3. Write a function that takes a `&mut String` and replaces its content with an uppercase version (hint: `*s = s.to_uppercase();`).

### Exercises: Level 3

1. Write `fn swap_values(a: &mut i32, b: &mut i32)` that swaps two numbers. Can you call it as `swap_values(&mut x, &mut x)`? Why not?
2. Explain the two borrowing rules in your own words and give an everyday example (like a shared document).

## Project: `name-tools`

A few small tools that work on a name, all without moving or cloning it. Every function borrows.

Everything goes in [`name-tools/`](name-tools/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](name-tools/Cargo.toml)
- [`src/main.rs`](name-tools/src/main.rs)

### Steps

1. [ ] Read a full name from the user into a `String`
2. [ ] `fn letter_count(name: &String) -> usize` that counts letters without spaces
3. [ ] `fn initials(name: &String) -> String` that returns the first letter of each word (`Ada Lovelace` -> `A.L.`)
4. [ ] `fn add_title(name: &mut String, title: &str)` that puts a title in front (`Dr. Ada Lovelace`)
5. [ ] `fn make_upper(name: &mut String)` that turns the name into uppercase
6. [ ] Rule: no `.clone()` in the whole project. Print the name after every step to show it still works

### Expected output (roughly)

```text
Full name: Ada Lovelace
Letters: 11
Initials: A.L.
With title: Dr. Ada Lovelace
Uppercase: DR. ADA LOVELACE
```

### Bonus

Add `fn is_palindrome(word: &String) -> bool` that ignores upper and lower case (`Anna` is a palindrome).

### Checklist

- [ ] No `.clone()` in my code
- [ ] I used both `&` and `&mut` parameters
- [ ] I can explain why two `&mut` at the same time are not allowed

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #19](https://github.com/yvanted17-byte/Rust-days/issues/19). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 07](../07_Day_Ownership/07_ownership.md) | [Overview](../README.md) | [Day 09 >>](../09_Day_Slices/09_slices.md)
