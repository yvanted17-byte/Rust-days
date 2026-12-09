# 30 Days Of Rust: Day 13 - Option and if let

[<< Day 12](../12_Day_Enums_and_match/12_enums_and_match.md) | [Overview](../README.md) | [Day 14 >>](../14_Day_Modules/14_modules.md)

- [Option in detail](#option-in-detail)
- [Why not just use null?](#why-not-just-use-null)
- [Getting the value out](#getting-the-value-out)
- [if let](#if-let)
- [let else](#let-else)
- [while let](#while-let)
- [Useful Option methods](#useful-option-methods)
- [Searching and returning Option](#searching-and-returning-option)
- [Read more](#read-more)
- [Exercises: Day 13](#exercises-day-13)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: contact-lookup](#project-contact-lookup)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Option in detail

Yesterday I saw that Rust uses `Option` instead of `null`:

- `Some(value)` when there is a value
- `None` when there isn't

`Option` is so common that `Some` and `None` can be used directly, without `Option::` in front. Many standard functions return one:

```rust
fn main() {
    let numbers = [10, 20, 30];

    let first = numbers.first();   // Some(&10)
    let tenth = numbers.get(9);    // None, no panic
    let found = "hello".find('l'); // Some(2)
    let parsed: Option<u32> = "abc".parse().ok(); // None

    println!("{:?} {:?} {:?} {:?}", first, tenth, found, parsed);
}
```

## Why not just use null?

In languages with `null`, any value might secretly be missing, and forgetting to check crashes the program at runtime. In Rust, `Option<i32>` and `i32` are different types. This doesn't compile:

```text
let x: i32 = 5;
let y: Option<i32> = Some(5);
let sum = x + y; // error: cannot add `Option<i32>` to `i32`
```

I have to get the value out first, which forces me to think about the `None` case.

## Getting the value out

There are several ways, from safest to riskiest:

```rust
fn main() {
    let some_number: Option<i32> = Some(5);
    let nothing: Option<i32> = None;

    // 1. match: handle both cases
    match some_number {
        Some(n) => println!("got {n}"),
        None => println!("got nothing"),
    }

    // 2. unwrap_or: use a default value for None
    println!("{}", nothing.unwrap_or(0));

    // 3. unwrap: crashes on None. Only when I'm 100% sure there is a value
    println!("{}", some_number.unwrap());

    // 4. expect: like unwrap, but with my own crash message
    println!("{}", some_number.expect("number should be there"));
}
```

`unwrap` is fine in quick experiments. In real programs, especially with user input, I avoid it.

## if let

When I only care about **one** case, `match` is a bit long:

```rust
fn main() {
    let config_max: Option<u8> = Some(3);
    match config_max {
        Some(max) => println!("The maximum is {max}"),
        _ => (),
    }
}
```

`if let` says the same in a shorter way:

```rust
fn main() {
    let config_max: Option<u8> = Some(3);
    if let Some(max) = config_max {
        println!("The maximum is {max}");
    } else {
        println!("No maximum set");
    }
}
```

Read it as: "if `config_max` matches the pattern `Some(max)`, run this block with `max`". The `else` part is optional. `if let` works with any enum, not only `Option`.

The trade-off: `match` checks that every case is handled, `if let` doesn't. Use `if let` when ignoring the other cases is really what I want.

## let else

`let else` is the opposite situation: I need the value to continue, and if it's not there, I leave the function:

```rust
fn parse_age(input: &str) -> Option<u32> {
    let Ok(age) = input.trim().parse::<u32>() else {
        return None; // the else block must leave: return, break or continue
    };
    // from here on, `age` is a normal u32
    if age > 150 { None } else { Some(age) }
}

fn main() {
    println!("{:?}", parse_age("42"));
    println!("{:?}", parse_age("old"));
}
```

This keeps the "happy path" unindented and easy to read.

## while let

`while let` repeats as long as a pattern matches:

```rust
fn main() {
    let mut stack = vec![1, 2, 3];
    while let Some(top) = stack.pop() {
        println!("{top}"); // 3, 2, 1
    }
}
```

`vec![1, 2, 3]` creates a growable list (more on Day 15). `pop()` removes and returns the last element as `Some(value)` until the list is empty, then `None`, which ends the loop.

## Useful Option methods

Instead of writing a `match` every time, `Option` has many helper methods:

```rust
fn main() {
    let name: Option<&str> = Some("anna");

    println!("{}", name.is_some());           // true
    println!("{}", name.is_none());           // false
    println!("{:?}", name.map(|n| n.len()));  // Some(4): change the value inside
    println!("{}", name.unwrap_or("guest"));  // anna
}
```

`map` takes a small function (a *closure*, written `|n| n.len()`) and applies it to the value inside, if there is one. Closures get their own day (Day 24), this is just a preview.

## Searching and returning Option

A typical function that might not find something:

```rust
fn find_phone<'a>(contacts: &[(&str, &'a str)], name: &str) -> Option<&'a str> {
    for (contact_name, phone) in contacts {
        if *contact_name == name {
            return Some(phone);
        }
    }
    None
}

fn main() {
    let contacts = [("Anna", "0151 1234"), ("Ben", "0172 9876")];

    match find_phone(&contacts, "Ben") {
        Some(phone) => println!("Ben: {phone}"),
        None => println!("Ben not found"),
    }

    if let Some(phone) = find_phone(&contacts, "Zoe") {
        println!("Zoe: {phone}");
    } else {
        println!("Zoe not found");
    }
}
```

The `<'a>` and `&'a str` parts are *lifetimes*. They tell the compiler that the returned phone number comes from the `contacts` list, not from `name`. Day 21 explains them. For now I can copy the signature as it is.

## Read more

- [Ch. 6.1 Defining an Enum](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html) (the part about `Option`)
- [Ch. 6.3 Concise Control Flow with if let and let...else](https://doc.rust-lang.org/book/ch06-03-if-let.html)

## Exercises: Day 13

### Exercises: Level 1

1. Write `fn safe_divide(a: i32, b: i32) -> Option<i32>` and test it with `match`.
2. Use `unwrap_or` to print `0` when the division fails.
3. Use `if let` to print only successful results.
4. Call `.get(5)` on an array with 3 elements and print the result with `{:?}`.

### Exercises: Level 2

1. Write `fn first_even(numbers: &[i32]) -> Option<i32>`.
2. Write `fn parse_positive(text: &str) -> Option<u32>` using `let else`.
3. Use `while let` with `pop()` to print a list backwards.
4. Use `.map()` on an `Option<i32>` to double the value inside.

### Exercises: Level 3

1. Write `fn initials(name: &str) -> Option<String>` that returns `None` for an empty name.
2. Chain two functions that both return `Option`: parse a number from text, then divide 100 by it. Print `None` if either step fails.

## Project: `contact-lookup`

A small phone book that never crashes, no matter what the user types. Every lookup returns an `Option`.

Everything goes in [`contact-lookup/`](contact-lookup/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](contact-lookup/Cargo.toml)
- [`src/main.rs`](contact-lookup/src/main.rs)

### Steps

1. [ ] Store at least 5 contacts as an array of `(&str, &str, u32)`: name, phone, birth year
2. [ ] `fn find_contact(...) -> Option<...>` that searches by name (ignore upper and lower case)
3. [ ] A loop that asks for a name and prints the phone number, or `Not found` (use `match`)
4. [ ] Command `age <name>` that prints the age, using `let else` to handle a missing name
5. [ ] Command `quit` to stop, and no `unwrap()` anywhere in the code

### Expected output (roughly)

```text
> anna
Anna: 0151 1234
> zoe
Not found
> age ben
Ben is 25
> age max
Can't find max
> quit
```

### Bonus

Command `starts <letter>` that prints every contact whose name starts with that letter, or `Nobody` if there are none.

### Checklist

- [ ] No `unwrap()` in my code
- [ ] I used `match`, `if let` and `let else` at least once each
- [ ] I can explain why `Option<i32>` and `i32` are different types

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #24](https://github.com/yvanted17-byte/Rust-days/issues/24). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 12](../12_Day_Enums_and_match/12_enums_and_match.md) | [Overview](../README.md) | [Day 14 >>](../14_Day_Modules/14_modules.md)
