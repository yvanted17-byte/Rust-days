# 30 Days Of Rust: Day 19 - Generics

[<< Day 18](../18_Day_Error_handling/18_error_handling.md) | [Overview](../README.md) | [Day 20 >>](../20_Day_Traits/20_traits.md)

- [The problem: duplicated code](#the-problem-duplicated-code)
- [Generic functions](#generic-functions)
- [Generic structs](#generic-structs)
- [Generic enums](#generic-enums)
- [Methods on generic types](#methods-on-generic-types)
- [Methods with bounds](#methods-with-bounds)
- [A generic container](#a-generic-container)
- [Are generics slow?](#are-generics-slow)
- [Read more](#read-more)
- [Exercises: Day 19](#exercises-day-19)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: generic-tools](#project-generic-tools)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## The problem: duplicated code

Here are two functions that find the largest value in a list:

```rust
fn largest_i32(list: &[i32]) -> &i32 {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}

fn largest_char(list: &[char]) -> &char {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}

fn main() {
    println!("{}", largest_i32(&[34, 50, 25, 100, 65]));
    println!("{}", largest_char(&['y', 'm', 'a', 'q']));
}
```

The bodies are exactly the same, only the types differ. **Generics** let me write the code once for many types.

## Generic functions

A generic function has a type parameter in angle brackets, usually called `T`:

```rust
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}

fn main() {
    println!("{}", largest(&[34, 50, 25, 100, 65]));
    println!("{}", largest(&['y', 'm', 'a', 'q']));
    println!("{}", largest(&[1.5, 0.2, 3.7]));
}
```

- `<T>` after the name says: this function works for some type `T`.
- `list: &[T]` is a slice of `T`, and the function returns a `&T`.
- `T: PartialOrd` is a **trait bound**: `T` can be any type that can be compared with `>`. Without it, the compiler refuses, because not every type can be compared. Traits are tomorrow's topic, for now: a bound says what a type must be able to do.

## Generic structs

Structs can be generic too:

```rust
#[derive(Debug)]
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let integer = Point { x: 5, y: 10 };
    let float = Point { x: 1.0, y: 4.0 };
    println!("{:?} {:?}", integer, float);
    // let mixed = Point { x: 5, y: 4.0 }; // error: x and y must have the same type T
}
```

For different types, use two type parameters:

```rust
#[derive(Debug)]
struct Pair<A, B> {
    first: A,
    second: B,
}

fn main() {
    let p = Pair { first: "age", second: 23 };
    println!("{:?}", p);
}
```

## Generic enums

I've been using generic enums for days already:

```text
enum Option<T> { Some(T), None }
enum Result<T, E> { Ok(T), Err(E) }
```

`Option<i32>`, `Option<String>` and `Option<Student>` are all the same enum with a different `T`. Same for `Vec<T>` and `HashMap<K, V>`, which are generic structs.

## Methods on generic types

```rust
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }
}

// methods only for one specific type
impl Point<f64> {
    fn distance_from_origin(&self) -> f64 {
        (self.x * self.x + self.y * self.y).sqrt()
    }
}

fn main() {
    let p = Point { x: 3.0, y: 4.0 };
    println!("x = {}, distance = {}", p.x(), p.distance_from_origin());

    let q = Point { x: 1, y: 2 };
    println!("x = {}", q.x());
    // q.distance_from_origin(); // error: only exists for Point<f64>
}
```

- `impl<T> Point<T>` adds methods for every `Point<T>`.
- `impl Point<f64>` adds methods only for points with `f64` values.

## Methods with bounds

Some methods only make sense when `T` can do certain things:

```rust
use std::fmt::Display;

struct Pair<T> {
    a: T,
    b: T,
}

impl<T: PartialOrd + Display> Pair<T> {
    fn print_larger(&self) {
        if self.a >= self.b {
            println!("The larger one is {}", self.a);
        } else {
            println!("The larger one is {}", self.b);
        }
    }
}

fn main() {
    Pair { a: 3, b: 9 }.print_larger();
    Pair { a: "pear", b: "apple" }.print_larger();
}
```

`T: PartialOrd + Display` means `T` must be comparable **and** printable with `{}`.

## A generic container

Generics shine for containers that hold "anything":

```rust
#[derive(Debug)]
struct Inventory<T> {
    items: Vec<T>,
}

impl<T: std::fmt::Debug> Inventory<T> {
    fn new() -> Self {
        Inventory { items: Vec::new() }
    }

    fn add(&mut self, item: T) {
        self.items.push(item);
    }

    fn count(&self) -> usize {
        self.items.len()
    }
}

fn main() {
    let mut tools = Inventory::new();
    tools.add("hammer");
    tools.add("saw");

    let mut numbers: Inventory<u32> = Inventory::new();
    numbers.add(7);

    println!("{} tools: {:?}", tools.count(), tools);
    println!("{} numbers", numbers.count());
}
```

## Are generics slow?

No. The compiler creates a separate copy of the code for each type that's actually used (this is called *monomorphization*). `largest::<i32>` and `largest::<char>` become two normal functions. So generic code runs exactly as fast as code written by hand for each type.

## Read more

- [Ch. 10.1 Generic Data Types](https://doc.rust-lang.org/book/ch10-01-syntax.html)

## Exercises: Day 19

### Exercises: Level 1

1. Write the generic `largest` function and use it with `i32`, `f64` and `char`.
2. Create a generic `struct Wrapper<T> { value: T }` and make one with a number and one with a `String`.
3. Try to create a `Point { x: 5, y: 4.0 }` with only one type parameter and read the error.
4. Add a method `fn value(&self) -> &T` to `Wrapper<T>`.

### Exercises: Level 2

1. Write `fn smallest<T: PartialOrd>(list: &[T]) -> &T`.
2. Write `fn print_all<T: std::fmt::Display>(items: &[T])` that prints each item on its own line.
3. Add a method that only exists for `Wrapper<String>`, like `fn shout(&self) -> String`.
4. Write a generic `fn swap<A, B>(pair: (A, B)) -> (B, A)`.

### Exercises: Level 3

1. Write `fn contains<T: PartialEq>(list: &[T], target: &T) -> bool`.
2. Remove the `PartialOrd` bound from `largest` and read the compiler error. What does it suggest?

## Project: `generic-tools`

A small toolbox of generic functions and one generic container, each tested with at least two different types.

Everything goes in [`generic-tools/`](generic-tools/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](generic-tools/Cargo.toml)
- [`src/main.rs`](generic-tools/src/main.rs)

### Steps

1. [ ] `fn largest<T: PartialOrd>(list: &[T]) -> Option<&T>` that returns `None` for an empty list
2. [ ] `fn count_matches<T: PartialEq>(list: &[T], target: &T) -> usize`
3. [ ] `struct Pair<T> { a: T, b: T }` with a method `swap(self) -> Pair<T>` for every `T`, and `larger(&self) -> &T` only when `T: PartialOrd`
4. [ ] A generic `struct Bag<T> { items: Vec<T> }` with `new`, `add`, `len` and `take_last(&mut self) -> Option<T>`
5. [ ] In `main`, use every function and type with at least two different types (numbers and text)

### Expected output (roughly)

```text
largest of [3, 9, 2]: Some(9)
largest of ["kiwi", "apple"]: Some("kiwi")
largest of []: None
"a" appears 2 times
Pair(1, 5) swapped: Pair(5, 1), larger: 5
Bag has 3 items, took: Some("pen")
```

### Bonus

Add `fn average<T: Into<f64> + Copy>(list: &[T]) -> f64` and use it with `u8`, `i32` and `f32` values.

### Checklist

- [ ] Every generic function was used with two different types
- [ ] I wrote a trait bound with `+`
- [ ] I can explain why generics don't make the program slower

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #30](https://github.com/yvanted17-byte/Rust-days/issues/30). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 18](../18_Day_Error_handling/18_error_handling.md) | [Overview](../README.md) | [Day 20 >>](../20_Day_Traits/20_traits.md)
