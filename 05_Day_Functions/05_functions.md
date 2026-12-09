# 30 Days Of Rust: Day 05 - Functions

[<< Day 04](../04_Day_Data_types/04_data_types.md) | [Overview](../README.md) | [Day 06 >>](../06_Day_Control_flow/06_control_flow.md)

- [Functions](#functions)
- [Parameters](#parameters)
- [Return values](#return-values)
- [Statements and expressions](#statements-and-expressions)
- [Returning several values](#returning-several-values)
- [Functions and constants together](#functions-and-constants-together)
- [Comments that help](#comments-that-help)
- [Read more](#read-more)
- [Exercises: Day 05](#exercises-day-05)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: unit-converter](#project-unit-converter)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Functions

Functions are blocks of code with a name. They make code reusable and easier to read. I already know one function: `main`. New functions are declared with `fn`:

```rust
fn main() {
    println!("Start");
    say_hello();
    println!("End");
}

fn say_hello() {
    println!("Hello from another function!");
}
```

- Function names use `snake_case`, like variables.
- The order doesn't matter: `say_hello` can be defined below `main`.
- Calling a function: its name followed by `()`.

## Parameters

Parameters are values a function receives. **Every parameter needs a type**, Rust doesn't guess here:

```rust
fn main() {
    greet("Anna", 23);
    greet("Ben", 31);
}

fn greet(name: &str, age: u32) {
    println!("{name} is {age} years old");
}
```

- `name: &str` means: a parameter called `name` that is text. (`&str` is explained on Day 09. For now: it's the type for text in quotes.)
- Several parameters are separated with commas.
- The values passed in a call (`"Anna"`, `23`) are called *arguments*.

## Return values

A function can give a value back. The return type comes after `->`:

```rust
fn main() {
    let result = add(3, 4);
    println!("3 + 4 = {result}");
}

fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

Notice: `a + b` has **no semicolon**. The last expression in a function without `;` is its return value. This is the normal way to return in Rust.

There is also the `return` keyword. It's mostly used to leave a function early:

```rust
fn main() {
    println!("{}", divide(10, 2));
    println!("{}", divide(10, 0));
}

fn divide(a: i32, b: i32) -> i32 {
    if b == 0 {
        return 0; // leave early
    }
    a / b
}
```

## Statements and expressions

This is important to understand why the missing `;` matters:

- A **statement** does something but has no value. `let x = 5;` is a statement.
- An **expression** produces a value. `5`, `a + b` and `add(1, 2)` are expressions.

Adding `;` to an expression turns it into a statement, and the value is thrown away. So this doesn't compile:

```text
fn add(a: i32, b: i32) -> i32 {
    a + b; // error: mismatched types, expected `i32`, found `()`
}
```

The function promises an `i32`, but because of the `;` the body has no value, which is `()` (unit). The compiler even suggests removing the semicolon.

Blocks `{ }` are expressions too. Their value is their last expression:

```rust
fn main() {
    let y = {
        let x = 3;
        x + 1 // no semicolon: this is the value of the block
    };
    println!("y is {y}"); // 4
}
```

## Returning several values

A function returns one value, but that value can be a tuple:

```rust
fn main() {
    let (min, max) = min_max(7, 3);
    println!("min {min}, max {max}");
}

fn min_max(a: i32, b: i32) -> (i32, i32) {
    if a < b { (a, b) } else { (b, a) }
}
```

## Functions and constants together

Small functions with clear names make a program read almost like a sentence:

```rust
const KM_PER_MILE: f64 = 1.609_344;

fn main() {
    let marathon_km = 42.195;
    println!("{:.2} km = {:.2} miles", marathon_km, km_to_miles(marathon_km));
}

fn km_to_miles(km: f64) -> f64 {
    km / KM_PER_MILE
}
```

- `{:.2}` prints a number with 2 decimals.
- The conversion factor is a constant, so it has a name and lives in one place.

## Comments that help

A good comment explains **why**, not what. The code already says what:

```rust
// Bad: adds one to x
// Good: the list is shown to users, who count from 1, not 0
fn display_position(index: usize) -> usize {
    index + 1
}

fn main() {
    println!("{}", display_position(0));
}
```

## Read more

- [Ch. 3.3 Functions](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html)
- [Ch. 3.4 Comments](https://doc.rust-lang.org/book/ch03-04-comments.html)

## Exercises: Day 05

### Exercises: Level 1

1. Write a function `print_line()` that prints 20 `-` characters, and call it 3 times.
2. Write `fn square(n: i32) -> i32` and print the squares of 2, 5 and 9.
3. Write `fn is_even(n: i32) -> bool` (hint: `n % 2 == 0`).
4. Add a `;` after the return value of `square` and read the error message.

### Exercises: Level 2

1. Write `fn area_of_rectangle(width: f64, height: f64) -> f64` and `fn area_of_circle(radius: f64) -> f64` (use `std::f64::consts::PI`).
2. Write `fn bmi(weight_kg: f64, height_m: f64) -> f64` and print your BMI with 1 decimal.
3. Write a function that returns a tuple with the sum and the product of two numbers.
4. Write `fn full_name(first: &str, last: &str)` that prints the full name.

### Exercises: Level 3

1. Write `fn seconds_to_time(total: u32) -> (u32, u32, u32)` that returns hours, minutes and seconds. Test it with `3725`.
2. Write a function that uses `return` to leave early when a number is negative, and returns its double otherwise.

## Project: `unit-converter`

A unit converter with a menu, built from small functions.

Everything goes in [`unit-converter/`](unit-converter/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](unit-converter/Cargo.toml)
- [`src/main.rs`](unit-converter/src/main.rs)

### Steps

1. [ ] Show a menu: 1) C -> F, 2) F -> C, 3) km -> miles, 4) kg -> lb, 5) quit
2. [ ] Write ONE function per conversion, each with a parameter and a return value (`fn c_to_f(c: f64) -> f64`)
3. [ ] Use a `const` for every conversion factor
4. [ ] Loop the menu until the user chooses 5
5. [ ] Print results with 2 decimals: `{:.2}`

### Expected output (roughly)

```text
1) C -> F  2) F -> C  3) km -> miles  4) kg -> lb  5) quit
Choice: 1
Value: 36.6
36.60 C = 97.88 F
```

### Bonus

Add a function that returns a tuple: `fn stats(a: f64, b: f64) -> (f64, f64)` returning sum and average.

### Checklist

- [ ] I can explain shadowing vs `mut`
- [ ] I know why `fn f() -> i32 { 5 }` works without `return`
- [ ] My converter uses consts and functions

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #16](https://github.com/yvanted17-byte/Rust-days/issues/16). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 04](../04_Day_Data_types/04_data_types.md) | [Overview](../README.md) | [Day 06 >>](../06_Day_Control_flow/06_control_flow.md)
