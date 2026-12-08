# Day 03 - Variables, Data Types and Functions

[← Day 02](../day02-guessing-game/README.md) | [Overview](../README.md) | [Day 04 →](../day04-control-flow/README.md)

**Time:** 2-3 hours

## Reading

- [Ch. 3.1 Variables and Mutability](https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html)
- [Ch. 3.2 Data Types](https://doc.rust-lang.org/book/ch03-02-data-types.html)
- [Ch. 3.3 Functions](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html)
- [Ch. 3.4 Comments](https://doc.rust-lang.org/book/ch03-04-comments.html)

## Goals

- Know the basic types (i32, u32, f64, bool, char)
- Use tuples and arrays
- Write functions with parameters and return values

## Key ideas

| Concept | Meaning |
|---|---|
| Shadowing | `let x = x + 1;` creates a new variable with the same name |
| Constants | `const MAX: u32 = 100;` |
| Integer overflow | u8 can only hold 0-255 |
| Expression vs statement | a line without `;` returns a value |

## Example

```rust
const FACTOR: f64 = 1.8;

fn c_to_f(celsius: f64) -> f64 {
    celsius * FACTOR + 32.0   // no ; -> this value is returned
}

fn main() {
    let temp = 36.6;
    let result = c_to_f(temp);
    println!("{:.2} C = {:.2} F", temp, result);

    let point: (i32, f64) = (5, 2.5);   // a tuple
    println!("x = {}, y = {}", point.0, point.1);
}
```

- `const`: a value that never changes. Name in CAPITALS, type is required.
- `fn c_to_f(celsius: f64) -> f64`: takes one `f64` (decimal number) and returns an `f64`.
- The last line without `;` is the return value. With `;` it would return nothing!
- `{:.2}`: print with 2 decimals.
- A tuple groups different types; read parts with `.0`, `.1`.

## Warm-up

- [ ] Create a tuple `(i32, f64, char)` and print each part
- [ ] Write a function `square(n: i32) -> i32`

## Project: `unit-converter`

A unit converter with a menu, built from small functions.

Everything goes in [`unit-converter/`](unit-converter/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](unit-converter/Cargo.toml)
- [`src/main.rs`](unit-converter/src/main.rs)

### Steps

1. [ ] Show a menu: 1) C -> F, 2) F -> C, 3) km -> miles, 4) kg -> lb, 5) quit
2. [ ] Write ONE function per conversion, each with a parameter and a return value (`fn c_to_f(c: f64) -> f64`)
3. [ ] Use a `const` for every conversion factor
4. [ ] Loop the menu until the user chooses 5
5. [ ] Print results with 2 decimals: `{:.2}`

### Expected output (roughly)

```text
1) C -> F  2) F -> C  3) km -> miles  4) kg -> lb  5) quit
Choice: 1
Value: 36.6
36.60 C = 97.88 F
```

### Bonus

Add a function that returns a tuple: `fn stats(a: f64, b: f64) -> (f64, f64)` returning sum and average.

## Checklist

- [ ] I can explain shadowing vs `mut`
- [ ] I know why `fn f() -> i32 { 5 }` works without `return`
- [ ] My converter uses consts and functions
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

[← Day 02](../day02-guessing-game/README.md) | [Overview](../README.md) | [Day 04 →](../day04-control-flow/README.md)
