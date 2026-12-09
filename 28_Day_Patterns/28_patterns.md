# 30 Days Of Rust: Day 28 - Patterns

[<< Day 27](../27_Day_Concurrency/27_concurrency.md) | [Overview](../README.md) | [Day 29 >>](../29_Day_Cargo_and_crates/29_cargo_and_crates.md)

- [Patterns everywhere](#patterns-everywhere)
- [Where patterns appear](#where-patterns-appear)
- [Refutable and irrefutable](#refutable-and-irrefutable)
- [Literals, ranges and alternatives](#literals-ranges-and-alternatives)
- [Destructuring](#destructuring)
- [Ignoring values](#ignoring-values)
- [Slice patterns](#slice-patterns)
- [Match guards](#match-guards)
- [@ bindings](#-bindings)
- [let else for clean input handling](#let-else-for-clean-input-handling)
- [Read more](#read-more)
- [Exercises: Day 28](#exercises-day-28)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: command-shell](#project-command-shell)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Patterns everywhere

A pattern describes the *shape* of a value. I've used patterns since Day 02 in `match`, but they show up in many more places. Today is a tour of everything patterns can do, so I can read and write Rust code that uses them.

## Where patterns appear

```rust
fn print_point(&(x, y): &(i32, i32)) {          // 5. function parameters
    println!("({x}, {y})");
}

fn main() {
    let (a, b) = (1, 2);                         // 1. let
    println!("{a} {b}");

    match a {                                    // 2. match arms
        1 => println!("one"),
        _ => println!("something else"),
    }

    if let Some(n) = Some(5) {                   // 3. if let / while let / let else
        println!("got {n}");
    }

    for (i, c) in "hey".chars().enumerate() {    // 4. for loops
        println!("{i}: {c}");
    }

    print_point(&(3, 4));
}
```

## Refutable and irrefutable

- An **irrefutable** pattern always matches, like `let (a, b) = (1, 2);` or `let x = 5;`.
- A **refutable** pattern might not match, like `Some(n)` (the value could be `None`).

`let` and function parameters need irrefutable patterns. `if let`, `while let`, `let else` and `match` arms are made for refutable ones. The compiler tells me when I mix them up.

## Literals, ranges and alternatives

```rust
fn main() {
    let x = 7;
    match x {
        1 | 2 => println!("one or two"),      // alternatives with |
        3..=6 => println!("three to six"),    // inclusive range
        7 => println!("seven"),
        _ => println!("something else"),
    }

    let c = 'k';
    match c {
        'a'..='j' => println!("early letter"),
        'k'..='z' => println!("late letter"),
        _ => println!("not a lowercase letter"),
    }
}
```

## Destructuring

Patterns can take apart structs, enums, tuples and nested combinations:

```rust
struct Point {
    x: i32,
    y: i32,
}

enum Shape {
    Circle { center: Point, radius: u32 },
    Line(Point, Point),
}

fn main() {
    let p = Point { x: 0, y: 7 };

    let Point { x, y } = p;             // struct into variables
    println!("{x} {y}");

    match p {
        Point { x: 0, y } => println!("on the y axis at {y}"),
        Point { x, y: 0 } => println!("on the x axis at {x}"),
        Point { x, y } => println!("at ({x}, {y})"),
    }

    let s = Shape::Circle { center: Point { x: 1, y: 2 }, radius: 3 };
    match s {
        Shape::Circle { center: Point { x, y }, radius } => {
            println!("circle at ({x}, {y}) with radius {radius}")
        }
        Shape::Line(start, end) => println!("line from {} to {}", start.x, end.x),
    }
}
```

## Ignoring values

```rust
struct Settings {
    width: u32,
    height: u32,
    depth: u32,
}

fn main() {
    let numbers = (2, 4, 8, 16, 32);
    let (first, _, third, ..) = numbers;     // _ ignores one value, .. ignores the rest
    println!("{first} {third}");

    let (.., last) = numbers;                // only the last one
    println!("{last}");

    let s = Settings { width: 1, height: 2, depth: 3 };
    let Settings { width, .. } = s;          // only one field
    println!("{width}");
}
```

## Slice patterns

Patterns can also match on slices, by length and content. Perfect for parsing commands:

```rust
fn describe(words: &[&str]) -> String {
    match words {
        [] => String::from("nothing"),
        ["hello"] => String::from("a greeting"),
        [one] => format!("one word: {one}"),
        [first, second] => format!("two words: {first}, {second}"),
        ["echo", rest @ ..] => rest.join(" "),
        [first, .., last] => format!("starts with {first}, ends with {last}"),
    }
}

fn main() {
    for input in ["", "hello", "rust", "hi there", "echo a b c", "one two three four"] {
        let words: Vec<&str> = input.split_whitespace().collect();
        println!("{:?} -> {}", input, describe(&words));
    }
}
```

- `[]` matches an empty slice, `[one]` exactly one element.
- `..` in a slice pattern means "any number of elements".
- `rest @ ..` binds those elements to the name `rest`, as a slice.
- The arms are checked from top to bottom, so `["echo", rest @ ..]` must come before the general `[first, .., last]`.

## Match guards

A guard is an extra `if` condition on an arm:

```rust
fn main() {
    let pair = (2, -2);
    match pair {
        (x, y) if x == y => println!("equal"),
        (x, y) if x + y == 0 => println!("opposites"),
        (x, _) if x % 2 == 0 => println!("first is even"),
        _ => println!("nothing special"),
    }

    let num = Some(4);
    match num {
        Some(n) if n < 5 => println!("small: {n}"),
        Some(n) => println!("big: {n}"),
        None => (),
    }
}
```

Guards can use anything, but the compiler doesn't look inside them when checking that every case is covered. That's why a final arm without a guard is usually needed.

## @ bindings

`@` lets me test a value against a pattern **and** keep it in a variable at the same time:

```rust
fn main() {
    let age = 15;
    match age {
        n @ 0..=12 => println!("{n}: child"),
        n @ 13..=17 => println!("{n}: teen"),
        n => println!("{n}: adult"),
    }
}
```

Without `@`, the arm `13..=17` would know the age is in that range, but not which exact age it is.

## let else for clean input handling

From Day 13, combined with slice patterns:

```rust
fn parse_move(input: &str) -> Option<(i32, i32)> {
    let words: Vec<&str> = input.split_whitespace().collect();
    let ["move", x, y] = words[..] else {
        return None;
    };
    let (Ok(x), Ok(y)) = (x.parse(), y.parse()) else {
        return None;
    };
    Some((x, y))
}

fn main() {
    println!("{:?}", parse_move("move 3 -4"));
    println!("{:?}", parse_move("jump 1 2"));
    println!("{:?}", parse_move("move a b"));
}
```

## Read more

- [Ch. 19.1 All the Places Patterns Can Be Used](https://doc.rust-lang.org/book/ch19-01-all-the-places-for-patterns.html)
- [Ch. 19.2 Refutability](https://doc.rust-lang.org/book/ch19-02-refutability.html)
- [Ch. 19.3 Pattern Syntax](https://doc.rust-lang.org/book/ch19-03-pattern-syntax.html)

## Exercises: Day 28

### Exercises: Level 1

1. Match a number with `1 | 2`, `3..=9` and `_`.
2. Destructure a tuple `(name, age, city)` with `let` and print the parts.
3. Destructure a `Point` struct in a `match` and print a special message when `x` is 0.
4. Use `..` to take only the first and the last element of a 5-element tuple.

### Exercises: Level 2

1. Write a function that matches a `&[i32]` slice and returns `"empty"`, `"one"`, `"two"` or `"many"`.
2. Use a match guard to sort numbers into negative, zero, small (1 to 10) and big.
3. Use `@` to print a grade together with its text (`1.3: very good`).
4. Write a function using `let else` that accepts only inputs of the form `set <key> <value>`.

### Exercises: Level 3

1. Write a mini calculator that matches `["add", a, b]`, `["mul", a, b]` and `["neg", a]` on the words of the input.
2. Write an enum for JSON-like values (`Null`, `Bool`, `Number`, `Text`, `List(Vec<Value>)`) and a recursive function that prints it, using nested patterns.

## Project: `command-shell`

A tiny shell that understands commands, using as many kinds of patterns as possible.

Everything goes in [`command-shell/`](command-shell/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](command-shell/Cargo.toml)
- [`src/main.rs`](command-shell/src/main.rs)

### Steps

1. [ ] Split input into words and match on a slice: `["add", a, b]`, `["greet", name]`, `["echo", rest @ ..]`, `["exit"]`, `[]`
2. [ ] `age <n>`: use ranges 0..=12 child, 13..=17 teen, 18.. adult
3. [ ] `point x y`: print which quadrant, using guards
4. [ ] Use `while let` for the input loop
5. [ ] Unknown command -> `_` arm

### Expected output (roughly)

```text
> add 2 3
5
> echo hello rust world
hello rust world
> age 15
teen
```

### Bonus

Command history: `history` lists previous commands.

### Checklist

- [ ] I matched on slices
- [ ] I used a guard and an @ binding
- [ ] I used `let else` or `while let`

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #39](https://github.com/yvanted17-byte/Rust-days/issues/39). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 27](../27_Day_Concurrency/27_concurrency.md) | [Overview](../README.md) | [Day 29 >>](../29_Day_Cargo_and_crates/29_cargo_and_crates.md)
