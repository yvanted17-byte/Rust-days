# 30 Days Of Rust: Day 12 - Enums and match

[<< Day 11](../11_Day_Methods/11_methods.md) | [Overview](../README.md) | [Day 13 >>](../13_Day_Option_and_if_let/13_option_and_if_let.md)

- [Enums](#enums)
- [Variants with data](#variants-with-data)
- [match](#match)
- [Getting data out of variants](#getting-data-out-of-variants)
- [match must cover everything](#match-must-cover-everything)
- [Matching numbers and more](#matching-numbers-and-more)
- [Option, a first look](#option-a-first-look)
- [Read more](#read-more)
- [Exercises: Day 12](#exercises-day-12)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: enum-calculator](#project-enum-calculator)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Enums

A struct says "a value has this AND this AND this". An enum says "a value is this OR this OR this". Each possible value is called a *variant*:

```rust
#[derive(Debug)]
enum Direction {
    North,
    East,
    South,
    West,
}

fn main() {
    let heading = Direction::North;
    let other = Direction::West;
    println!("{:?} {:?}", heading, other);
}
```

- Variants are accessed with `::`.
- A value of type `Direction` is always exactly one of the four variants. Nothing else is possible.

## Variants with data

This is where Rust enums get really useful: each variant can carry its own data, and the data can be different for each variant:

```rust
#[derive(Debug)]
enum Message {
    Quit,                       // no data
    Move { x: i32, y: i32 },    // named fields, like a struct
    Write(String),              // one String
    ChangeColor(u8, u8, u8),    // three numbers
}

fn main() {
    let messages = [
        Message::Write(String::from("hello")),
        Message::Move { x: 10, y: -5 },
        Message::ChangeColor(255, 0, 0),
        Message::Quit,
    ];
    println!("{:#?}", messages);
}
```

With structs I would need four different types. With an enum it's one type, and a function can accept any of the four messages.

Enums can have methods too, with an `impl` block like structs.

## match

`match` compares a value against patterns and runs the code of the first one that fits:

```rust
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter,
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}

fn main() {
    println!("{}", value_in_cents(Coin::Dime));
}
```

- Each `pattern => code` is an *arm*.
- `match` is an expression: the value of the chosen arm is the value of the whole `match`.
- For more than one line, use braces: `Coin::Penny => { println!("Lucky penny!"); 1 }`.

## Getting data out of variants

Patterns can take apart the data inside a variant:

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(u8, u8, u8),
}

fn describe(msg: &Message) -> String {
    match msg {
        Message::Quit => String::from("quit"),
        Message::Move { x, y } => format!("move to {x}, {y}"),
        Message::Write(text) => format!("write '{text}'"),
        Message::ChangeColor(r, g, b) => format!("color #{r:02x}{g:02x}{b:02x}"),
    }
}

fn main() {
    let m = Message::Move { x: 3, y: 4 };
    println!("{}", describe(&m));
    println!("{}", describe(&Message::Write(String::from("hi"))));
}
```

`x`, `y`, `text`, `r`, `g`, `b` are new variables that only exist inside their arm.

## match must cover everything

Rust checks that a `match` handles **every** possible value. If I add a new variant to an enum and forget to handle it somewhere, the code stops compiling and the error lists exactly which cases are missing. This is one of the best things about Rust: the compiler finds the places I forgot.

When I don't want to list every case, there are catch-all patterns:

```rust
fn main() {
    let dice_roll = 9;
    match dice_roll {
        3 => println!("You get a hat"),
        7 => println!("You lose a hat"),
        other => println!("You move {other} spaces"), // catches everything else, keeps the value
    }

    match dice_roll {
        6 => println!("Roll again!"),
        _ => (), // catches everything else, ignores the value, does nothing
    }
}
```

## Matching numbers and more

Patterns can contain several values and ranges:

```rust
fn main() {
    let grade = 2;
    let text = match grade {
        1 => "very good",
        2 | 3 => "good or satisfactory", // 2 or 3
        4 => "sufficient",
        5..=6 => "failed",               // 5 to 6
        _ => "not a German grade",
    };
    println!("{text}");
}
```

## Option, a first look

Rust has no `null`. When a value might be missing, it uses the enum `Option`, which is built into the language:

```rust
enum Option<T> {
    None,
    Some(T),
}
```

So a "maybe number" is either `Some(5)` or `None`. To use the number, I have to handle both cases, usually with `match`:

```rust
fn divide(a: f64, b: f64) -> Option<f64> {
    if b == 0.0 { None } else { Some(a / b) }
}

fn main() {
    match divide(10.0, 4.0) {
        Some(result) => println!("Result: {result}"),
        None => println!("Can't divide by zero"),
    }
}
```

The compiler won't let me use an `Option<f64>` as if it were an `f64`. That makes it impossible to forget the "missing" case. Day 13 is all about `Option`.

## Read more

- [Ch. 6.1 Defining an Enum](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html)
- [Ch. 6.2 The match Control Flow Construct](https://doc.rust-lang.org/book/ch06-02-match.html)

## Exercises: Day 12

### Exercises: Level 1

1. Create an enum `Weekday` with 7 variants and a function that returns `true` for Saturday and Sunday.
2. Create an enum `TrafficLight` and a function that returns how many seconds each light lasts.
3. Remove one arm from a `match` and read the error message.
4. Use `_` to handle all grades except 1 in one arm.

### Exercises: Level 2

1. Create `enum Shape { Circle(f64), Rectangle(f64, f64), Triangle(f64, f64, f64) }` and a function `area(shape: &Shape) -> f64` (for the triangle use Heron's formula or just base * height / 2 with two values).
2. Add a method `fn next(&self) -> TrafficLight` to `TrafficLight` with an `impl` block.
3. Write `fn find_index(numbers: &[i32], target: i32) -> Option<usize>` and print the result with `match`.

### Exercises: Level 3

1. Write an enum `Command { Add(i32), Sub(i32), Reset, Print }` and a function that applies a list of commands to a counter.
2. Match on a tuple `(bool, bool)` to print a different message for each of the 4 combinations.

## Project: `enum-calculator`

A calculator where every operation is an enum variant.

Everything goes in [`enum-calculator/`](enum-calculator/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](enum-calculator/Cargo.toml)
- [`src/main.rs`](enum-calculator/src/main.rs)

### Steps

1. [ ] `enum Operation { Add(f64, f64), Sub(f64, f64), Mul(f64, f64), Div(f64, f64) }`
2. [ ] `fn calculate(op: Operation) -> Option<f64>` that returns `None` for division by zero
3. [ ] Parse input like `3 * 4` into an Operation (split by spaces)
4. [ ] Use `match` to print the result or `Error: division by zero`
5. [ ] Add an `enum Command { Calc(Operation), Help, Quit }` for the main loop

### Expected output (roughly)

```text
> 3 * 4
= 12
> 5 / 0
Error: division by zero
> help
Use: number op number
> quit
```

### Bonus

Add `Pow(f64, f64)` and `Sqrt(f64)` (None for negative numbers).

### Checklist

- [ ] I never used `unwrap()` on user input
- [ ] My match handles every variant
- [ ] I used `if let` at least once

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #23](https://github.com/yvanted17-byte/Rust-days/issues/23). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 11](../11_Day_Methods/11_methods.md) | [Overview](../README.md) | [Day 13 >>](../13_Day_Option_and_if_let/13_option_and_if_let.md)
