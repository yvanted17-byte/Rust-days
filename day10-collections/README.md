# Day 10 – Common Collections: Vec, String, HashMap

[⬅ Previous day](../day09-modules-crates/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day11-error-handling/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 8.1 Vectors](https://doc.rust-lang.org/book/ch08-01-vectors.html)
- [Ch. 8.2 Strings](https://doc.rust-lang.org/book/ch08-02-strings.html)
- [Ch. 8.3 Hash Maps](https://doc.rust-lang.org/book/ch08-03-hash-maps.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Add, read, iterate over vectors
- Understand why strings are UTF-8 and why indexing is forbidden
- Use HashMap with `entry().or_insert()`

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `Vec<T>` | growable list |
| `v.get(i)` | returns Option – safer than `v[i]` |
| `String vs &str` | owned vs borrowed text |
| `HashMap entry API` | `*map.entry(k).or_insert(0) += 1;` |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
use std::collections::HashMap;

fn main() {
    let mut v: Vec<i32> = vec![3, 1, 2];
    v.push(4);
    v.sort();
    match v.get(10) {                // safe access
        Some(x) => println!("{x}"),
        None => println!("no element 10"),
    }

    let text = "the cat and the dog";
    let mut counts: HashMap<&str, u32> = HashMap::new();
    for word in text.split_whitespace() {
        *counts.entry(word).or_insert(0) += 1;
    }
    println!("{:?}", counts);        // {"the": 2, "cat": 1, ...}
}
```

**What happens here:**

- `Vec` = a list that can grow. `vec![...]` creates one quickly.
- `v.get(i)` returns `Option` – no crash if the index doesn't exist (`v[i]` would crash).
- `HashMap` stores key → value pairs.
- `entry(word).or_insert(0)` – 'give me the value for this word, or insert 0 if it's new'. `*... += 1` increases it.

## ✍️ 4. Quick practice (warm-up)

- [ ] Median and mode of a list of numbers (book exercise)

## 🛠 5. Mini project: `employee-directory`

**Goal:** The book's company directory exercise, done properly.

Create it inside this folder: `day10-collections/employee-directory/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `employee-directory/` and run `cargo run` when you have written code.

- [`Cargo.toml`](employee-directory/Cargo.toml)
- [`src/main.rs`](employee-directory/src/main.rs)

### Requirements (do them in this order)

1. [ ] Commands: `Add Sally to Engineering`, `List Engineering`, `List all`, `Remove Sally from Engineering`, `Quit`
2. [ ] Store data in `HashMap<String, Vec<String>>`
3. [ ] `List` prints names sorted alphabetically
4. [ ] `List all` prints departments sorted, each with its people
5. [ ] Unknown command → helpful message

### Example of how it should look

```text
> Add Sally to Engineering
> Add Amir to Sales
> List all
Engineering: Sally
Sales: Amir
```

### ⭐ Bonus (only if you have time)

Word frequency mode: `Count <sentence>` prints each word and how often it appears.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I used `entry().or_insert()`
- [ ] I used `.get()` instead of `[ ]` where data might be missing
- [ ] I sorted with `.sort()`
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 10 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day09-modules-crates/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day11-error-handling/README.md)
