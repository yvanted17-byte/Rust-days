# 30 Days Of Rust: Day 02 - Guessing Game

[<< Day 01](../01_Day_Introduction/01_introduction.md) | [Overview](../README.md) | [Day 03 >>](../03_Day_Variables/03_variables.md)

- [A real program on day 2](#a-real-program-on-day-2)
- [Reading input](#reading-input)
- [Using a crate](#using-a-crate)
- [Comparing numbers](#comparing-numbers)
- [Looping and handling bad input](#looping-and-handling-bad-input)
- [Read more](#read-more)
- [Exercises: Day 02](#exercises-day-02)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: guess-plus](#project-guess-plus)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## A real program on day 2

The Rust book jumps right into a small game: the computer picks a secret number and I have to guess it. It uses many things that only get explained properly later (variables, `match`, loops, crates). That's on purpose. Today is about seeing how a real Rust program fits together. The details come in the next days.

## Reading input

To read what the user types, we use the standard library module `std::io`:

```rust
use std::io;

fn main() {
    println!("Please type your guess:");

    let mut guess = String::new();

    io::stdin()
        .read_line(&mut guess)
        .expect("Failed to read line");

    println!("You guessed: {guess}");
}
```

Line by line:

- `use std::io;` brings the input/output module into scope, so I can write `io::stdin()` instead of `std::io::stdin()`.
- `let mut guess = String::new();` creates an empty, growable text. `mut` means the variable can change. Without `mut`, Rust doesn't allow changes.
- `io::stdin().read_line(&mut guess)` reads one line from the keyboard and appends it to `guess`. The `&mut` gives the function permission to change `guess` (more on Day 08).
- `.expect("...")` handles a possible error: if reading fails, the program stops with that message. Good enough for now.

One detail: `read_line` keeps the line ending at the end of the text. If I type `42` and press Enter, `guess` may contain `"42\n"`.

## Using a crate

Rust's standard library has no random number generator. For that we use a **crate**, which is Rust's word for a library. Crates are downloaded from [crates.io](https://crates.io).

Add the `rand` crate to the project:

```bash
cargo add rand
```

This adds a line under `[dependencies]` in `Cargo.toml`, something like `rand = "0.10.1"`. The next `cargo build` downloads and compiles it. `Cargo.lock` remembers the exact versions, so the project builds the same way next time.

Now we can create a secret number:

```rust
use rand::RngExt;

fn main() {
    let secret_number = rand::rng().random_range(1..=100);
    println!("The secret number is: {secret_number}");
}
```

- `use rand::RngExt;` brings in the trait that gives us the `random_range` method. Traits come on Day 20, for now: without this line the method isn't found.
- `rand::rng()` gives a random number generator.
- `1..=100` is a range from 1 to 100, including 100.

## Comparing numbers

The guess is text, the secret number is a number. We have to convert first:

```rust
let guess = String::from("42\n"); // pretend the user typed 42
let guess: u32 = guess.trim().parse().expect("Please type a number!");
```

- `.trim()` removes whitespace (such as spaces and newlines) from both ends.
- `.parse()` turns text into a number. `: u32` tells Rust which kind of number we want (a positive whole number).
- Reusing the name `guess` is called *shadowing*: the new number `guess` replaces the old text `guess`.

Then we compare with `match`:

```rust
use std::cmp::Ordering;

fn main() {
    let guess: u32 = 50;
    let secret_number: u32 = 42;

    match guess.cmp(&secret_number) {
        Ordering::Less => println!("Too small!"),
        Ordering::Greater => println!("Too big!"),
        Ordering::Equal => println!("You win!"),
    }
}
```

- `guess.cmp(&secret_number)` compares two values and returns an `Ordering`: `Less`, `Greater` or `Equal`.
- `match` checks which one it is and runs the code after the matching `=>`. Each possible case is called an *arm*.
- Rust checks that every case is handled. If I forget `Equal`, the code doesn't compile.

## Looping and handling bad input

The full game repeats until the user wins. `loop` repeats forever, `break` leaves the loop:

```rust
use rand::RngExt;
use std::cmp::Ordering;
use std::io;

fn main() {
    println!("Guess the number!");

    let secret_number = rand::rng().random_range(1..=100);

    loop {
        println!("Please input your guess.");

        let mut guess = String::new();
        io::stdin()
            .read_line(&mut guess)
            .expect("Failed to read line");

        let guess: u32 = match guess.trim().parse() {
            Ok(num) => num,
            Err(_) => continue,
        };

        match guess.cmp(&secret_number) {
            Ordering::Less => println!("Too small!"),
            Ordering::Greater => println!("Too big!"),
            Ordering::Equal => {
                println!("You win!");
                break;
            }
        }
    }
}
```

- `parse()` returns a `Result`: either `Ok(number)` or `Err(error)`.
- Instead of `.expect` (which would crash on `abc`), we `match` on the result. `Ok(num) => num` uses the number, `Err(_) => continue` jumps back to the start of the loop. `_` means "I don't care what the error is".
- When the guess is right, `break` ends the loop and the program finishes.

## Read more

- [Ch. 2 Programming a Guessing Game](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html)

## Exercises: Day 02

### Exercises: Level 1

1. Type the full guessing game from this lesson in a new project and play it.
2. Remove `mut` from `let mut guess` and read the compiler error.
3. Print the secret number at the start so testing is faster, then remove that line again.
4. Change the range to 1 to 10.

### Exercises: Level 2

1. Ask for the user's name first and greet them with it before the game starts.
2. Make the program print `Please type a number!` when parsing fails, instead of silently continuing.
3. Look at your `Cargo.toml` after `cargo add rand`. What changed? What's in `Cargo.lock`?

### Exercises: Level 3

1. Make the game say `Very close!` when the guess is only 1 or 2 away from the secret number.
2. Read two numbers from the user and print which one is bigger, using `cmp` and `match`.

## Project: `guess-plus`

The guessing game from the book, but better: difficulty levels, an attempt limit and a replay option.

Everything goes in [`guess-plus/`](guess-plus/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](guess-plus/Cargo.toml)
- [`src/main.rs`](guess-plus/src/main.rs)

### Steps

1. [ ] Ask for a difficulty: 1 = numbers 1-10, 2 = 1-100, 3 = 1-1000
2. [ ] Count the attempts and print them when the user wins
3. [ ] If the input is not a number, print `Please type a number!` and continue (no crash)
4. [ ] Give a limit of attempts (e.g. 5, 7, 10 by difficulty); print `Game over, the number was X` when it is reached
5. [ ] At the end ask `Play again? (y/n)`

### Expected output (roughly)

```text
Choose difficulty (1-3): 2
Guess: 50
Too big!
Guess: abc
Please type a number!
Guess: 25
You win in 2 attempts!
Play again? (y/n): n
```

### Bonus

Save the best score (fewest attempts) while the program runs and print it each round.

### Checklist

- [ ] I understand why `guess` needs `mut`
- [ ] I can add a crate to Cargo.toml
- [ ] I can explain what `match` does

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #13](https://github.com/yvanted17-byte/Rust-days/issues/13). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 01](../01_Day_Introduction/01_introduction.md) | [Overview](../README.md) | [Day 03 >>](../03_Day_Variables/03_variables.md)
