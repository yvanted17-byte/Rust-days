# 30 Days Of Rust: Day 22 - Testing

[<< Day 21](../21_Day_Lifetimes/21_lifetimes.md) | [Overview](../README.md) | [Day 23 >>](../23_Day_Minigrep/23_minigrep.md)

- [Why write tests?](#why-write-tests)
- [The first test](#the-first-test)
- [Assertion macros](#assertion-macros)
- [Testing that code panics](#testing-that-code-panics)
- [Tests that return Result](#tests-that-return-result)
- [Running tests](#running-tests)
- [Unit tests and integration tests](#unit-tests-and-integration-tests)
- [TDD: test first](#tdd-test-first)
- [What makes a good test](#what-makes-a-good-test)
- [Read more](#read-more)
- [Exercises: Day 22](#exercises-day-22)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: tested-stack](#project-tested-stack)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Why write tests?

The compiler checks types and borrowing, but it can't check that my code does the **right thing**. `add(2, 2)` returning `5` compiles fine. Tests are small functions that run my code and check the result automatically. Once written, they run in a second, every time I change something.

## The first test

`cargo new adder --lib` creates a library with a test already in it. A test is a function with `#[test]` above it:

```rust
pub fn add(left: u64, right: u64) -> u64 {
    left + right
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn it_works() {
        let result = add(2, 2);
        assert_eq!(result, 4);
    }
}
```

Run all tests with:

```bash
cargo test
```

- `#[test]` marks a function as a test.
- `#[cfg(test)]` means the `tests` module is only compiled when running tests, not in the normal program.
- `use super::*;` brings everything from the parent module (my code) into the test module.
- A test **passes** if it finishes, and **fails** if it panics.

## Assertion macros

| Macro | Fails when |
|---|---|
| `assert!(condition)` | the condition is `false` |
| `assert_eq!(left, right)` | the two values are not equal |
| `assert_ne!(left, right)` | the two values are equal |

```rust
fn is_even(n: i32) -> bool {
    n % 2 == 0
}

fn greet(name: &str) -> String {
    format!("Hello, {name}!")
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn four_is_even() {
        assert!(is_even(4));
    }

    #[test]
    fn three_is_not_even() {
        assert!(!is_even(3));
    }

    #[test]
    fn greeting_contains_name() {
        let result = greet("Lea");
        assert!(result.contains("Lea"), "greeting was `{result}`");
    }
}
```

Everything after the condition is a custom message that's shown when the test fails. For `assert_eq!` and `assert_ne!` the values must implement `PartialEq` and `Debug`, so the failure message can print them.

## Testing that code panics

`#[should_panic]` makes a test pass only if the code panics:

```rust
pub struct Guess {
    value: i32,
}

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 || value > 100 {
            panic!("Guess must be between 1 and 100, got {value}");
        }
        Guess { value }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    #[should_panic(expected = "between 1 and 100")]
    fn greater_than_100() {
        Guess::new(200);
    }
}
```

`expected = "..."` checks that the panic message contains that text, so the test doesn't pass by accident because of a different panic.

## Tests that return Result

Tests can return `Result` and use `?`:

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn parse_works() -> Result<(), std::num::ParseIntError> {
        let n: i32 = "42".parse()?;
        assert_eq!(n, 42);
        Ok(())
    }
}
```

## Running tests

```bash
cargo test                  # run all tests
cargo test greeting         # only tests with "greeting" in their name
cargo test -- --nocapture   # also show println! output from passing tests
cargo test -- --test-threads=1  # run one after another instead of in parallel
```

A test can be skipped unless asked for with `#[ignore]`, and run with `cargo test -- --ignored`. Useful for slow tests.

## Unit tests and integration tests

- **Unit tests** live in the same file as the code, in the `#[cfg(test)] mod tests` module. They can test private functions too.
- **Integration tests** live in a `tests/` folder next to `src/`. Each file there is a separate crate that uses my library from outside, like a real user would. They only see `pub` items.

```text
adder/
├── Cargo.toml
├── src/
│   └── lib.rs
└── tests/
    └── integration_test.rs
```

`tests/integration_test.rs`:

```text
use adder::add;

#[test]
fn adds_two() {
    assert_eq!(add(2, 2), 4);
}
```

No `#[cfg(test)]` is needed there, Cargo only compiles the `tests/` folder for `cargo test`. Integration tests only work for library crates (`src/lib.rs`). That's one more reason to keep the logic in `lib.rs` and `main.rs` small.

## TDD: test first

*Test-driven development* turns the order around:

1. Write a test for something that doesn't exist yet. It fails (it doesn't even compile).
2. Write just enough code to make it pass.
3. Clean up the code, and run the tests to check nothing broke.
4. Repeat with the next small feature.

It feels slow at first, but it forces me to think about what a function should do before writing it, and I end up with tests for everything.

## What makes a good test

- one test checks one thing, and the name says what (`pop_on_empty_returns_none`)
- test the edge cases: empty input, zero, negative numbers, the last element
- tests must not depend on each other or on the order they run in

## Read more

- [Ch. 11.1 How to Write Tests](https://doc.rust-lang.org/book/ch11-01-writing-tests.html)
- [Ch. 11.2 Controlling How Tests Are Run](https://doc.rust-lang.org/book/ch11-02-running-tests.html)
- [Ch. 11.3 Test Organization](https://doc.rust-lang.org/book/ch11-03-test-organization.html)

## Exercises: Day 22

### Exercises: Level 1

1. Create a library with `cargo new math_lib --lib` and run `cargo test`.
2. Write a function `square(n: i32) -> i32` and three tests for it (positive, negative, zero).
3. Change a test so it fails on purpose and read the output.
4. Use `assert!` with a custom message.

### Exercises: Level 2

1. Write `fn is_leap_year(year: u32) -> bool` with tests for 2000, 1900, 2024 and 2023.
2. Write a function that panics for negative input and a `#[should_panic]` test for it.
3. Add an integration test in `tests/` that uses one of your `pub` functions.

### Exercises: Level 3

1. Use TDD to write `fn fizzbuzz(n: u32) -> String`: first all tests (1, 3, 5, 15), then the code.
2. Go back to a project from an earlier day and add at least 3 tests.

## Project: `tested-stack`

A stack built with TDD: write the test first, then the code that makes it pass.

Everything goes in [`tested-stack/`](tested-stack/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](tested-stack/Cargo.toml)
- [`src/main.rs`](tested-stack/src/main.rs)
- [`src/lib.rs`](tested-stack/src/lib.rs)
- [`tests/stack_test.rs`](tested-stack/tests/stack_test.rs)

### Steps

1. [ ] Write the tests FIRST: new stack is empty, push increases len, pop returns last item, pop on empty returns None, peek does not remove
2. [ ] Then implement `struct Stack<T> { items: Vec<T> }` until all tests pass
3. [ ] Methods: new, push, pop, peek, len, is_empty
4. [ ] Add an integration test in `tests/stack_test.rs`
5. [ ] Use the stack to check balanced brackets: `fn balanced(s: &str) -> bool` + 5 tests

### Expected output (roughly)

```text
running 11 tests
test tests::pop_empty_returns_none ... ok
...
test result: ok. 11 passed
```

### Bonus

Go back to Day 17 and add tests to the directory logic.

### Checklist

- [ ] At least 10 tests pass
- [ ] I wrote tests before code
- [ ] I have an integration test

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #33](https://github.com/yvanted17-byte/Rust-days/issues/33). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 21](../21_Day_Lifetimes/21_lifetimes.md) | [Overview](../README.md) | [Day 23 >>](../23_Day_Minigrep/23_minigrep.md)
