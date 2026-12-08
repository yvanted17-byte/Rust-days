# Day 04 - Control Flow: if, loop, while, for

[← Day 03](../day03-variables-types-functions/README.md) | [Overview](../README.md) | [Day 05 →](../day05-ownership/README.md)

**Time:** 2-3 hours

## Reading

- [Ch. 3.5 Control Flow](https://doc.rust-lang.org/book/ch03-05-control-flow.html)

## Goals

- Use `if / else if / else` (also as an expression)
- Use `loop`, `while` and `for` with ranges
- Return a value from a loop with `break value`

## Key ideas

| Concept | Meaning |
|---|---|
| `if` as an expression | `let x = if a { 1 } else { 2 };` |
| Ranges | `1..10` (10 not included) and `1..=10` |
| Loop labels | `'outer: loop { ... break 'outer; }` |

## Example

```rust
fn main() {
    for n in 1..=15 {                      // 1 to 15 (15 included)
        let text = if n % 15 == 0 {
            String::from("FizzBuzz")
        } else if n % 3 == 0 {
            String::from("Fizz")
        } else if n % 5 == 0 {
            String::from("Buzz")
        } else {
            n.to_string()
        };
        println!("{text}");
    }

    let mut counter = 0;
    let result = loop {
        counter += 1;
        if counter == 10 { break counter * 2; }   // loop returns 20
    };
    println!("result = {result}");
}
```

- `1..=15`: a range including 15. `1..15` would stop at 14.
- `%`: remainder of division. `n % 3 == 0` means 'n is divisible by 3'.
- `if` is an *expression*: it gives back a value we store in `text`. All branches must return the same type.
- `loop` runs forever until `break`. `break value` makes the loop return that value.

## Warm-up

- [ ] Print 1 to 100 with FizzBuzz
- [ ] Count down from 10 to 1 with `.rev()`

## Project: `number-tools`

One app with a few small number tools behind a menu.

Everything goes in [`number-tools/`](number-tools/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](number-tools/Cargo.toml)
- [`src/main.rs`](number-tools/src/main.rs)

### Steps

1. [ ] Menu with 4 tools + quit
2. [ ] Tool 1: FizzBuzz up to N
3. [ ] Tool 2: multiplication table of N (1..=10), nicely aligned with `{:>4}`
4. [ ] Tool 3: first N Fibonacci numbers (use `u64`)
5. [ ] Tool 4: is N a prime number? (use a `for` loop and `break`)

### Expected output (roughly)

```text
Choose: 4
N: 97
97 is a prime number
```

### Bonus

Tool 5: print all primes between 1 and N, 10 per line.

## Checklist

- [ ] I used every loop type at least once
- [ ] I used `if` as an expression
- [ ] I know the difference between `..` and `..=`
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

[← Day 03](../day03-variables-types-functions/README.md) | [Overview](../README.md) | [Day 05 →](../day05-ownership/README.md)
