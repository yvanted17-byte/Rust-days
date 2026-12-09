# 30 Days Of Rust: Day 03 - Variables

[<< Day 02](../02_Day_Guessing_game/02_guessing_game.md) | [Overview](../README.md) | [Day 04 >>](../04_Day_Data_types/04_data_types.md)

- [Variables](#variables)
- [Naming rules](#naming-rules)
- [Mutability](#mutability)
- [Constants](#constants)
- [Shadowing](#shadowing)
- [Scope](#scope)
- [Unused variables](#unused-variables)
- [Read more](#read-more)
- [Exercises: Day 03](#exercises-day-03)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: profile-card](#project-profile-card)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Variables

A variable is a name for a value. In Rust variables are created with `let`:

```rust
fn main() {
    let first_name = "Yvan";
    let age = 21;
    let height = 1.80;
    let is_student = true;

    println!("{first_name} is {age} years old, {height} m tall. Student: {is_student}");
}
```

I don't have to write the type. Rust looks at the value and figures it out (`age` is a whole number, `height` is a decimal number). This is called *type inference*. I can still write the type if I want to, which is useful when it's not obvious:

```rust
fn main() {
    let age: u32 = 21;
    let height: f64 = 1.80;
    println!("{age} {height}");
}
```

## Naming rules

- Names use `snake_case`: lowercase words joined with `_` (`first_name`, `max_speed`).
- A name can contain letters, numbers and `_`, but can't start with a number.
- Names are case-sensitive: `name` and `Name` are different.
- Keywords like `let`, `fn`, `match` or `loop` can't be used as names.

Good names make code easier to read. `seconds_per_day` says more than `x`.

## Mutability

This is the first big surprise coming from Python: variables in Rust can't change by default.

```text
fn main() {
    let x = 5;
    x = 6; // error: cannot assign twice to immutable variable `x`
}
```

To allow changes, add `mut`:

```rust
fn main() {
    let mut x = 5;
    println!("x is {x}");
    x = 6;
    println!("x is now {x}");
}
```

Why make everything unchangeable by default? Because then, when I read code, I know a value without `mut` will never change. Bugs where a value changes somewhere unexpected become much rarer. And `mut` is a clear sign: "this one will change, watch it".

The type still can't change, even with `mut`. A variable that holds a number can't later hold text.

## Constants

Constants are values that never change and are known before the program runs:

```rust
const SECONDS_PER_HOUR: u32 = 60 * 60;
const MAX_POINTS: u32 = 100_000;

fn main() {
    println!("An hour has {SECONDS_PER_HOUR} seconds");
    println!("Max points: {MAX_POINTS}");
}
```

Differences to `let`:

- `const` can never be `mut`.
- The type must always be written (`: u32`).
- Names are in `SCREAMING_SNAKE_CASE`.
- Constants can be declared outside of functions and used everywhere in the file.
- `100_000` is the same as `100000`. The `_` only makes big numbers easier to read.

## Shadowing

I can declare a new variable with the same name as an old one. The new one *shadows* (hides) the old one:

```rust
fn main() {
    let x = 5;
    let x = x + 1;      // new x = 6

    {
        let x = x * 2;  // new x only inside these braces = 12
        println!("inner x: {x}");
    }

    println!("outer x: {x}"); // 6 again
}
```

Shadowing is not the same as `mut`:

- With shadowing, every `let` creates a **new** variable. The old one still exists, it's just hidden.
- Because it's a new variable, the type can change:

```rust
fn main() {
    let spaces = "   ";        // text
    let spaces = spaces.len(); // number
    println!("{spaces}");
}
```

With `mut` this would not compile, because a `mut` variable keeps its type. I already used shadowing in the guessing game: `let guess: u32 = guess.trim().parse()...` turned the text `guess` into a number `guess`.

## Scope

A variable lives from its `let` until the end of the block `{ }` it was declared in. After that it's gone:

```rust
fn main() {
    let outside = 1;
    {
        let inside = 2;
        println!("{outside} {inside}"); // both work here
    }
    println!("{outside}");
    // println!("{inside}"); // error: `inside` doesn't exist here
}
```

## Unused variables

If I create a variable and never use it, the compiler warns me. To say "I know, it's on purpose", start the name with `_`:

```rust
fn main() {
    let _not_used_yet = 42; // no warning
}
```

## Read more

- [Ch. 3.1 Variables and Mutability](https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html)

## Exercises: Day 03

### Exercises: Level 1

1. Create variables for your first name, last name, country, city, age and whether you are a student. Print them all.
2. Try to change a variable without `mut` and read the error. Then add `mut`.
3. Create a constant `DAYS_PER_WEEK` and print how many days 12 weeks have.
4. Write the type explicitly for each variable from exercise 1.

### Exercises: Level 2

1. Create `let mut counter = 0;`, add 1 to it three times and print it after each change.
2. Use shadowing to turn the text `"  rust  "` into its length without spaces (hint: `.trim()` then `.len()`).
3. Create a variable inside a `{ }` block and try to print it after the block. Read the error.
4. Declare a constant outside of `main` and use it inside `main`.

### Exercises: Level 3

1. Write the same program twice: once with `mut` and once with shadowing, where a value is doubled three times. Which version do you prefer, and why?
2. Try to change the type of a `mut` variable (`let mut x = 5; x = "five";`). Read the error and explain it in your own words.

## Project: `profile-card`

A program that asks a few questions and prints a profile card. It's all about variables, `mut`, constants and shadowing.

Everything goes in [`profile-card/`](profile-card/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](profile-card/Cargo.toml)
- [`src/main.rs`](profile-card/src/main.rs)

### Steps

1. [ ] Ask for name, city and birth year (read each with `read_line`, like on Day 02)
2. [ ] Store the current year in a `const CURRENT_YEAR: u32`
3. [ ] Use shadowing to turn the birth year text into a number, then calculate the age
4. [ ] Count how many questions were answered with a `let mut answered = 0;` that you increase after each question
5. [ ] Print everything as a card with a border made of `-` characters

### Expected output (roughly)

```text
Name: Yvan
City: Hamburg
Birth year: 2004
--------------------------
| Yvan from Hamburg
| Age: 22
| Questions answered: 3
--------------------------
```

### Bonus

Ask for a favourite number and print it doubled, squared and as text with its number of digits (hint: shadowing back to a `String` with `.to_string()`).

### Checklist

- [ ] I used `mut` only where a value really changes
- [ ] I used shadowing to change a type
- [ ] I can explain the difference between `const` and `let`

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #14](https://github.com/yvanted17-byte/Rust-days/issues/14). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 02](../02_Day_Guessing_game/02_guessing_game.md) | [Overview](../README.md) | [Day 04 >>](../04_Day_Data_types/04_data_types.md)
