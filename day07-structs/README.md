# Day 07 - Structs and Methods

[← Day 06](../day06-references-slices/README.md) | [Overview](../README.md) | [Day 08 →](../day08-enums-match/README.md)

**Time:** 2-3 hours

## Reading

- [Ch. 5.1 Defining Structs](https://doc.rust-lang.org/book/ch05-01-defining-structs.html)
- [Ch. 5.2 Example Program](https://doc.rust-lang.org/book/ch05-02-example-structs.html)
- [Ch. 5.3 Methods](https://doc.rust-lang.org/book/ch05-03-method-syntax.html)

## Goals

- Define structs and create instances
- Write methods with `impl` and `&self`
- Write associated functions like `new`

## Key ideas

| Concept | Meaning |
|---|---|
| `#[derive(Debug)]` | lets you print with `{:?}` |
| `&self / &mut self / self` | read / change / consume |
| Associated function | `Student::new(...)`, a function without `self` |

## Example

```rust
#[derive(Debug)]
struct Student {
    name: String,
    grades: Vec<f64>,
}

impl Student {
    fn new(name: &str) -> Student {           // associated function
        Student { name: name.to_string(), grades: Vec::new() }
    }
    fn add_grade(&mut self, g: f64) {          // changes self
        self.grades.push(g);
    }
    fn average(&self) -> f64 {                 // only reads self
        if self.grades.is_empty() { return 0.0; }
        self.grades.iter().sum::<f64>() / self.grades.len() as f64
    }
}

fn main() {
    let mut anna = Student::new("Anna");
    anna.add_grade(1.7);
    anna.add_grade(2.3);
    println!("{} avg {:.2}", anna.name, anna.average());
    println!("{:#?}", anna);
}
```

- `struct`: groups related data with names (like a form with fields).
- `impl Student { ... }`: the functions (methods) that belong to `Student`.
- `&self` = read, `&mut self` = change. `new` has no `self`, so it's called with `Student::new`.
- `#[derive(Debug)]` lets you print the whole struct with `{:?}` or pretty with `{:#?}`.
- `as f64` converts the length (an integer) to a decimal number for division.

## Warm-up

- [ ] Do the book's Rectangle example
- [ ] Add method `can_hold`

## Project: `grade-book`

A grade book that stores students and their grades and tells me who passed.

Everything goes in [`grade-book/`](grade-book/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](grade-book/Cargo.toml)
- [`src/main.rs`](grade-book/src/main.rs)

### Steps

1. [ ] `struct Student { name: String, grades: Vec<f64> }`
2. [ ] `Student::new(name: &str) -> Student`
3. [ ] Method `add_grade(&mut self, g: f64)`
4. [ ] Method `average(&self) -> f64` (return 0.0 if no grades)
5. [ ] Method `passed(&self) -> bool` (average ≤ 4.0 = passed, German system)
6. [ ] In main create 3 students, add grades, print a report

### Expected output (roughly)

```text
Anna  | grades: [1.7, 2.3, 1.0] | avg 1.67 | PASSED
Ben   | grades: [4.7, 5.0]      | avg 4.85 | FAILED
```

### Bonus

A `Course` struct holding `Vec<Student>` with method `best_student(&self) -> Option<&Student>`.

## Checklist

- [ ] I used `&self` and `&mut self`
- [ ] I wrote a `new` function
- [ ] I can print a struct with `{:#?}`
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

[← Day 06](../day06-references-slices/README.md) | [Overview](../README.md) | [Day 08 →](../day08-enums-match/README.md)
