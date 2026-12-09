# 30 Days Of Rust: Day 10 - Structs

[<< Day 09](../09_Day_Slices/09_slices.md) | [Overview](../README.md) | [Day 11 >>](../11_Day_Methods/11_methods.md)

- [Structs](#structs)
- [Changing fields](#changing-fields)
- [Building structs in a function](#building-structs-in-a-function)
- [Struct update syntax](#struct-update-syntax)
- [Tuple structs](#tuple-structs)
- [Printing a struct](#printing-a-struct)
- [Structs and ownership](#structs-and-ownership)
- [Functions that take structs](#functions-that-take-structs)
- [Read more](#read-more)
- [Exercises: Day 10](#exercises-day-10)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: movie-cards](#project-movie-cards)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Structs

A struct groups related values under one name, and every value gets its own name too. It's like a form with labelled fields. Tuples group values as well, but with a struct I don't have to remember that `.1` was the age.

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    let user1 = User {
        active: true,
        username: String::from("rustfan"),
        email: String::from("rustfan@example.com"),
        sign_in_count: 1,
    };

    println!("{} ({})", user1.username, user1.email);
}
```

- The struct definition lists each field with its type.
- Struct names use `PascalCase` (`User`, `MovieCard`).
- To create an *instance*, write the name and a value for every field. The order doesn't matter.
- Fields are read with a dot: `user1.email`.

## Changing fields

To change a field, the whole instance must be `mut`. Rust doesn't allow only some fields to be mutable:

```rust
struct User {
    username: String,
    sign_in_count: u64,
}

fn main() {
    let mut user = User {
        username: String::from("rustfan"),
        sign_in_count: 1,
    };
    user.sign_in_count += 1;
    println!("{} signed in {} times", user.username, user.sign_in_count);
}
```

## Building structs in a function

A function can create and return a struct. When a parameter has the same name as a field, there's a shortcut called *field init shorthand*:

```rust
struct User {
    active: bool,
    username: String,
    email: String,
}

fn build_user(email: String, username: String) -> User {
    User {
        active: true,
        username, // same as username: username
        email,    // same as email: email
    }
}

fn main() {
    let user = build_user(String::from("a@example.com"), String::from("anna"));
    println!("{} {} {}", user.username, user.email, user.active);
}
```

## Struct update syntax

To create a new instance that is mostly like another one, use `..`:

```rust
struct Settings {
    volume: u8,
    dark_mode: bool,
    language: String,
}

fn main() {
    let default_settings = Settings {
        volume: 50,
        dark_mode: false,
        language: String::from("en"),
    };

    let my_settings = Settings {
        dark_mode: true,
        ..default_settings // take the remaining fields from default_settings
    };

    println!("{} {} {}", my_settings.volume, my_settings.dark_mode, my_settings.language);
}
```

Careful: `..` moves the fields it uses. Here `language` (a `String`) moved into `my_settings`, so `default_settings.language` can't be used anymore. `volume` and `dark_mode` are `Copy`, so those still work.

## Tuple structs

A tuple struct has a name but no field names. It's useful to give a simple value its own type:

```rust
struct Color(u8, u8, u8);
struct Point(i32, i32);

fn main() {
    let red = Color(255, 0, 0);
    let origin = Point(0, 0);
    println!("red: {} {} {}", red.0, red.1, red.2);
    println!("origin: {} {}", origin.0, origin.1);
}
```

`Color` and `Point` are different types, even if both hold numbers. A function that wants a `Color` won't accept a `Point` by mistake.

There are also *unit-like structs* without any fields (`struct Marker;`). They become useful with traits later.

## Printing a struct

`println!("{}", user)` doesn't work for my own structs, because Rust doesn't know how they should look. For debugging, add `#[derive(Debug)]` and print with `{:?}` or `{:#?}`:

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect = Rectangle { width: 30, height: 50 };
    println!("{:?}", rect);  // on one line
    println!("{:#?}", rect); // nicely formatted over several lines
    dbg!(&rect);             // prints file, line and value (to stderr)
}
```

`#[derive(Debug)]` asks the compiler to write the printing code for me. I'll add it to almost every struct while learning.

## Structs and ownership

In the `User` struct I used `String` instead of `&str` on purpose. With `String`, the struct **owns** its data, and the data lives as long as the struct. Storing references in structs is possible, but needs lifetimes (Day 21).

## Functions that take structs

Pass a reference so the function doesn't take ownership:

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn area(rect: &Rectangle) -> u32 {
    rect.width * rect.height
}

fn main() {
    let rect = Rectangle { width: 30, height: 50 };
    println!("The area of {:?} is {}", rect, area(&rect));
}
```

Tomorrow this function moves *into* the struct as a method.

## Read more

- [Ch. 5.1 Defining and Instantiating Structs](https://doc.rust-lang.org/book/ch05-01-defining-structs.html)
- [Ch. 5.2 An Example Program Using Structs](https://doc.rust-lang.org/book/ch05-02-example-structs.html)

## Exercises: Day 10

### Exercises: Level 1

1. Define a struct `Book` with `title`, `author`, `pages` and `available`. Create two books and print their titles.
2. Add `#[derive(Debug)]` and print a book with `{:?}` and `{:#?}`.
3. Make a book `mut` and change `available` to `false`.
4. Create a tuple struct `Celsius(f64)` and print its value.

### Exercises: Level 2

1. Write `fn new_book(title: String, author: String, pages: u32) -> Book` using field init shorthand.
2. Create a second book from the first with struct update syntax, changing only the title. Which fields of the first book can you still use?
3. Write `fn is_long(book: &Book) -> bool` (more than 300 pages).
4. Create an array of 3 books and print the total number of pages with a loop.

### Exercises: Level 3

1. Create tuple structs `Meters(f64)` and `Feet(f64)` and a function `fn to_feet(m: Meters) -> Feet`. Try to pass a `Feet` to it and read the error.
2. Define a struct `Point { x: f64, y: f64 }` and a function that returns the distance between two points (hint: `.sqrt()`).

## Project: `movie-cards`

A small movie collection: each movie is a struct, and the program prints them as cards.

Everything goes in [`movie-cards/`](movie-cards/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](movie-cards/Cargo.toml)
- [`src/main.rs`](movie-cards/src/main.rs)

### Steps

1. [ ] `struct Movie { title: String, year: u16, minutes: u32, rating: Rating, watched: bool }` with `#[derive(Debug)]`
2. [ ] Tuple struct `struct Rating(u8);` for a rating from 1 to 10
3. [ ] `fn new_movie(title: &str, year: u16, minutes: u32) -> Movie` (not watched, rating 0)
4. [ ] Create at least 4 movies in an array, use struct update syntax for one of them
5. [ ] `fn print_card(movie: &Movie)` that prints a card with title, year, length in hours and minutes and a watched mark
6. [ ] Print the total watch time of all movies

### Expected output (roughly)

```text
+------------------------------+
| Inception (2010)             |
| 2 h 28 min   rating 9/10     |
| watched: yes                 |
+------------------------------+
...
Total: 9 h 41 min
```

### Bonus

Print the full array once with `{:#?}` and once with `dbg!` and compare the output.

### Checklist

- [ ] I used a normal struct and a tuple struct
- [ ] I used field init shorthand and struct update syntax
- [ ] My functions take `&Movie`, not `Movie`

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #21](https://github.com/yvanted17-byte/Rust-days/issues/21). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 09](../09_Day_Slices/09_slices.md) | [Overview](../README.md) | [Day 11 >>](../11_Day_Methods/11_methods.md)
