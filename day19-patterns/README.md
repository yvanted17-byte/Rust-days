# Day 19 – Patterns and Matching (deep dive)

[⬅ Previous day](../day18-concurrency/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day20-final-project/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 18.1 Where Patterns Can Be Used](https://doc.rust-lang.org/book/ch18-01-all-the-places-for-patterns.html)
- [Ch. 18.3 Pattern Syntax](https://doc.rust-lang.org/book/ch18-03-pattern-syntax.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Destructure structs, enums, tuples
- Use guards, ranges and `@` bindings
- Use `while let` and `let else`

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `Destructuring` | `let Point { x, y } = p;` |
| `Match guard` | `Some(n) if n > 5 =>` |
| `@ binding` | `id @ 3..=7 =>` |
| `let else` | `let Some(x) = opt else { return; };` |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
fn main() {
    let input = "add 2 3";
    let words: Vec<&str> = input.split_whitespace().collect();

    match words.as_slice() {
        ["add", a, b] => {
            let (Ok(x), Ok(y)) = (a.parse::<i32>(), b.parse::<i32>()) else {
                println!("numbers please"); return;
            };
            println!("{}", x + y);
        }
        ["echo", rest @ ..] => println!("{}", rest.join(" ")),
        [] => println!("empty"),
        _ => println!("unknown command"),
    }

    let age = 15;
    match age {
        0..=12 => println!("child"),
        n @ 13..=17 => println!("teen ({n})"),
        _ => println!("adult"),
    }
}
```

**What happens here:**

- You can match on a **slice**: `["add", a, b]` = exactly 3 words, the first is `add`.
- `rest @ ..` – bind 'all remaining elements' to the name `rest`.
- `let ... else { ... }` – if the pattern doesn't match, run the else block (which must leave the function).
- `0..=12` matches a range; `n @ 13..=17` matches AND keeps the value in `n`.

## ✍️ 4. Quick practice (warm-up)

- [ ] Match a tuple `(i32, i32)` and print which quadrant it is in

## 🛠 5. Mini project: `command-shell`

**Goal:** A tiny shell that understands commands using patterns.

Create it inside this folder: `day19-patterns/command-shell/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `command-shell/` and run `cargo run` when you have written code.

- [`Cargo.toml`](command-shell/Cargo.toml)
- [`src/main.rs`](command-shell/src/main.rs)

### Requirements (do them in this order)

1. [ ] Split input into words and match on a slice: `["add", a, b]`, `["greet", name]`, `["echo", rest @ ..]`, `["exit"]`, `[]`
2. [ ] `age <n>`: use ranges 0..=12 child, 13..=17 teen, 18.. adult
3. [ ] `point x y`: print which quadrant, using guards
4. [ ] Use `while let` for the input loop
5. [ ] Unknown command → `_` arm

### Example of how it should look

```text
> add 2 3
5
> echo hello rust world
hello rust world
> age 15
teen
```

### ⭐ Bonus (only if you have time)

Command history: `history` lists previous commands.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I matched on slices
- [ ] I used a guard and an @ binding
- [ ] I used `let else` or `while let`
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 19 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day18-concurrency/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day20-final-project/README.md)
