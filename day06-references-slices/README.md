# Day 06 - References, Borrowing and Slices

[← Day 05](../day05-ownership/README.md) | [Overview](../README.md) | [Day 07 →](../day07-structs/README.md)

**Time:** about 3 hours

## Reading

- [Ch. 4.2 References and Borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)
- [Ch. 4.3 The Slice Type](https://doc.rust-lang.org/book/ch04-03-slices.html)

## Goals

- Borrow with `&` and `&mut`
- Know the borrowing rules
- Use string slices `&str`

## Key ideas

| Concept | Meaning |
|---|---|
| `&T` | many readers at the same time |
| `&mut T` | only ONE writer and no readers at the same time |
| Dangling reference | Rust forbids references to dropped data |
| `&str` | a view into part of a String |

## Example

```rust
fn first_word(s: &str) -> &str {
    for (i, ch) in s.char_indices() {
        if ch == ' ' {
            return &s[..i];        // slice from start to the space
        }
    }
    s                              // no space: whole text is one word
}

fn shout(s: &mut String) {
    *s = s.to_uppercase();         // change the original
}

fn main() {
    let mut text = String::from("hello world");
    let w = first_word(&text);     // borrow (read only)
    println!("{w}");
    shout(&mut text);              // borrow (can change)
    println!("{text}");
}
```

- `&text` is a *borrow*. The function can read the value but doesn't own it.
- `&mut text` is a mutable borrow. The function can change the value, but only ONE mutable borrow can exist at a time.
- `&str` is a *slice*, a view into part of a string. `&s[..i]` means from the start up to position i.
- `*s = ...`: the `*` means 'the value behind the reference'.

## Warm-up

- [ ] Write `fn len(s: &String) -> usize`
- [ ] Write `fn add_world(s: &mut String)`

## Project: `text-stats`

Analyse a sentence without cloning anything. Only borrowing is allowed.

Everything goes in [`text-stats/`](text-stats/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](text-stats/Cargo.toml)
- [`src/main.rs`](text-stats/src/main.rs)

### Steps

1. [ ] Read one line of text from the user
2. [ ] `fn first_word(s: &str) -> &str`
3. [ ] `fn longest_word(s: &str) -> &str`
4. [ ] `fn count_vowels(s: &str) -> usize`
5. [ ] `fn shout(s: &mut String)` that makes the text uppercase in place
6. [ ] Rule: no `.clone()` allowed in the whole project

### Expected output (roughly)

```text
Text: rust makes memory safe
First word: rust
Longest word: memory
Vowels: 7
Shout: RUST MAKES MEMORY SAFE
```

### Bonus

`fn last_word(s: &str) -> &str` and `fn word_count(s: &str) -> usize`.

## Checklist

- [ ] No `.clone()` in my code
- [ ] I can explain why two `&mut` at once is forbidden
- [ ] I know why `&str` parameters are better than `&String`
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

[← Day 05](../day05-ownership/README.md) | [Overview](../README.md) | [Day 07 →](../day07-structs/README.md)
