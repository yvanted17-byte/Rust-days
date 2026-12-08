# Day 12 - Generics and Traits

[← Day 11](../day11-error-handling/README.md) | [Overview](../README.md) | [Day 13 →](../day13-lifetimes/README.md)

**Time:** about 3 hours

## Reading

- [Ch. 10.1 Generic Data Types](https://doc.rust-lang.org/book/ch10-01-syntax.html)
- [Ch. 10.2 Traits](https://doc.rust-lang.org/book/ch10-02-traits.html)

## Goals

- Write generic functions and structs
- Define and implement traits
- Use trait bounds (`T: Display`)

## Key ideas

| Concept | Meaning |
|---|---|
| Generic | `fn largest<T: PartialOrd>(list: &[T]) -> &T` |
| Trait | shared behaviour, like an interface |
| Default method | a trait method with a body |
| `impl Trait` | `fn notify(item: &impl Summary)` |

## Example

```rust
trait Shape {
    fn area(&self) -> f64;
    fn name(&self) -> String { String::from("shape") }   // default
}

struct Circle { r: f64 }

impl Shape for Circle {
    fn area(&self) -> f64 { 3.14159 * self.r * self.r }
    fn name(&self) -> String { String::from("Circle") }
}

fn largest<T: PartialOrd>(list: &[T]) -> &T {   // generic
    let mut big = &list[0];
    for item in list { if item > big { big = item; } }
    big
}

fn main() {
    let shapes: Vec<Box<dyn Shape>> = vec![Box::new(Circle { r: 2.0 })];
    for s in &shapes { println!("{} {:.2}", s.name(), s.area()); }
    println!("{}", largest(&[3, 9, 4]));
}
```

- A `trait` describes what a type can do (like an interface in Java).
- `impl Shape for Circle`: Circle promises to have these methods.
- `<T: PartialOrd>` makes the function generic. It works for any type T that can be compared with `>`.
- `Box<dyn Shape>`: lets you store *different* types that all implement `Shape` in one list.

## Warm-up

- [ ] `largest` function for i32 and char
- [ ] `Point<T>` struct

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

## Checklist

- [ ] I wrote a trait with a default method
- [ ] I used `dyn Trait`
- [ ] I used a trait bound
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

[← Day 11](../day11-error-handling/README.md) | [Overview](../README.md) | [Day 13 →](../day13-lifetimes/README.md)
