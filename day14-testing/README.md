# Day 14 – Writing Automated Tests

[⬅ Previous day](../day13-lifetimes/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day15-minigrep/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 11.1 How to Write Tests](https://doc.rust-lang.org/book/ch11-01-writing-tests.html)
- [Ch. 11.2 Running Tests](https://doc.rust-lang.org/book/ch11-02-running-tests.html)
- [Ch. 11.3 Test Organization](https://doc.rust-lang.org/book/ch11-03-test-organization.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Write unit tests with `#[test]`
- Use `assert!`, `assert_eq!`, `#[should_panic]`
- Write integration tests in `tests/`

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `#[cfg(test)] mod tests` | test code only compiled for tests |
| `cargo test` | runs all tests |
| `tests/ folder` | integration tests use your crate like a user |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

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

**What happens here:**

- `#[test]` marks a function as a test. Run all tests with `cargo test`.
- `assert_eq!(left, right)` – the test fails if they are not equal.
- `#[should_panic]` – the test passes only if the code crashes.
- `use super::*;` gives the test module access to the functions of the file.

## ✍️ 4. Quick practice (warm-up)

- [ ] Add 3 tests to your Day 7 grade book

## 🛠 5. Mini project: `tested-stack`

**Goal:** Build a Stack using TDD (test first, then code).

Create it inside this folder: `day14-testing/tested-stack/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `tested-stack/` and run `cargo run` when you have written code.

- [`Cargo.toml`](tested-stack/Cargo.toml)
- [`src/main.rs`](tested-stack/src/main.rs)
- [`src/lib.rs`](tested-stack/src/lib.rs)
- [`tests/stack_test.rs`](tested-stack/tests/stack_test.rs)

### Requirements (do them in this order)

1. [ ] Write the tests FIRST: new stack is empty, push increases len, pop returns last item, pop on empty returns None, peek does not remove
2. [ ] Then implement `struct Stack<T> { items: Vec<T> }` until all tests pass
3. [ ] Methods: new, push, pop, peek, len, is_empty
4. [ ] Add an integration test in `tests/stack_test.rs`
5. [ ] Use the stack to check balanced brackets: `fn balanced(s: &str) -> bool` + 5 tests

### Example of how it should look

```text
running 11 tests
test tests::pop_empty_returns_none ... ok
...
test result: ok. 11 passed
```

### ⭐ Bonus (only if you have time)

Go back to Day 10 and add tests to the directory logic.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] At least 10 tests pass
- [ ] I wrote tests before code
- [ ] I have an integration test
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 14 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day13-lifetimes/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day15-minigrep/README.md)
