# Day 19 - Patterns and Matching

[← Day 18](../day18-concurrency/README.md) | [Overview](../README.md) | [Day 20 →](../day20-final-project/README.md)

**Time:** 2-3 hours

## Reading

- [Ch. 19.1 All the Places Patterns Can Be Used](https://doc.rust-lang.org/book/ch19-01-all-the-places-for-patterns.html)
- [Ch. 19.3 Pattern Syntax](https://doc.rust-lang.org/book/ch19-03-pattern-syntax.html)

## Goals

- Destructure structs, enums, tuples
- Use guards, ranges and `@` bindings
- Use `while let` and `let else`

## Key ideas

| Concept | Meaning |
|---|---|
| Destructuring | `let Point { x, y } = p;` |
| Match guard | `Some(n) if n > 5 =>` |
| `@` binding | `id @ 3..=7 =>` |
| `let else` | `let Some(x) = opt else { return; };` |

## Example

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

- You can match on a slice: `["add", a, b]` = exactly 3 words, the first is `add`.
- `rest @ ..`: bind 'all remaining elements' to the name `rest`.
- `let ... else { ... }`: if the pattern doesn't match, run the else block (which must leave the function).
- `0..=12` matches a range; `n @ 13..=17` matches AND keeps the value in `n`.

## Warm-up

- [ ] Match a tuple `(i32, i32)` and print which quadrant it is in

## Project: `command-shell`

A tiny shell that understands commands, using as many kinds of patterns as possible.

Everything goes in [`command-shell/`](command-shell/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](command-shell/Cargo.toml)
- [`src/main.rs`](command-shell/src/main.rs)

### Steps

1. [ ] Split input into words and match on a slice: `["add", a, b]`, `["greet", name]`, `["echo", rest @ ..]`, `["exit"]`, `[]`
2. [ ] `age <n>`: use ranges 0..=12 child, 13..=17 teen, 18.. adult
3. [ ] `point x y`: print which quadrant, using guards
4. [ ] Use `while let` for the input loop
5. [ ] Unknown command -> `_` arm

### Expected output (roughly)

```text
> add 2 3
5
> echo hello rust world
hello rust world
> age 15
teen
```

### Bonus

Command history: `history` lists previous commands.

## Checklist

- [ ] I matched on slices
- [ ] I used a guard and an @ binding
- [ ] I used `let else` or `while let`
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

[← Day 18](../day18-concurrency/README.md) | [Overview](../README.md) | [Day 20 →](../day20-final-project/README.md)
