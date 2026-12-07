# Day 07 – Structs and Methods

[⬅ Previous day](../day06-references-slices/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day08-enums-match/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 5.1 Defining Structs](https://doc.rust-lang.org/book/ch05-01-defining-structs.html)
- [Ch. 5.2 Example Program](https://doc.rust-lang.org/book/ch05-02-example-structs.html)
- [Ch. 5.3 Methods](https://doc.rust-lang.org/book/ch05-03-method-syntax.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Define structs and create instances
- Write methods with `impl` and `&self`
- Write associated functions like `new`

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `#[derive(Debug)]` | lets you print with `{:?}` |
| `&self / &mut self / self` | read / change / consume |
| `Associated function` | `Student::new(...)` – no self |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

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

**What happens here:**

- `struct` – groups related data with names (like a form with fields).
- `impl Student { ... }` – the functions (methods) that belong to `Student`.
- `&self` = read, `&mut self` = change. `new` has no `self`, so it's called with `Student::new`.
- `#[derive(Debug)]` lets you print the whole struct with `{:?}` or pretty with `{:#?}`.
- `as f64` converts the length (an integer) to a decimal number for division.

## ✍️ 4. Quick practice (warm-up)

- [ ] Do the book's Rectangle example
- [ ] Add method `can_hold`

## 🛠 5. Mini project: `grade-book`

**Goal:** A grade book for students.

Create it inside this folder: `day07-structs/grade-book/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `grade-book/` and run `cargo run` when you have written code.

- [`Cargo.toml`](grade-book/Cargo.toml)
- [`src/main.rs`](grade-book/src/main.rs)

### Requirements (do them in this order)

1. [ ] `struct Student { name: String, grades: Vec<f64> }`
2. [ ] `Student::new(name: &str) -> Student`
3. [ ] Method `add_grade(&mut self, g: f64)`
4. [ ] Method `average(&self) -> f64` (return 0.0 if no grades)
5. [ ] Method `passed(&self) -> bool` (average ≤ 4.0 = passed, German system)
6. [ ] In main create 3 students, add grades, print a report

### Example of how it should look

```text
Anna  | grades: [1.7, 2.3, 1.0] | avg 1.67 | PASSED
Ben   | grades: [4.7, 5.0]      | avg 4.85 | FAILED
```

### ⭐ Bonus (only if you have time)

A `Course` struct holding `Vec<Student>` with method `best_student(&self) -> Option<&Student>`.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I used `&self` and `&mut self`
- [ ] I wrote a `new` function
- [ ] I can print a struct with `{:#?}`
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 07 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day06-references-slices/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day08-enums-match/README.md)
