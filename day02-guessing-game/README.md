# Day 02 - Programming a Guessing Game

[← Day 01](../day01-setup-hello-cargo/README.md) | [Overview](../README.md) | [Day 03 →](../day03-variables-types-functions/README.md)

**Time:** 2-3 hours

## Reading

- [Ch. 2 Guessing Game](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html)

## Goals

- Read user input
- Use an external crate (`rand`)
- Compare values with `match` and loop with `loop`

## Key ideas

| Concept | Meaning |
|---|---|
| `let / let mut` | variables are immutable unless you write `mut` |
| `String::new()` and `read_line` | read text from the keyboard |
| `parse::<u32>()` | turn text into a number |
| `match` + `Ordering` | react to Less / Greater / Equal |
| `[dependencies]` in `Cargo.toml` | how to add a crate |

## Example

```rust
use std::io;

fn main() {
    let mut guess = String::new();          // empty, changeable text
    io::stdin()
        .read_line(&mut guess)              // read keyboard into guess
        .expect("Failed to read line");

    let guess: u32 = match guess.trim().parse() {
        Ok(num) => num,                     // it was a number
        Err(_) => {
            println!("Please type a number!");
            return;
        }
    };
    println!("You guessed: {guess}");
}
```

- `use std::io;`: brings the input/output library into scope.
- `let mut`: `mut` means the value may change. Without it Rust refuses changes.
- `.trim()` removes the Enter key (`\n`) at the end; `.parse()` tries to turn text into a number.
- `match` checks the result: `Ok(num)` = success, `Err(_)` = failure (`_` means 'I don't care what the error is').
- `let guess: u32 = ...` is called *shadowing*. A new variable `guess` (a number) replaces the old one (text).

## Warm-up

- [ ] Type the book's guessing game yourself (do not copy-paste)
- [ ] Break it on purpose (type letters) and read the error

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

## Checklist

- [ ] I understand why `guess` needs `mut`
- [ ] I can add a crate to Cargo.toml
- [ ] I can explain what `match` does
- [ ] I can explain today's topic out loud in 2 minutes (presenting practice)
- [ ] Code is committed and pushed

## My notes

**Finished on:**

**What I learned (in my own words):**

- 

**What was hard:**

- 

**Open questions:**

- 

---

[← Day 01](../day01-setup-hello-cargo/README.md) | [Overview](../README.md) | [Day 03 →](../day03-variables-types-functions/README.md)
