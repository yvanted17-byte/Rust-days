# Day 13 – Lifetimes

[⬅ Previous day](../day12-generics-traits/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day14-testing/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 10.3 Validating References with Lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Understand why lifetimes exist
- Write lifetime annotations on functions and structs
- Know the lifetime elision rules

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `'a` | a name for 'how long a reference is valid' |
| `Elision` | the compiler often guesses lifetimes for you |
| `'static` | lives for the whole program, e.g. string literals |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

struct Highlighter<'a> {
    text: &'a str,               // borrows text, doesn't own it
}

impl<'a> Highlighter<'a> {
    fn first_line(&self) -> &'a str {
        self.text.lines().next().unwrap_or("")
    }
}

fn main() {
    let poem = String::from("rust is fast\nrust is safe");
    let h = Highlighter { text: &poem };
    println!("{}", h.first_line());
    println!("{}", longest("abc", "hello"));
}
```

**What happens here:**

- `'a` is a **lifetime name**. It says: 'the result lives as long as the inputs'.
- Rust uses this to guarantee a reference is never used after its data is gone.
- A struct that holds a reference needs a lifetime: `Highlighter<'a>`.
- Usually the compiler figures lifetimes out alone (*elision*); you only write them when it can't.

## ✍️ 4. Quick practice (warm-up)

- [ ] Write `longest<'a>(x: &'a str, y: &'a str) -> &'a str`
- [ ] Break it with an inner scope and read the error

## 🛠 5. Mini project: `text-highlighter`

**Goal:** Find and highlight words in a text without copying.

Create it inside this folder: `day13-lifetimes/text-highlighter/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `text-highlighter/` and run `cargo run` when you have written code.

- [`Cargo.toml`](text-highlighter/Cargo.toml)
- [`src/main.rs`](text-highlighter/src/main.rs)

### Requirements (do them in this order)

1. [ ] `struct Highlighter<'a> { text: &'a str }`
2. [ ] Method `find_all(&self, word: &str) -> Vec<&'a str>` returning the lines that contain the word
3. [ ] Method `first_sentence(&self) -> &'a str`
4. [ ] Print matching lines with the word in `[brackets]` (this one may create new Strings)
5. [ ] Write a comment above each lifetime explaining it

### Example of how it should look

```text
Search: rust
[rust] is fast
I like [rust] a lot
```

### ⭐ Bonus (only if you have time)

Function `longest_line<'a>(text: &'a str) -> &'a str`.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I can explain what `'a` means in one sentence
- [ ] My struct holds a reference
- [ ] I fixed at least one lifetime error myself
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 13 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day12-generics-traits/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day14-testing/README.md)
