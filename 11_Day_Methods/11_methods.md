# 30 Days Of Rust: Day 11 - Methods

[<< Day 10](../10_Day_Structs/10_structs.md) | [Overview](../README.md) | [Day 12 >>](../12_Day_Enums_and_match/12_enums_and_match.md)

- [Methods](#methods)
- [Three kinds of self](#three-kinds-of-self)
- [Methods with more parameters](#methods-with-more-parameters)
- [Associated functions](#associated-functions)
- [A quick look at Vec](#a-quick-look-at-vec)
- [Putting it together](#putting-it-together)
- [Read more](#read-more)
- [Exercises: Day 11](#exercises-day-11)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: grade-book](#project-grade-book)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Methods

A method is a function that belongs to a type. It's defined inside an `impl` block (short for *implementation*) and always has `self` as its first parameter, which is the instance the method is called on.

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

fn main() {
    let rect = Rectangle { width: 30, height: 50 };
    println!("Area: {}", rect.area());
}
```

Compared to yesterday's `area(&rect)`, the method version `rect.area()` keeps everything that belongs to rectangles in one place, and it reads more naturally.

## Three kinds of self

| First parameter | Meaning | Use it when |
|---|---|---|
| `&self` | borrows the instance (read only) | the method only reads fields |
| `&mut self` | borrows it mutably | the method changes fields |
| `self` | takes ownership | the method turns the instance into something else |

```rust
struct Counter {
    value: u32,
}

impl Counter {
    fn get(&self) -> u32 {
        self.value
    }

    fn increment(&mut self) {
        self.value += 1;
    }

    fn finish(self) -> String {
        format!("final value: {}", self.value)
    }
}

fn main() {
    let mut c = Counter { value: 0 };
    c.increment();
    c.increment();
    println!("{}", c.get());
    let report = c.finish(); // c is moved, can't be used anymore
    println!("{report}");
}
```

Most methods use `&self`. `&mut self` is common too. Plain `self` is rare.

When calling `c.increment()`, Rust automatically adds the `&mut`. I don't have to write `(&mut c).increment()`.

## Methods with more parameters

Other parameters come after `self`:

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}

fn main() {
    let big = Rectangle { width: 30, height: 50 };
    let small = Rectangle { width: 10, height: 40 };
    println!("big can hold small: {}", big.can_hold(&small));
}
```

## Associated functions

Functions in an `impl` block **without** `self` are called *associated functions*. They are called with `::` on the type. The most common one is `new`, which creates an instance:

```rust
struct Student {
    name: String,
    semester: u8,
}

impl Student {
    fn new(name: &str) -> Student {
        Student {
            name: String::from(name),
            semester: 1,
        }
    }
}

fn main() {
    let s = Student::new("Lea");
    println!("{} is in semester {}", s.name, s.semester);
}
```

I've already used associated functions: `String::new()` and `String::from(...)`.

Inside an `impl` block, `Self` (capital S) is a shortcut for the type's name. `fn new(name: &str) -> Self` means the same as `-> Student`.

## A quick look at Vec

Today's project stores a list of grades. The list can grow, so an array doesn't fit. `Vec` is a growable list. It gets its own day (Day 15), but the basics are simple:

```rust
fn main() {
    let mut grades: Vec<f64> = Vec::new();
    grades.push(1.7);
    grades.push(2.3);

    println!("{:?}", grades);           // [1.7, 2.3]
    println!("count: {}", grades.len());

    let mut sum = 0.0;
    for g in &grades {                  // & so the Vec isn't moved
        sum += g;
    }
    println!("sum: {sum}");
}
```

## Putting it together

```rust
#[derive(Debug)]
struct Account {
    owner: String,
    balance: f64,
}

impl Account {
    fn new(owner: &str) -> Self {
        Self { owner: String::from(owner), balance: 0.0 }
    }

    fn deposit(&mut self, amount: f64) {
        self.balance += amount;
    }

    fn withdraw(&mut self, amount: f64) -> bool {
        if amount > self.balance {
            return false;
        }
        self.balance -= amount;
        true
    }
}

fn main() {
    let mut acc = Account::new("Tom");
    acc.deposit(100.0);
    println!("withdraw 30: {}", acc.withdraw(30.0));
    println!("withdraw 500: {}", acc.withdraw(500.0));
    println!("{:#?}", acc);
}
```

## Read more

- [Ch. 5.3 Method Syntax](https://doc.rust-lang.org/book/ch05-03-method-syntax.html)

## Exercises: Day 11

### Exercises: Level 1

1. Add a method `perimeter(&self) -> u32` to `Rectangle`.
2. Add an associated function `Rectangle::square(size: u32) -> Self`.
3. Add a method `is_square(&self) -> bool`.
4. Write a struct `Lamp { on: bool }` with a method `toggle(&mut self)`.

### Exercises: Level 2

1. Write a `Temperature { celsius: f64 }` struct with methods `fahrenheit(&self) -> f64` and `is_freezing(&self) -> bool`.
2. Give the `Account` example a method `transfer(&mut self, to: &mut Account, amount: f64) -> bool`.
3. Create a `Vec<f64>` with 5 numbers and print their average.

### Exercises: Level 3

1. Write a `Timer { seconds: u32 }` with methods `add_minutes(&mut self, m: u32)` and `display(&self) -> String` that returns `"01:05:30"` style text (hint: `format!("{:02}", n)`).
2. Write a method that takes `self` (not `&self`) and explain in a comment why the instance can't be used after calling it.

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

### Checklist

- [ ] I used `&self` and `&mut self`
- [ ] I wrote a `new` function
- [ ] I can print a struct with `{:#?}`

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #22](https://github.com/yvanted17-byte/Rust-days/issues/22). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 10](../10_Day_Structs/10_structs.md) | [Overview](../README.md) | [Day 12 >>](../12_Day_Enums_and_match/12_enums_and_match.md)
