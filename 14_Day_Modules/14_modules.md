# 30 Days Of Rust: Day 14 - Modules

[<< Day 13](../13_Day_Option_and_if_let/13_option_and_if_let.md) | [Overview](../README.md) | [Day 15 >>](../15_Day_Vectors/15_vectors.md)

- [Why modules?](#why-modules)
- [Binary and library crates](#binary-and-library-crates)
- [Defining modules](#defining-modules)
- [Private by default](#private-by-default)
- [Paths](#paths)
- [use](#use)
- [Modules in separate files](#modules-in-separate-files)
- [External crates](#external-crates)
- [Read more](#read-more)
- [Exercises: Day 14](#exercises-day-14)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: calculator-modules](#project-calculator-modules)
  - [Steps](#steps)
  - [Expected folder structure](#expected-folder-structure)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Why modules?

So far every program lived in one `main.rs`. That stops being fun after a few hundred lines. Rust has a *module system* to split code into parts, decide what's visible from outside, and give everything a clear path.

The vocabulary:

| Word | Meaning |
|---|---|
| **Package** | what `cargo new` creates: a `Cargo.toml` and one or more crates |
| **Crate** | one compiled unit: a program (binary crate) or a library (library crate) |
| **Module** | a named group of code inside a crate (`mod`) |
| **Path** | the way to name an item, like `std::io::stdin` |

## Binary and library crates

A package can contain:

- `src/main.rs`: a **binary crate**, a program with a `main` function
- `src/lib.rs`: a **library crate**, code that other code can use

Both at once is very common: the logic goes into `lib.rs`, and `main.rs` only handles input and output. This makes the logic easy to test and reuse. The library's name is the package name, with `-` turned into `_`.

## Defining modules

A module is created with `mod`:

```rust
mod kitchen {
    pub fn cook() {
        println!("cooking");
        prepare(); // private functions can be used inside the same module
    }

    fn prepare() {
        println!("preparing");
    }
}

fn main() {
    kitchen::cook();
    // kitchen::prepare(); // error: function `prepare` is private
}
```

## Private by default

Everything in a module is **private** unless marked with `pub`. Private items can only be used inside their module (and its child modules). This lets me hide helper functions and only show what others should use.

For structs, each field is private by default, even if the struct itself is `pub`:

```rust
mod shop {
    pub struct Product {
        pub name: String, // visible from outside
        price_cents: u32, // private
    }

    impl Product {
        pub fn new(name: &str, price_cents: u32) -> Product {
            Product { name: String::from(name), price_cents }
        }

        pub fn price(&self) -> f64 {
            self.price_cents as f64 / 100.0
        }
    }
}

fn main() {
    let p = shop::Product::new("Coffee", 349);
    println!("{} costs {:.2}", p.name, p.price());
    // println!("{}", p.price_cents); // error: field `price_cents` is private
}
```

Because `price_cents` is private, the only way to create a `Product` from outside is `Product::new`. For enums it's the other way round: if the enum is `pub`, all its variants are public.

## Paths

Items are named with paths, separated by `::`:

- `crate::` starts at the root of the current crate (an *absolute* path)
- `super::` goes one module up (like `..` for folders)
- `self::` is the current module

```rust
mod outer {
    pub fn helper() -> u32 {
        42
    }

    pub mod inner {
        pub fn call_parent() -> u32 {
            super::helper() // one level up
        }

        pub fn call_from_root() -> u32 {
            crate::outer::helper() // from the top
        }
    }
}

fn main() {
    println!("{}", outer::inner::call_parent());
    println!("{}", outer::inner::call_from_root());
}
```

## use

Writing long paths gets tiring. `use` creates a shortcut:

```rust
use std::collections::HashMap;
use std::io::{self, Write}; // several items from the same module

fn main() {
    let mut map = HashMap::new();
    map.insert("a", 1);
    print!("{:?} ", map);
    io::stdout().flush().unwrap();
    println!();
}
```

Habits most Rust code follows:

- for functions, `use` the parent module and call `module::function()`, so it's clear where the function comes from
- for structs and enums, `use` the type itself (`use std::collections::HashMap;`)
- `as` gives a different name: `use std::io::Result as IoResult;`

## Modules in separate files

Modules really help when each one is its own file. If `src/lib.rs` contains:

```text
pub mod operations;
pub mod parser;
```

then Rust looks for the code of those modules in `src/operations.rs` and `src/parser.rs`. Note the `;` instead of a `{ }` block. Each module file is written like normal Rust code, without another `mod` around it.

A project might look like this:

```text
src/
├── lib.rs          // pub mod operations; pub mod parser;
├── main.rs         // uses the library
├── operations.rs   // the calculating code
└── parser.rs       // turning text into operations
```

And `main.rs` uses the library through the crate's name. For a package called `calculator-modules`:

```text
use calculator_modules::parser;
use calculator_modules::operations;
```

## External crates

On Day 02 I added `rand` with `cargo add rand`. External crates are used just like my own modules, with their name as the start of the path: `use rand::RngExt;`. The standard library `std` is a crate too, it's just always there.

## Read more

- [Ch. 7 Managing Growing Projects with Packages, Crates, and Modules](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)

## Exercises: Day 14

### Exercises: Level 1

1. Create a module `math` with `pub fn add` and `pub fn sub` and call them from `main`.
2. Add a private function to `math` and try to call it from `main`. Read the error.
3. Write `use math::add;` and call `add` directly. Is it still clear where `add` comes from?
4. Create a nested module `math::geometry` with a function `circle_area`.

### Exercises: Level 2

1. Move the `math` module into its own file `src/math.rs`.
2. Create a `pub struct` with one public and one private field and a `new` function. Try to create it directly from `main`.
3. Use `super::` inside `math::geometry` to call a function from `math`.

### Exercises: Level 3

1. Create a package with both `src/lib.rs` and `src/main.rs`. Put a function in the library and call it from `main` using the package name.
2. Make a folder module: `src/shapes/mod.rs` with `pub mod circle;` and `src/shapes/circle.rs`. (A newer style is `src/shapes.rs` plus `src/shapes/circle.rs`. Try both.)

## Project: `calculator-modules`

Take the Day 12 calculator and split it into modules and files.

Everything goes in [`calculator-modules/`](calculator-modules/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](calculator-modules/Cargo.toml)
- [`src/main.rs`](calculator-modules/src/main.rs)
- [`src/lib.rs`](calculator-modules/src/lib.rs)
- [`src/operations.rs`](calculator-modules/src/operations.rs)
- [`src/parser.rs`](calculator-modules/src/parser.rs)

### Steps

1. [ ] Put `pub mod operations; pub mod parser;` in `src/lib.rs`
2. [ ] `src/operations.rs`: enum Operation + calculate
3. [ ] `src/parser.rs`: `pub fn parse(line: &str) -> Option<Operation>`
4. [ ] `src/main.rs`: only the input loop, using `use calculator_modules::...`
5. [ ] Everything that main does not need stays private

### Expected folder structure

```text
src/
├── lib.rs
├── main.rs
├── operations.rs
└── parser.rs
```

### Bonus

Add a nested module `operations::advanced` with Pow and Sqrt.

### Checklist

- [ ] main.rs is under 30 lines
- [ ] I can explain `pub` vs private
- [ ] I know the difference between `crate::` and `super::`

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #25](https://github.com/yvanted17-byte/Rust-days/issues/25). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 13](../13_Day_Option_and_if_let/13_option_and_if_let.md) | [Overview](../README.md) | [Day 15 >>](../15_Day_Vectors/15_vectors.md)
