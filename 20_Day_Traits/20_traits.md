# 30 Days Of Rust: Day 20 - Traits

[<< Day 19](../19_Day_Generics/19_generics.md) | [Overview](../README.md) | [Day 21 >>](../21_Day_Lifetimes/21_lifetimes.md)

- [Traits](#traits)
- [Implementing a trait](#implementing-a-trait)
- [Default methods](#default-methods)
- [Traits as parameters](#traits-as-parameters)
- [Returning a trait](#returning-a-trait)
- [Different types in one list: dyn Trait](#different-types-in-one-list-dyn-trait)
- [Traits from the standard library](#traits-from-the-standard-library)
- [Read more](#read-more)
- [Exercises: Day 20](#exercises-day-20)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: shapes](#project-shapes)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Traits

A trait describes **behaviour** that types can share: a list of methods a type promises to have. Other languages call this an *interface*.

```rust
trait Summary {
    fn summarize(&self) -> String;
}
```

This says: every type that implements `Summary` has a method `summarize` that returns a `String`. The trait doesn't say *how*. Each type decides that itself.

## Implementing a trait

```rust
trait Summary {
    fn summarize(&self) -> String;
}

struct Article {
    title: String,
    author: String,
}

struct Tweet {
    username: String,
    content: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{}, by {}", self.title, self.author)
    }
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("@{}: {}", self.username, self.content)
    }
}

fn main() {
    let a = Article { title: String::from("Rust 2.0?"), author: String::from("Lea") };
    let t = Tweet { username: String::from("rustlang"), content: String::from("New release!") };
    println!("{}", a.summarize());
    println!("{}", t.summarize());
}
```

`impl Summary for Article` reads as "implement the trait `Summary` for the type `Article`". If a method is missing, the code doesn't compile.

## Default methods

A trait can give a method a default body. Types can use it or write their own:

```rust
trait Summary {
    fn author(&self) -> String;

    fn summarize(&self) -> String {
        format!("(Read more from {}...)", self.author())
    }
}

struct Tweet {
    username: String,
}

impl Summary for Tweet {
    fn author(&self) -> String {
        format!("@{}", self.username)
    }
    // summarize is not written here, so the default is used
}

fn main() {
    let t = Tweet { username: String::from("rustlang") };
    println!("{}", t.summarize());
}
```

Default methods can call other methods of the trait, even ones without a default.

## Traits as parameters

Now functions can accept "anything that implements `Summary`":

```rust
trait Summary {
    fn summarize(&self) -> String;
}

struct Note(String);

impl Summary for Note {
    fn summarize(&self) -> String {
        self.0.clone()
    }
}

// short form
fn notify(item: &impl Summary) {
    println!("Breaking news! {}", item.summarize());
}

// long form with a trait bound, same meaning
fn notify_again<T: Summary>(item: &T) {
    println!("Again: {}", item.summarize());
}

fn main() {
    let n = Note(String::from("traits are great"));
    notify(&n);
    notify_again(&n);
}
```

This connects to yesterday: a trait bound like `T: PartialOrd` is exactly this. `PartialOrd` is a trait from the standard library.

With several bounds, a `where` clause keeps the signature readable:

```text
fn some_function<T, U>(t: &T, u: &U) -> i32
where
    T: Display + Clone,
    U: Clone + Debug,
{ ... }
```

## Returning a trait

`impl Trait` also works as a return type: "this returns some type that implements the trait":

```rust
trait Summary {
    fn summarize(&self) -> String;
}

struct Tweet {
    content: String,
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        self.content.clone()
    }
}

fn make_summary() -> impl Summary {
    Tweet { content: String::from("hello") }
}

fn main() {
    println!("{}", make_summary().summarize());
}
```

## Different types in one list: dyn Trait

A `Vec` can only hold one type. What if I want circles AND rectangles in one list? I use **trait objects**: `Box<dyn Trait>`.

```rust
trait Shape {
    fn area(&self) -> f64;
    fn name(&self) -> String {
        String::from("shape")
    }
}

struct Circle {
    radius: f64,
}

struct Square {
    side: f64,
}

impl Shape for Circle {
    fn area(&self) -> f64 {
        std::f64::consts::PI * self.radius * self.radius
    }
    fn name(&self) -> String {
        String::from("circle")
    }
}

impl Shape for Square {
    fn area(&self) -> f64 {
        self.side * self.side
    }
}

fn main() {
    let shapes: Vec<Box<dyn Shape>> = vec![
        Box::new(Circle { radius: 1.0 }),
        Box::new(Square { side: 2.0 }),
    ];

    for s in &shapes {
        println!("{} with area {:.2}", s.name(), s.area());
    }
}
```

- `Box::new(...)` puts the value on the heap (more on Day 26). All boxes have the same size, so they fit into one `Vec`.
- `dyn Shape` means "some type that implements `Shape`, decided at runtime".
- Generics (`impl Trait`, `T: Trait`) are decided at compile time and are a bit faster. `dyn Trait` is more flexible. Use generics by default and `dyn` when different types must live together.

## Traits from the standard library

Many things I've used are traits:

| Trait | What it gives | How to get it |
|---|---|---|
| `Debug` | printing with `{:?}` | `#[derive(Debug)]` |
| `Clone` | `.clone()` | `#[derive(Clone)]` |
| `Copy` | copy instead of move | `#[derive(Clone, Copy)]` (only for simple types) |
| `PartialEq` | `==` and `!=` | `#[derive(PartialEq)]` |
| `PartialOrd` | `<`, `>` | `#[derive(PartialOrd)]` |
| `Default` | `Type::default()` | `#[derive(Default)]` |
| `Display` | printing with `{}` | write `impl fmt::Display` by hand |

`derive` asks the compiler to write the implementation. `Display` can't be derived, because only I know how my type should look to users:

```rust
use std::fmt;

struct Money {
    cents: u64,
}

impl fmt::Display for Money {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{}.{:02} EUR", self.cents / 100, self.cents % 100)
    }
}

fn main() {
    let price = Money { cents: 1999 };
    println!("Price: {price}"); // Price: 19.99 EUR
}
```

## Read more

- [Ch. 10.2 Defining Shared Behavior with Traits](https://doc.rust-lang.org/book/ch10-02-traits.html)
- [Ch. 18.2 Using Trait Objects to Abstract over Shared Behavior](https://doc.rust-lang.org/book/ch18-02-trait-objects.html)

## Exercises: Day 20

### Exercises: Level 1

1. Create a trait `Speak` with `fn speak(&self) -> String` and implement it for `Dog` and `Cat`.
2. Add a default method `fn speak_twice(&self) -> String` that uses `speak`.
3. Write `fn introduce(animal: &impl Speak)`.
4. Derive `Debug`, `Clone` and `PartialEq` for a struct and use all three.

### Exercises: Level 2

1. Put a `Dog` and a `Cat` into a `Vec<Box<dyn Speak>>` and let every animal speak in a loop.
2. Implement `Display` for a `struct Point { x: i32, y: i32 }` so it prints as `(3, 4)`.
3. Write a trait `Area` and a generic function `fn total_area<T: Area>(items: &[T]) -> f64`.

### Exercises: Level 3

1. Implement `Display` for an enum `Suit { Hearts, Spades, Diamonds, Clubs }` so it prints the symbols ♥ ♠ ♦ ♣.
2. Explain in your own words when you would choose `impl Trait` and when `Box<dyn Trait>`.

## Project: `shapes`

A small geometry program where every shape implements the same trait.

Everything goes in [`shapes/`](shapes/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](shapes/Cargo.toml)
- [`src/main.rs`](shapes/src/main.rs)

### Steps

1. [ ] `trait Shape { fn area(&self) -> f64; fn perimeter(&self) -> f64; fn name(&self) -> String { String::from("shape") } }`
2. [ ] Implement it for `Circle`, `Rectangle`, `Triangle`
3. [ ] Store them in `Vec<Box<dyn Shape>>`
4. [ ] Print a table of name, area, perimeter
5. [ ] Function `fn biggest(shapes: &[Box<dyn Shape>]) -> &dyn Shape` that returns the shape with the largest area

### Expected output (roughly)

```text
Circle     area  78.54  perimeter 31.42
Rectangle  area  12.00  perimeter 14.00
Biggest: Circle
```

### Bonus

Generic `struct Pair<T> { a: T, b: T }` with method `larger()` only when `T: PartialOrd`.

### Checklist

- [ ] I wrote a trait with a default method
- [ ] I used `dyn Trait`
- [ ] I used a trait bound

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #31](https://github.com/yvanted17-byte/Rust-days/issues/31). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 19](../19_Day_Generics/19_generics.md) | [Overview](../README.md) | [Day 21 >>](../21_Day_Lifetimes/21_lifetimes.md)
