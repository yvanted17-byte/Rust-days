# Day 14 - Writing Automated Tests

[← Day 13](../day13-lifetimes/README.md) | [Overview](../README.md) | [Day 15 →](../day15-minigrep/README.md)

**Time:** about 3 hours

## Reading

- [Ch. 11.1 How to Write Tests](https://doc.rust-lang.org/book/ch11-01-writing-tests.html)
- [Ch. 11.2 Running Tests](https://doc.rust-lang.org/book/ch11-02-running-tests.html)
- [Ch. 11.3 Test Organization](https://doc.rust-lang.org/book/ch11-03-test-organization.html)

## Goals

- Write unit tests with `#[test]`
- Use `assert!`, `assert_eq!`, `#[should_panic]`
- Write integration tests in `tests/`

## Key ideas

| Concept | Meaning |
|---|---|
| `#[cfg(test)] mod tests` | test code only compiled for tests |
| `cargo test` | runs all tests |
| `tests/` folder | integration tests use your crate like a user |

## Example

```rust
pub fn add(a: i32, b: i32) -> i32 { a + b }

#[cfg(test)]                 // only compiled for `cargo test`
mod tests {
    use super::*;            // use the code from the file above

    #[test]
    fn adds_two_numbers() {
        assert_eq!(add(2, 3), 5);
    }

    #[test]
    #[should_panic]
    fn index_out_of_range_panics() {
        let v: Vec<i32> = Vec::new();
        let _ = v[0];
    }
}
```

- `#[test]` marks a function as a test. Run all tests with `cargo test`.
- `assert_eq!(left, right)`: the test fails if they are not equal.
- `#[should_panic]`: the test passes only if the code crashes.
- `use super::*;` gives the test module access to the functions of the file.

## Warm-up

- [ ] Add 3 tests to your Day 07 grade book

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

Go back to Day 10 and add tests to the directory logic.

## Checklist

- [ ] At least 10 tests pass
- [ ] I wrote tests before code
- [ ] I have an integration test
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

[← Day 13](../day13-lifetimes/README.md) | [Overview](../README.md) | [Day 15 →](../day15-minigrep/README.md)
