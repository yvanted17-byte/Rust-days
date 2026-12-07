# Day 02 – Programming a Guessing Game

[⬅ Previous day](../day01-setup-hello-cargo/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day03-variables-types-functions/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 2 Guessing Game](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Read user input
- Use an external crate (`rand`)
- Compare values with `match` and loop with `loop`

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `let / let mut` | variables are immutable unless you write `mut` |
| `String::new() and read_line` | read text from the keyboard |
| `parse::<u32>()` | turn text into a number |
| `match + Ordering` | react to Less / Greater / Equal |
| `Cargo.toml [dependencies]` | how to add a crate |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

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

**What happens here:**

- `use std::io;` – brings the input/output library into scope.
- `let mut` – `mut` means the value may change. Without it Rust refuses changes.
- `.trim()` removes the Enter key (`\n`) at the end; `.parse()` tries to turn text into a number.
- `match` checks the result: `Ok(num)` = success, `Err(_)` = failure (`_` means 'I don't care what the error is').
- `let guess: u32 = ...` – *shadowing*: a new variable `guess` (number) replaces the old one (text).

## ✍️ 4. Quick practice (warm-up)

- [ ] Type the book's guessing game yourself (do not copy-paste)
- [ ] Break it on purpose (type letters) and read the error

## 🛠 5. Mini project: `guess-plus`

**Goal:** An improved guessing game.

Create it inside this folder: `day02-guessing-game/guess-plus/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `guess-plus/` and run `cargo run` when you have written code.

- [`Cargo.toml`](guess-plus/Cargo.toml)
- [`src/main.rs`](guess-plus/src/main.rs)

### Requirements (do them in this order)

1. [ ] Ask for a difficulty: 1 = numbers 1-10, 2 = 1-100, 3 = 1-1000
2. [ ] Count the attempts and print them when the user wins
3. [ ] If the input is not a number, print `Please type a number!` and continue (no crash)
4. [ ] Give a limit of attempts (e.g. 5, 7, 10 by difficulty); print `Game over, the number was X` when it is reached
5. [ ] At the end ask `Play again? (y/n)`

### Example of how it should look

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

### ⭐ Bonus (only if you have time)

Save the best score (fewest attempts) while the program runs and print it each round.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I understand why `guess` needs `mut`
- [ ] I can add a crate to Cargo.toml
- [ ] I can explain what `match` does
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 02 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day01-setup-hello-cargo/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day03-variables-types-functions/README.md)
