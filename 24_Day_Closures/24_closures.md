# 30 Days Of Rust: Day 24 - Closures

[<< Day 23](../23_Day_Minigrep/23_minigrep.md) | [Overview](../README.md) | [Day 25 >>](../25_Day_Iterators/25_iterators.md)

- [Closures](#closures)
- [Capturing the environment](#capturing-the-environment)
- [Fn, FnMut and FnOnce](#fn-fnmut-and-fnonce)
- [Closures in the standard library](#closures-in-the-standard-library)
- [Sorting structs with closures](#sorting-structs-with-closures)
- [Storing closures](#storing-closures)
- [Returning closures](#returning-closures)
- [Read more](#read-more)
- [Exercises: Day 24](#exercises-day-24)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: price-rules](#project-price-rules)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Closures

A closure is a small function without a name that can be stored in a variable or passed to another function. I've already used a few: `|x| x > 2` in `retain`, `|err| { ... }` in `unwrap_or_else`.

```rust
fn main() {
    let add_one = |x: i32| x + 1;
    let square = |x| x * x; // types can usually be left out
    println!("{} {}", add_one(5), square(4));
}
```

The parameters go between `| |`, then comes the body. For more than one expression, use braces:

```rust
fn main() {
    let describe = |n: i32| {
        let kind = if n % 2 == 0 { "even" } else { "odd" };
        format!("{n} is {kind}")
    };
    println!("{}", describe(7));
}
```

Compared to a normal function:

```text
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

All four do the same. The compiler figures out the types of closures from how they're used. Once used with one type, a closure stays with that type.

## Capturing the environment

The big difference to functions: closures can use variables from the place where they are created.

```rust
fn main() {
    let discount = 0.2;
    let apply_discount = |price: f64| price * (1.0 - discount); // uses `discount`

    println!("{:.2}", apply_discount(50.0)); // 40.00
}
```

A normal `fn` inside `main` can't see `discount`. A closure can.

There are three ways a closure can capture a variable, and the compiler picks the lightest one that works:

```rust
fn main() {
    // 1. borrow (only reads)
    let list = vec![1, 2, 3];
    let print_list = || println!("{:?}", list);
    print_list();
    println!("still usable: {:?}", list);

    // 2. borrow mutably (changes it)
    let mut counter = 0;
    let mut increment = || counter += 1;
    increment();
    increment();
    println!("counter: {counter}");

    // 3. take ownership with `move`
    let name = String::from("Lea");
    let greet = move || println!("Hi {name}");
    greet();
    // println!("{name}"); // error: name was moved into the closure
}
```

`move` is needed when the closure must outlive the current scope, for example when it's sent to another thread (Day 27).

## Fn, FnMut and FnOnce

Every closure implements one or more of three traits, depending on what it does with captured values:

| Trait | The closure... | Can be called |
|---|---|---|
| `Fn` | only reads captured values | many times |
| `FnMut` | changes captured values | many times (needs `mut`) |
| `FnOnce` | moves a captured value out | only once |

These traits are used to accept closures as parameters:

```rust
fn apply_twice<F: Fn(i32) -> i32>(f: F, value: i32) -> i32 {
    f(f(value))
}

fn main() {
    let double = |x| x * 2;
    let offset = 10;
    let add_offset = |x| x + offset;

    println!("{}", apply_twice(double, 3));     // 12
    println!("{}", apply_twice(add_offset, 1)); // 21
}
```

`F: Fn(i32) -> i32` reads as: `F` is any closure that takes an `i32` and returns an `i32`. Normal functions can be passed too: `apply_twice(some_fn, 3)`.

## Closures in the standard library

Many methods take closures. Some I'll use often:

```rust
fn main() {
    let maybe_name: Option<&str> = None;
    let name = maybe_name.unwrap_or_else(|| "guest"); // only runs when needed
    println!("{name}");

    let mut words = vec!["banana", "kiwi", "apple", "fig"];
    words.sort_by_key(|w| w.len()); // sort by length
    println!("{:?}", words);

    words.sort_by(|a, b| b.cmp(a)); // sort backwards
    println!("{:?}", words);

    words.retain(|w| w.len() > 3);
    println!("{:?}", words);
}
```

## Sorting structs with closures

This is where closures really help:

```rust
#[derive(Debug)]
struct Product {
    name: String,
    price: f64,
    stock: u32,
}

fn main() {
    let mut products = vec![
        Product { name: String::from("Mouse"), price: 19.99, stock: 12 },
        Product { name: String::from("Laptop"), price: 899.0, stock: 3 },
        Product { name: String::from("Cable"), price: 4.5, stock: 40 },
    ];

    products.sort_by(|a, b| a.price.partial_cmp(&b.price).unwrap());
    println!("cheapest first: {:?}", products.iter().map(|p| &p.name).collect::<Vec<_>>());

    products.sort_by_key(|p| std::cmp::Reverse(p.stock));
    println!("most stock first: {}", products[0].name);
}
```

- Floats can't use `sort_by_key` or `cmp`, so `partial_cmp` is used with `sort_by`.
- `std::cmp::Reverse` flips the order.

## Storing closures

Closures can be stored in structs or vectors. Because every closure has its own unique type, a list of different closures needs `Box<dyn Fn(...)>`:

```rust
fn main() {
    let rules: Vec<(&str, Box<dyn Fn(f64) -> f64>)> = vec![
        ("10% off", Box::new(|p| p * 0.9)),
        ("minus 5 EUR", Box::new(|p| (p - 5.0).max(0.0))),
        ("double", Box::new(|p| p * 2.0)),
    ];

    let price = 40.0;
    for (name, rule) in &rules {
        println!("{name}: {:.2}", rule(price));
    }
}
```

Same idea as `Box<dyn Shape>` on Day 20, just with the `Fn` trait.

## Returning closures

```rust
fn make_multiplier(factor: i32) -> impl Fn(i32) -> i32 {
    move |x| x * factor
}

fn main() {
    let triple = make_multiplier(3);
    println!("{}", triple(7)); // 21
}
```

`move` is needed because `factor` would be dropped when `make_multiplier` ends. With `move`, the closure takes its own copy.

## Read more

- [Ch. 13.1 Closures](https://doc.rust-lang.org/book/ch13-01-closures.html)

## Exercises: Day 24

### Exercises: Level 1

1. Write a closure that adds two numbers and call it.
2. Write a closure that uses a variable from outside (a tax rate) to calculate a price with tax.
3. Sort a vector of words by length with `sort_by_key`.
4. Use `retain` with a closure to keep only numbers bigger than 10.

### Exercises: Level 2

1. Write `fn apply<F: Fn(i32) -> i32>(f: F, v: i32) -> i32` and call it with three different closures.
2. Write a closure that counts how often it was called (it needs `FnMut`).
3. Sort a vector of `(name, age)` tuples by age, then by name.
4. Write `fn make_adder(n: i32) -> impl Fn(i32) -> i32`.

### Exercises: Level 3

1. Create a `Vec<Box<dyn Fn(i32) -> bool>>` of filters (even, positive, below 100) and print which filters each number from a list passes.
2. Remove `move` from `make_multiplier` and read the error. Explain it in your own words.

## Project: `price-rules`

A small shop calculator where discount rules are closures. Rules can be combined and applied to a list of products.

Everything goes in [`price-rules/`](price-rules/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](price-rules/Cargo.toml)
- [`src/main.rs`](price-rules/src/main.rs)

### Steps

1. [ ] `struct Product { name: String, price: f64, category: String }` and a `Vec` with at least 6 products
2. [ ] Store discount rules as `Vec<(String, Box<dyn Fn(&Product) -> f64>)>`: each rule gets a product and returns a new price
3. [ ] At least 3 rules: a percentage off, a fixed amount off for one category, and "buy for more than 100, get 15% off"
4. [ ] `fn make_percent_off(percent: f64) -> impl Fn(&Product) -> f64` that creates a rule
5. [ ] For each product, apply every rule and print the best price and which rule gave it
6. [ ] Sort the products by their best price with `sort_by` and print the list

### Expected output (roughly)

```text
Laptop      899.00 -> 764.15  (over 100: 15% off)
Mouse        19.99 ->  14.99  (5 EUR off electronics)
Notebook      3.50 ->   3.15  (10% off)
...
Cheapest first: Notebook, Pen, Mouse, ...
```

### Bonus

Let the user turn rules on and off by typing their number, and recalculate the prices each time.

### Checklist

- [ ] I stored closures in a `Vec` with `Box<dyn Fn>`
- [ ] I wrote a function that returns a closure with `move`
- [ ] I can explain the difference between `Fn`, `FnMut` and `FnOnce`

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #35](https://github.com/yvanted17-byte/Rust-days/issues/35). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 23](../23_Day_Minigrep/23_minigrep.md) | [Overview](../README.md) | [Day 25 >>](../25_Day_Iterators/25_iterators.md)
