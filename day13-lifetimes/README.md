# Day 13 - Lifetimes

[← Day 12](../day12-generics-traits/README.md) | [Overview](../README.md) | [Day 14 →](../day14-testing/README.md)

**Time:** about 3 hours

## Reading

- [Ch. 10.3 Validating References with Lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)

## Goals

- Understand why lifetimes exist
- Write lifetime annotations on functions and structs
- Know the lifetime elision rules

## Key ideas

| Concept | Meaning |
|---|---|
| `'a` | a name for 'how long a reference is valid' |
| Elision | the compiler often guesses lifetimes for you |
| `'static` | lives for the whole program, e.g. string literals |

## Example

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

- `'a` is a lifetime name. It says: 'the result lives as long as the inputs'.
- Rust uses this to guarantee a reference is never used after its data is gone.
- A struct that holds a reference needs a lifetime: `Highlighter<'a>`.
- Usually the compiler figures lifetimes out alone (*elision*); you only write them when it can't.

## Warm-up

- [ ] Write `longest<'a>(x: &'a str, y: &'a str) -> &'a str`
- [ ] Break it with an inner scope and read the error

## Project: `text-highlighter`

Find and highlight words in a text without copying the text.

Everything goes in [`text-highlighter/`](text-highlighter/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](text-highlighter/Cargo.toml)
- [`src/main.rs`](text-highlighter/src/main.rs)

### Steps

1. [ ] `struct Highlighter<'a> { text: &'a str }`
2. [ ] Method `find_all(&self, word: &str) -> Vec<&'a str>` returning the lines that contain the word
3. [ ] Method `first_sentence(&self) -> &'a str`
4. [ ] Print matching lines with the word in `[brackets]` (this one may create new Strings)
5. [ ] Write a comment above each lifetime explaining it

### Expected output (roughly)

```text
Search: rust
[rust] is fast
I like [rust] a lot
```

### Bonus

Function `longest_line<'a>(text: &'a str) -> &'a str`.

## Checklist

- [ ] I can explain what `'a` means in one sentence
- [ ] My struct holds a reference
- [ ] I fixed at least one lifetime error myself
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

[← Day 12](../day12-generics-traits/README.md) | [Overview](../README.md) | [Day 14 →](../day14-testing/README.md)
