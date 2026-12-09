# 30 Days Of Rust: Day 25 - Iterators

[<< Day 24](../24_Day_Closures/24_closures.md) | [Overview](../README.md) | [Day 26 >>](../26_Day_Smart_pointers/26_smart_pointers.md)

- [Iterators](#iterators)
- [Iterators are lazy](#iterators-are-lazy)
- [The Iterator trait and next](#the-iterator-trait-and-next)
- [iter, iter_mut, into_iter](#iter-iter_mut-into_iter)
- [Adapters: turning one iterator into another](#adapters-turning-one-iterator-into-another)
- [Consumers: getting a result](#consumers-getting-a-result)
- [Chaining](#chaining)
- [Parsing with iterators](#parsing-with-iterators)
- [Collecting into different types](#collecting-into-different-types)
- [Are iterators slow?](#are-iterators-slow)
- [Read more](#read-more)
- [Exercises: Day 25](#exercises-day-25)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: student-pipeline](#project-student-pipeline)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Iterators

An iterator produces a sequence of values, one after the other. Every `for` loop I've written already used one behind the scenes. Today I use them directly, because they let me write data processing in a short and clear way, often without any loop at all.

```rust
fn main() {
    let v = vec![1, 2, 3];
    let iter = v.iter(); // nothing happens yet

    for value in iter {
        println!("{value}");
    }
}
```

## Iterators are lazy

Creating an iterator does nothing by itself. Work only happens when something **consumes** it (a `for` loop, `sum`, `collect`, ...). This is what "lazy" means:

```rust
fn main() {
    let v = vec![1, 2, 3];
    v.iter().map(|x| x * 2); // warning: unused `Map` that must be used. Nothing happened!

    let doubled: Vec<i32> = v.iter().map(|x| x * 2).collect(); // now it runs
    println!("{:?}", doubled);
}
```

## The Iterator trait and next

All iterators implement the `Iterator` trait. Its core is one method, `next`, which returns `Some(item)` until the end, then `None`:

```rust
fn main() {
    let v = vec!["a", "b"];
    let mut it = v.iter();
    println!("{:?}", it.next()); // Some("a")
    println!("{:?}", it.next()); // Some("b")
    println!("{:?}", it.next()); // None
}
```

## iter, iter_mut, into_iter

| Method | Gives | The collection afterwards |
|---|---|---|
| `.iter()` | `&T` (references) | still usable |
| `.iter_mut()` | `&mut T` (can change items) | still usable |
| `.into_iter()` | `T` (owned items) | moved, gone |

`for x in &v` is the same as `for x in v.iter()`, and `for x in v` is `v.into_iter()`.

## Adapters: turning one iterator into another

Adapters take an iterator and return a new one. They are lazy too. The most important ones:

```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

    let evens: Vec<i32> = numbers.iter().filter(|n| *n % 2 == 0).cloned().collect();
    let squares: Vec<i32> = numbers.iter().map(|n| n * n).collect();
    let first_three: Vec<&i32> = numbers.iter().take(3).collect();
    let after_seven: Vec<&i32> = numbers.iter().skip(7).collect();

    println!("{:?}\n{:?}\n{:?}\n{:?}", evens, squares, first_three, after_seven);

    for (i, n) in numbers.iter().enumerate().take(2) {
        println!("position {i}: {n}");
    }

    let names = ["Anna", "Ben"];
    let ages = [23, 31];
    for (name, age) in names.iter().zip(ages.iter()) {
        println!("{name} is {age}");
    }
}
```

| Adapter | What it does |
|---|---|
| `map(f)` | changes every item |
| `filter(f)` | keeps items where `f` returns `true` |
| `take(n)` / `skip(n)` | first n items / everything after the first n |
| `enumerate()` | adds the position: `(i, item)` |
| `zip(other)` | walks two iterators side by side |
| `rev()` | backwards |
| `cloned()` | turns `&T` into `T` (by cloning) |
| `chain(other)` | one after the other |
| `filter_map(f)` | map and filter in one step, `f` returns an `Option` |

## Consumers: getting a result

Consumers run the iterator and produce a final value:

```rust
fn main() {
    let grades = vec![1.3, 2.7, 1.0, 3.3, 2.0];

    let sum: f64 = grades.iter().sum();
    let count = grades.iter().count();
    let best = grades.iter().cloned().fold(f64::MAX, f64::min);
    let any_failed = grades.iter().any(|g| *g > 4.0);
    let all_passed = grades.iter().all(|g| *g <= 4.0);
    let first_good = grades.iter().find(|g| **g < 1.5);
    let position = grades.iter().position(|g| *g == 3.3);

    println!("avg {:.2}, best {best}", sum / count as f64);
    println!("{any_failed} {all_passed} {:?} {:?}", first_good, position);
}
```

| Consumer | Returns |
|---|---|
| `collect()` | a collection (`Vec`, `String`, `HashMap`, ...) |
| `sum()` / `count()` | total / number of items |
| `min()` / `max()` | `Option` with the smallest / biggest (not for floats) |
| `any(f)` / `all(f)` | `bool` |
| `find(f)` | `Option` with the first match |
| `position(f)` | `Option` with the index of the first match |
| `fold(start, f)` | combines all items into one value |

## Chaining

The real strength: chaining adapters into a small pipeline that reads top to bottom:

```rust
fn main() {
    let text = "the quick brown fox jumps over the lazy dog";

    let long_words: Vec<String> = text
        .split_whitespace()
        .filter(|w| w.len() > 3)
        .map(|w| w.to_uppercase())
        .collect();

    println!("{:?}", long_words); // ["QUICK", "BROWN", "JUMPS", "OVER", "LAZY"]

    let total_letters: usize = text.split_whitespace().map(|w| w.len()).sum();
    println!("{total_letters}");
}
```

The loop version would need a mutable vector, an `if` and a `push`. The iterator version says *what* I want instead of *how* to do it step by step.

## Parsing with iterators

Iterators work great on text data, like a CSV file:

```rust
#[derive(Debug)]
struct Student {
    name: String,
    grade: f64,
}

fn main() {
    let csv = "name,grade\nAnna,1.3\nBen,2.7\nbroken line\nCem,1.7";

    let students: Vec<Student> = csv
        .lines()
        .skip(1) // skip the header
        .filter_map(|line| {
            let mut parts = line.split(',');
            let name = parts.next()?.to_string();
            let grade = parts.next()?.parse().ok()?;
            Some(Student { name, grade })
        })
        .collect();

    println!("{:#?}", students); // the broken line is skipped
}
```

`?` works inside the closure because it returns an `Option`: any missing part or bad number makes it return `None`, and `filter_map` drops that line.

## Collecting into different types

```rust
use std::collections::HashMap;

fn main() {
    let words = vec!["apple", "banana", "avocado"];

    let joined: String = words.iter().map(|w| w.to_uppercase()).collect::<Vec<_>>().join(", ");
    println!("{joined}");

    let lengths: HashMap<&str, usize> = words.iter().map(|w| (*w, w.len())).collect();
    println!("{:?}", lengths);
}
```

`collect::<Vec<_>>()` is the *turbofish* syntax: it tells `collect` the type when there's no variable with a type annotation. `_` lets Rust fill in the item type.

## Are iterators slow?

No. The compiler turns iterator chains into code that's as fast as a hand-written loop, often faster because it can skip bounds checks. Rust calls this a *zero-cost abstraction*.

## Read more

- [Ch. 13.2 Processing a Series of Items with Iterators](https://doc.rust-lang.org/book/ch13-02-iterators.html)
- [Ch. 13.3 Improving Our I/O Project](https://doc.rust-lang.org/book/ch13-03-improving-our-io-project.html)

## Exercises: Day 25

### Exercises: Level 1

1. Use `map` and `collect` to triple every number in a vector.
2. Use `filter` to keep only words longer than 4 letters.
3. Add up all numbers from 1 to 100 with `(1..=100).sum::<i32>()`.
4. Use `enumerate` to print a numbered list of names.

### Exercises: Level 2

1. Count how many numbers in a list are negative using `filter` and `count`.
2. Use `zip` to combine a list of products and a list of prices into lines like `Milk: 1.29`.
3. Find the first word that starts with `r` using `find`.
4. Parse `"3,8,abc,12,x,5"` into a `Vec<i32>`, skipping the bad parts, with `filter_map`.

### Exercises: Level 3

1. Rewrite a loop from an earlier day (for example the FizzBuzz from Day 06) as an iterator chain.
2. Use `fold` to find both the smallest and the biggest number of a list in one pass, as a tuple.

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

### Checklist

- [ ] No `for` loops in the calculations
- [ ] I used a closure that captures a variable
- [ ] I can explain lazy iterators

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #36](https://github.com/yvanted17-byte/Rust-days/issues/36). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 24](../24_Day_Closures/24_closures.md) | [Overview](../README.md) | [Day 26 >>](../26_Day_Smart_pointers/26_smart_pointers.md)
