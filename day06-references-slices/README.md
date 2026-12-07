# Day 06 – References, Borrowing and Slices

[⬅ Previous day](../day05-ownership/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day07-structs/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 4.2 References and Borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)
- [Ch. 4.3 The Slice Type](https://doc.rust-lang.org/book/ch04-03-slices.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Borrow with `&` and `&mut`
- Know the borrowing rules
- Use string slices `&str`

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `&T` | many readers at the same time |
| `&mut T` | only ONE writer and no readers at the same time |
| `Dangling reference` | Rust forbids references to dropped data |
| `&str` | a view into part of a String |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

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

**What happens here:**

- `&text` – *borrow*: the function may read the value but does not own it.
- `&mut text` – mutable borrow: the function may change it. Only ONE at a time.
- `&str` – a *slice*: a view into part of a string. `&s[..i]` = from start to position i.
- `*s = ...` – the `*` means 'the value behind the reference'.

## ✍️ 4. Quick practice (warm-up)

- [ ] Write `fn len(s: &String) -> usize`
- [ ] Write `fn add_world(s: &mut String)`

## 🛠 5. Mini project: `text-stats`

**Goal:** Analyse a sentence WITHOUT cloning anything.

Create it inside this folder: `day06-references-slices/text-stats/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `text-stats/` and run `cargo run` when you have written code.

- [`Cargo.toml`](text-stats/Cargo.toml)
- [`src/main.rs`](text-stats/src/main.rs)

### Requirements (do them in this order)

1. [ ] Read one line of text from the user
2. [ ] `fn first_word(s: &str) -> &str`
3. [ ] `fn longest_word(s: &str) -> &str`
4. [ ] `fn count_vowels(s: &str) -> usize`
5. [ ] `fn shout(s: &mut String)` that makes the text uppercase in place
6. [ ] Rule: no `.clone()` allowed in the whole project

### Example of how it should look

```text
Text: rust makes memory safe
First word: rust
Longest word: memory
Vowels: 7
Shout: RUST MAKES MEMORY SAFE
```

### ⭐ Bonus (only if you have time)

`fn last_word(s: &str) -> &str` and `fn word_count(s: &str) -> usize`.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] No `.clone()` in my code
- [ ] I can explain why two `&mut` at once is forbidden
- [ ] I know why `&str` parameters are better than `&String`
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 06 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day05-ownership/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day07-structs/README.md)
