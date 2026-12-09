# 30 Days Of Rust: Day 04 - Data Types

[<< Day 03](../03_Day_Variables/03_variables.md) | [Overview](../README.md) | [Day 05 >>](../05_Day_Functions/05_functions.md)

- [Every value has a type](#every-value-has-a-type)
- [Integers](#integers)
- [Integer overflow](#integer-overflow)
- [Floating point numbers](#floating-point-numbers)
- [Booleans](#booleans)
- [Characters](#characters)
- [Tuples](#tuples)
- [Arrays](#arrays)
- [Converting between types](#converting-between-types)
- [Min and max values](#min-and-max-values)
- [Read more](#read-more)
- [Exercises: Day 04](#exercises-day-04)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: type-explorer](#project-type-explorer)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Every value has a type

Rust is *statically typed*: every value has a type, and the compiler must know all types before the program runs. Most of the time it figures them out itself. Sometimes it needs help, for example with `parse()`, which can produce many different types:

```rust
fn main() {
    let guess: u32 = "42".parse().expect("Not a number!");
    println!("{guess}");
}
```

Without `: u32` the compiler would complain that it doesn't know which type to parse into.

Types come in two groups: **scalar** types (one single value) and **compound** types (several values grouped together).

## Integers

Whole numbers without a decimal part. The type name says if it can be negative and how many bits it uses:

| Size | Signed (can be negative) | Unsigned (0 and up) |
|---|---|---|
| 8 bit | `i8` | `u8` |
| 16 bit | `i16` | `u16` |
| 32 bit | `i32` | `u32` |
| 64 bit | `i64` | `u64` |
| 128 bit | `i128` | `u128` |
| depends on the computer | `isize` | `usize` |

- `i32` is the default when I write a number without a type.
- `u8` goes from 0 to 255, `i8` from -128 to 127.
- `usize` is used for indexes and lengths (like `.len()`).

Number literals can be written in different ways:

```rust
fn main() {
    let decimal = 98_222;
    let hex = 0xff;
    let binary = 0b1111_0000;
    let byte = b'A'; // u8, only for ASCII characters
    println!("{decimal} {hex} {binary} {byte}");
}
```

## Integer overflow

What happens if a value gets too big for its type? A `u8` can't hold 256.

- In debug mode (`cargo run`), the program **panics** (crashes with an error message).
- In release mode, the number wraps around: 256 becomes 0.

If I want a specific behaviour, there are methods for it:

```rust
fn main() {
    let x: u8 = 250;
    println!("{:?}", x.checked_add(10));  // None, because it would overflow
    println!("{}", x.wrapping_add(10));   // 4, wraps around
    println!("{}", x.saturating_add(10)); // 255, stops at the maximum
}
```

`checked_add` returns an `Option`. `None` means "didn't work". Options come on Day 13.

## Floating point numbers

Numbers with a decimal point. There are `f32` and `f64`. `f64` is the default and more precise:

```rust
fn main() {
    let x = 2.0;      // f64
    let y: f32 = 3.0; // f32
    println!("{x} {y}");
    println!("{}", 0.1 + 0.2); // 0.30000000000000004, normal for floats
}
```

Floats aren't exact. That's true in every language, not just Rust. For money, people often use whole numbers of cents instead.

## Booleans

`bool` has two values, `true` and `false`. It's what comparisons return:

```rust
fn main() {
    let is_adult = 21 >= 18;
    let likes_rust: bool = true;
    println!("{is_adult} {likes_rust}");
}
```

## Characters

`char` is one single character, written with **single** quotes. A Rust `char` can be any Unicode character, not just English letters:

```rust
fn main() {
    let letter = 'z';
    let umlaut = 'ä';
    let heart = '❤';
    println!("{letter} {umlaut} {heart}");
}
```

Careful: `'a'` is a `char`, `"a"` is a string (text). They are different types.

## Tuples

A tuple groups a few values of **different** types together. Its length is fixed:

```rust
fn main() {
    let person: (&str, u32, f64) = ("Anna", 23, 1.68);

    // access by position, starting at 0
    println!("{} is {} years old", person.0, person.1);

    // or take it apart (destructuring)
    let (name, age, height) = person;
    println!("{name} {age} {height}");
}
```

The empty tuple `()` is called *unit*. It means "no value" and is what functions return when they return nothing.

## Arrays

An array holds several values of the **same** type. Its length is fixed and part of the type:

```rust
fn main() {
    let grades = [1.7, 2.3, 1.0, 3.0];
    let months: [&str; 3] = ["Jan", "Feb", "Mar"];
    let zeros = [0; 5]; // [0, 0, 0, 0, 0]

    println!("First grade: {}", grades[0]);
    println!("Number of months: {}", months.len());
    println!("{:?}", zeros);
}
```

- `[f64; 4]` means: 4 values of type `f64`.
- Indexes start at 0. `grades[0]` is the first value.
- `{:?}` prints the whole array. This is *debug* printing and works for most types.
- Reading outside the array (like `grades[10]`) makes the program panic instead of reading random memory. That's one of Rust's safety checks.

Arrays are good when the number of elements never changes (days of the week, months). For lists that grow, I'll use `Vec` on Day 15.

## Converting between types

Rust never converts number types automatically. `i32 + f64` doesn't compile. Use `as` to convert:

```rust
fn main() {
    let whole: i32 = 7;
    let decimal: f64 = 2.5;

    let sum = whole as f64 + decimal; // 9.5
    let cut = 9.99_f64 as i32;        // 9, the decimal part is cut off
    let code = 'A' as u8;             // 65

    println!("{sum} {cut} {code}");
}
```

Text to number works with `parse()`, number to text with `.to_string()`:

```rust
fn main() {
    let n: i32 = "123".parse().expect("not a number");
    let s = n.to_string();
    println!("{n} {s}");
}
```

## Min and max values

Every number type knows its limits:

```rust
fn main() {
    println!("u8:  {} to {}", u8::MIN, u8::MAX);
    println!("i32: {} to {}", i32::MIN, i32::MAX);
}
```

## Read more

- [Ch. 3.2 Data Types](https://doc.rust-lang.org/book/ch03-02-data-types.html)

## Exercises: Day 04

### Exercises: Level 1

1. Create one variable of each type: `i32`, `u8`, `f64`, `bool`, `char`. Print them.
2. Print the minimum and maximum of `i8`, `u16` and `i64`.
3. Create a tuple with your name, age and height and print each part with `.0`, `.1`, `.2`.
4. Create an array with the 7 days of the week and print the first and the last one.

### Exercises: Level 2

1. Destructure your tuple from exercise 3 into three variables.
2. Calculate the average of 5 grades stored in an array (add them up and divide by `5.0`).
3. Convert `"2024"` into a `u32`, add 1 and print it.
4. Try `let x: u8 = 256;`. What does the compiler say?

### Exercises: Level 3

1. Use `checked_add`, `wrapping_add` and `saturating_add` on `u8::MAX` and explain the three results.
2. Print the number of the characters `'a'`, `'z'`, `'A'` and `'0'` with `as u32`. What pattern do you see?
3. Store the temperatures of one week in an array, then print the highest one (compare them one by one for now, loops come on Day 06).

## Project: `type-explorer`

A small program that shows information about Rust's types and converts values between them.

Everything goes in [`type-explorer/`](type-explorer/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](type-explorer/Cargo.toml)
- [`src/main.rs`](type-explorer/src/main.rs)

### Steps

1. [ ] Print a table with the min and max value of `u8`, `i8`, `u32`, `i32` and `i64`
2. [ ] Ask the user for a whole number and parse it into an `i64`
3. [ ] Print the number as `f64`, as `u8` (with `as`) and as text with its length
4. [ ] Store the number, its double and its half in a tuple and print it with `{:?}`
5. [ ] Store the first 5 multiples of the number in an array and print it

### Expected output (roughly)

```text
type   min                    max
u8     0                      255
i8     -128                   127
...
Number: 300
as f64: 300
as u8: 44
as text: "300" (3 characters)
tuple: (300, 600, 150)
multiples: [300, 600, 900, 1200, 1500]
```

### Bonus

Use `checked_mul` to say if the number times 1000 still fits into an `i32`.

### Checklist

- [ ] I can name the default integer and float types
- [ ] I know the difference between a tuple and an array
- [ ] I know why `300 as u8` is 44

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #15](https://github.com/yvanted17-byte/Rust-days/issues/15). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 03](../03_Day_Variables/03_variables.md) | [Overview](../README.md) | [Day 05 >>](../05_Day_Functions/05_functions.md)
