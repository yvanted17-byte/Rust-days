# Day 16 - Closures and Iterators

[← Day 15](../day15-minigrep/README.md) | [Overview](../README.md) | [Day 17 →](../day17-smart-pointers/README.md)

**Time:** about 3 hours

## Reading

- [Ch. 13.1 Closures](https://doc.rust-lang.org/book/ch13-01-closures.html)
- [Ch. 13.2 Iterators](https://doc.rust-lang.org/book/ch13-02-iterators.html)
- [Ch. 13.3 Improving minigrep](https://doc.rust-lang.org/book/ch13-03-improving-our-io-project.html)

## Goals

- Write closures that capture variables
- Chain iterator adapters: map, filter, collect, sum
- Replace loops with iterators

## Key ideas

| Concept | Meaning |
|---|---|
| Closure | `\|x\| x + 1` |
| `Fn / FnMut / FnOnce` | borrow / mutably borrow / take ownership |
| Lazy iterators | nothing happens until `collect`, `sum`, `for`... |

## Example

```rust
fn main() {
    let grades = vec![1.3, 2.7, 4.0, 1.0, 3.3];
    let limit = 2.0;

    let good: Vec<f64> = grades
        .iter()                       // go through each element
        .filter(|g| **g <= limit)     // closure uses `limit` from outside
        .cloned()                     // &f64 -> f64
        .collect();                   // build a Vec

    let sum: f64 = grades.iter().sum();
    let avg = sum / grades.len() as f64;

    let doubled: Vec<i32> = (1..=5).map(|x| x * 2).collect();
    println!("{:?} {:.2} {:?}", good, avg, doubled);
}
```

- A *closure* is a small anonymous function: `|x| x * 2`. It can use variables around it (`limit`).
- `.iter()` creates an iterator; `filter`, `map` transform it step by step.
- Iterators are lazy: nothing happens until `collect()`, `sum()` or a `for` loop.
- `**g`: `filter` gives a reference to a reference, so we dereference twice.

## Warm-up

- [ ] Rewrite the minigrep search with `filter` and `collect`

## Project: `student-pipeline`

Analyse a CSV file of students using only iterators, no `for` loops.

Everything goes in [`student-pipeline/`](student-pipeline/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](student-pipeline/Cargo.toml)
- [`src/main.rs`](student-pipeline/src/main.rs)

### Steps

1. [ ] Create `students.csv`: `name,age,course,grade` (at least 15 rows)
2. [ ] Parse lines into `struct Student` with `lines().skip(1).map(...)`
3. [ ] Average grade per course (filter + map + sum)
4. [ ] Top 3 students (sort_by + take)
5. [ ] All students older than 25, names only, comma separated
6. [ ] Rule: no `for` loops for the calculations

### Expected output (roughly)

```text
Average Informatik: 2.14
Top 3: Anna (1.0), Lea (1.3), Tom (1.7)
Older than 25: Ben, Sara
```

### Bonus

Group students by course into a HashMap using `fold`.

## Checklist

- [ ] No `for` loops in the calculations
- [ ] I used a closure that captures a variable
- [ ] I can explain lazy iterators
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

[← Day 15](../day15-minigrep/README.md) | [Overview](../README.md) | [Day 17 →](../day17-smart-pointers/README.md)
