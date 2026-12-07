# Day 16 – Closures and Iterators

[⬅ Previous day](../day15-minigrep/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day17-smart-pointers/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 13.1 Closures](https://doc.rust-lang.org/book/ch13-01-closures.html)
- [Ch. 13.2 Iterators](https://doc.rust-lang.org/book/ch13-02-iterators.html)
- [Ch. 13.3 Improving minigrep](https://doc.rust-lang.org/book/ch13-03-improving-our-io-project.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Write closures that capture variables
- Chain iterator adapters: map, filter, collect, sum
- Replace loops with iterators

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `Closure` | `|x| x + 1` |
| `Fn / FnMut / FnOnce` | borrow / mutably borrow / take ownership |
| `Lazy iterators` | nothing happens until `collect`, `sum`, `for`... |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
fn main() {
    let grades = vec![1.3, 2.7, 4.0, 1.0, 3.3];
    let limit = 2.0;

    let good: Vec<f64> = grades
        .iter()                       // go through each element
        .filter(|g| **g <= limit)     // closure uses `limit` from outside
        .cloned()                     // &f64 → f64
        .collect();                   // build a Vec

    let sum: f64 = grades.iter().sum();
    let avg = sum / grades.len() as f64;

    let doubled: Vec<i32> = (1..=5).map(|x| x * 2).collect();
    println!("{:?} {:.2} {:?}", good, avg, doubled);
}
```

**What happens here:**

- A *closure* is a small anonymous function: `|x| x * 2`. It can use variables around it (`limit`).
- `.iter()` creates an iterator; `filter`, `map` transform it step by step.
- Iterators are **lazy**: nothing happens until `collect()`, `sum()` or a `for` loop.
- `**g` – `filter` gives a reference to a reference, so we dereference twice.

## ✍️ 4. Quick practice (warm-up)

- [ ] Rewrite the minigrep search with `filter` and `collect`

## 🛠 5. Mini project: `student-pipeline`

**Goal:** Analyse a CSV file of students using only iterators.

Create it inside this folder: `day16-closures-iterators/student-pipeline/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `student-pipeline/` and run `cargo run` when you have written code.

- [`Cargo.toml`](student-pipeline/Cargo.toml)
- [`src/main.rs`](student-pipeline/src/main.rs)

### Requirements (do them in this order)

1. [ ] Create `students.csv`: `name,age,course,grade` (at least 15 rows)
2. [ ] Parse lines into `struct Student` with `lines().skip(1).map(...)`
3. [ ] Average grade per course (filter + map + sum)
4. [ ] Top 3 students (sort_by + take)
5. [ ] All students older than 25, names only, comma separated
6. [ ] Rule: no `for` loops for the calculations

### Example of how it should look

```text
Average Informatik: 2.14
Top 3: Anna (1.0), Lea (1.3), Tom (1.7)
Older than 25: Ben, Sara
```

### ⭐ Bonus (only if you have time)

Group students by course into a HashMap using `fold`.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] No `for` loops in the calculations
- [ ] I used a closure that captures a variable
- [ ] I can explain lazy iterators
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 16 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day15-minigrep/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day17-smart-pointers/README.md)
