# Day 12 – Generics and Traits

[⬅ Previous day](../day11-error-handling/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day13-lifetimes/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 10.1 Generic Data Types](https://doc.rust-lang.org/book/ch10-01-syntax.html)
- [Ch. 10.2 Traits](https://doc.rust-lang.org/book/ch10-02-traits.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Write generic functions and structs
- Define and implement traits
- Use trait bounds (`T: Display`)

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `Generic` | `fn largest<T: PartialOrd>(list: &[T]) -> &T` |
| `Trait` | shared behaviour, like an interface |
| `Default method` | a trait method with a body |
| `impl Trait` | `fn notify(item: &impl Summary)` |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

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

**What happens here:**

- A `trait` describes **what a type can do** (like an interface in Java).
- `impl Shape for Circle` – Circle promises to have these methods.
- `<T: PartialOrd>` – generic: works for any type T that can be compared with `>`.
- `Box<dyn Shape>` – lets you store *different* types that all implement `Shape` in one list.

## ✍️ 4. Quick practice (warm-up)

- [ ] `largest` function for i32 and char
- [ ] `Point<T>` struct

## 🛠 5. Mini project: `shapes`

**Goal:** A geometry program built on a trait.

Create it inside this folder: `day12-generics-traits/shapes/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `shapes/` and run `cargo run` when you have written code.

- [`Cargo.toml`](shapes/Cargo.toml)
- [`src/main.rs`](shapes/src/main.rs)

### Requirements (do them in this order)

1. [ ] `trait Shape { fn area(&self) -> f64; fn perimeter(&self) -> f64; fn name(&self) -> String { String::from("shape") } }`
2. [ ] Implement it for `Circle`, `Rectangle`, `Triangle`
3. [ ] Store them in `Vec<Box<dyn Shape>>`
4. [ ] Print a table of name, area, perimeter
5. [ ] Generic function `fn biggest<'a>(shapes: &'a [Box<dyn Shape>]) -> &'a dyn Shape`

### Example of how it should look

```text
Circle     area  78.54  perimeter 31.42
Rectangle  area  12.00  perimeter 14.00
Biggest: Circle
```

### ⭐ Bonus (only if you have time)

Generic `struct Pair<T> { a: T, b: T }` with method `larger()` only when `T: PartialOrd`.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I wrote a trait with a default method
- [ ] I used `dyn Trait`
- [ ] I used a trait bound
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 12 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day11-error-handling/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day13-lifetimes/README.md)
