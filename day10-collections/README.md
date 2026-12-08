# Day 10 - Common Collections: Vec, String, HashMap

[← Day 09](../day09-modules-crates/README.md) | [Overview](../README.md) | [Day 11 →](../day11-error-handling/README.md)

**Time:** about 3 hours

## Reading

- [Ch. 8.1 Vectors](https://doc.rust-lang.org/book/ch08-01-vectors.html)
- [Ch. 8.2 Strings](https://doc.rust-lang.org/book/ch08-02-strings.html)
- [Ch. 8.3 Hash Maps](https://doc.rust-lang.org/book/ch08-03-hash-maps.html)

## Goals

- Add, read, iterate over vectors
- Understand why strings are UTF-8 and why indexing is forbidden
- Use HashMap with `entry().or_insert()`

## Key ideas

| Concept | Meaning |
|---|---|
| `Vec<T>` | growable list |
| `v.get(i)` | returns an `Option`, safer than `v[i]` |
| `String` vs `&str` | owned vs borrowed text |
| `HashMap` entry API | `*map.entry(k).or_insert(0) += 1;` |

## Example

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

- `Vec` = a list that can grow. `vec![...]` creates one quickly.
- `v.get(i)` returns an `Option`, so there's no crash if the index doesn't exist (`v[i]` would crash).
- `HashMap` stores key -> value pairs.
- `entry(word).or_insert(0)`: 'give me the value for this word, or insert 0 if it's new'. `*... += 1` increases it.

## Warm-up

- [ ] Median and mode of a list of numbers (book exercise)

## Project: `employee-directory`

The company directory exercise from the end of chapter 8, done properly.

Everything goes in [`employee-directory/`](employee-directory/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](employee-directory/Cargo.toml)
- [`src/main.rs`](employee-directory/src/main.rs)

### Steps

1. [ ] Commands: `Add Sally to Engineering`, `List Engineering`, `List all`, `Remove Sally from Engineering`, `Quit`
2. [ ] Store data in `HashMap<String, Vec<String>>`
3. [ ] `List` prints names sorted alphabetically
4. [ ] `List all` prints departments sorted, each with its people
5. [ ] Unknown command -> helpful message

### Expected output (roughly)

```text
> Add Sally to Engineering
> Add Amir to Sales
> List all
Engineering: Sally
Sales: Amir
```

### Bonus

Word frequency mode: `Count <sentence>` prints each word and how often it appears.

## Checklist

- [ ] I used `entry().or_insert()`
- [ ] I used `.get()` instead of `[ ]` where data might be missing
- [ ] I sorted with `.sort()`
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

[← Day 09](../day09-modules-crates/README.md) | [Overview](../README.md) | [Day 11 →](../day11-error-handling/README.md)
