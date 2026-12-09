# 30 Days Of Rust: Day 21 - Lifetimes

[<< Day 20](../20_Day_Traits/20_traits.md) | [Overview](../README.md) | [Day 22 >>](../22_Day_Testing/22_testing.md)

- [What lifetimes are about](#what-lifetimes-are-about)
- [The problem they prevent](#the-problem-they-prevent)
- [When the compiler needs help](#when-the-compiler-needs-help)
- [Lifetime annotations](#lifetime-annotations)
- [Only annotate what's connected](#only-annotate-whats-connected)
- [Lifetime elision](#lifetime-elision)
- [Structs that hold references](#structs-that-hold-references)
- [The 'static lifetime](#the-static-lifetime)
- [How I deal with lifetime errors](#how-i-deal-with-lifetime-errors)
- [Read more](#read-more)
- [Exercises: Day 21](#exercises-day-21)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: text-highlighter](#project-text-highlighter)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## What lifetimes are about

Every reference in Rust has a *lifetime*: the part of the program where the reference is valid. Most of the time the compiler works them out on its own, and I never see them. Sometimes it can't, and I have to write them down.

Lifetimes don't change how long anything lives. They only **describe** how the lifetimes of different references relate to each other, so the compiler can check that no reference outlives its data.

## The problem they prevent

```text
fn main() {
    let r;
    {
        let x = 5;
        r = &x; // error: `x` does not live long enough
    }
    println!("r: {r}");
}
```

`x` is dropped at the end of the inner block, but `r` still points to it afterwards. That would be a dangling reference. The compiler's *borrow checker* compares the scopes and refuses.

## When the compiler needs help

This function returns the longer of two strings:

```text
fn longest(x: &str, y: &str) -> &str { // error: missing lifetime specifier
    if x.len() > y.len() { x } else { y }
}
```

The compiler doesn't know if the returned reference comes from `x` or from `y`, so it can't check how long the result is valid. I have to tell it.

## Lifetime annotations

Lifetime names start with `'` and are usually short: `'a`, `'b`.

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let a = String::from("long string is long");
    let b = String::from("xyz");
    let result = longest(a.as_str(), b.as_str());
    println!("The longest string is {result}");
}
```

Read the signature as: "for some lifetime `'a`, both parameters live at least as long as `'a`, and the result is valid for `'a` too". In practice, the result is valid as long as **both** inputs are still valid.

So this is refused, because `result` might point to `b`, which is already gone:

```text
fn main() {
    let a = String::from("long string is long");
    let result;
    {
        let b = String::from("xyz");
        result = longest(a.as_str(), b.as_str()); // error: `b` does not live long enough
    }
    println!("{result}");
}
```

## Only annotate what's connected

If the result only ever comes from one parameter, only that one needs the lifetime:

```rust
fn first<'a>(x: &'a str, _y: &str) -> &'a str {
    x
}

fn main() {
    println!("{}", first("hello", "world"));
}
```

## Lifetime elision

Why didn't I need lifetimes for `first_word(s: &str) -> &str` on Day 09? Because of three *elision rules* that the compiler applies automatically:

1. Each reference parameter gets its own lifetime.
2. If there is exactly **one** reference parameter, its lifetime is given to all returned references.
3. If one of the parameters is `&self` or `&mut self`, its lifetime is given to all returned references.

`first_word` has one input reference, so rule 2 applies. `longest` has two, and neither is `self`, so no rule decides, and I had to write it.

## Structs that hold references

A struct can hold references, but then it needs a lifetime: the struct must not outlive the data it points to.

```rust
struct Excerpt<'a> {
    part: &'a str,
}

impl<'a> Excerpt<'a> {
    fn part(&self) -> &str {
        self.part // elision rule 3: the result lives as long as &self
    }

    fn announce(&self, announcement: &str) -> &'a str {
        println!("Attention please: {announcement}");
        self.part
    }
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().unwrap();
    let ex = Excerpt { part: first_sentence };
    println!("{}", ex.part());
    println!("{}", ex.announce("first sentence"));
}
```

`Excerpt<'a>` means: an `Excerpt` can't live longer than the text its `part` points to. The benefit: no copying. The struct just looks at a piece of the original text.

## The 'static lifetime

`'static` means the reference is valid for the whole run of the program. All string literals are `'static`, because they're stored inside the program file:

```rust
fn main() {
    let s: &'static str = "I live forever";
    println!("{s}");
}
```

When the compiler suggests adding `'static`, it's usually not the real fix. Most of the time the actual problem is that something is dropped too early.

## How I deal with lifetime errors

1. Read which value "does not live long enough" and where it's dropped.
2. Can the value simply live longer (move it to an outer scope)?
3. Does the struct or function really need a reference, or would owning the data (`String` instead of `&str`) be simpler?
4. If references are the right choice, add lifetime annotations that describe where the result comes from.

## Read more

- [Ch. 10.3 Validating References with Lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)

## Exercises: Day 21

### Exercises: Level 1

1. Type the `longest` function without lifetimes and read the full error message.
2. Add the lifetimes and call it with two `String`s.
3. Write the dangling `r = &x` example and read which line the compiler points to.
4. Write `fn first_word(s: &str) -> &str` and explain which elision rule makes it work.

### Exercises: Level 2

1. Write `fn longest_of_three<'a>(a: &'a str, b: &'a str, c: &'a str) -> &'a str`.
2. Create a `struct Quote<'a> { text: &'a str, author: &'a str }` and print one quote.
3. Try to make a `Quote` outlive the `String` it points to and read the error.

### Exercises: Level 3

1. Write `fn split_first<'a>(s: &'a str, sep: char) -> (&'a str, &'a str)` that splits at the first `sep`.
2. Write a struct `Parser<'a> { input: &'a str, pos: usize }` with a method `next_word(&mut self) -> Option<&'a str>`.

## Project: `text-highlighter`

Find and highlight words in a text without copying the text.

Everything goes in [`text-highlighter/`](text-highlighter/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](text-highlighter/Cargo.toml)
- [`src/main.rs`](text-highlighter/src/main.rs)

### Steps

1. [ ] `struct Highlighter<'a> { text: &'a str }`
2. [ ] Method `find_all(&self, word: &str) -> Vec<&'a str>` returning the lines that contain the word
3. [ ] Method `first_sentence(&self) -> &'a str`
4. [ ] Print matching lines with the word in `[brackets]` (this one may create new Strings)
5. [ ] Write a comment above each lifetime explaining it

### Expected output (roughly)

```text
Search: rust
[rust] is fast
I like [rust] a lot
```

### Bonus

Function `longest_line<'a>(text: &'a str) -> &'a str`.

### Checklist

- [ ] I can explain what `'a` means in one sentence
- [ ] My struct holds a reference
- [ ] I fixed at least one lifetime error myself

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #32](https://github.com/yvanted17-byte/Rust-days/issues/32). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 20](../20_Day_Traits/20_traits.md) | [Overview](../README.md) | [Day 22 >>](../22_Day_Testing/22_testing.md)
