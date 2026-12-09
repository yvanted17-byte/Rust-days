# 30 Days Of Rust: Day 15 - Vectors

[<< Day 14](../14_Day_Modules/14_modules.md) | [Overview](../README.md) | [Day 16 >>](../16_Day_Strings/16_strings.md)

- [Vectors](#vectors)
- [Creating a vector](#creating-a-vector)
- [Adding and removing](#adding-and-removing)
- [Reading elements](#reading-elements)
- [Borrowing rules apply](#borrowing-rules-apply)
- [Looping over a vector](#looping-over-a-vector)
- [Useful methods](#useful-methods)
- [Vectors of structs](#vectors-of-structs)
- [Storing different types](#storing-different-types)
- [Vec and slices](#vec-and-slices)
- [Read more](#read-more)
- [Exercises: Day 15](#exercises-day-15)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: shopping-list](#project-shopping-list)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Vectors

A vector, `Vec<T>`, is a list that can grow and shrink. All elements have the same type `T`. It's the collection I'll use most often in Rust. Unlike arrays, the data lives on the heap, so the size doesn't have to be known in advance.

## Creating a vector

```rust
fn main() {
    let mut empty: Vec<i32> = Vec::new(); // empty, so the type must be written
    empty.push(1);

    let numbers = vec![1, 2, 3]; // the vec! macro, the type is guessed
    let zeros = vec![0; 5];      // [0, 0, 0, 0, 0]

    println!("{:?} {:?} {:?}", empty, numbers, zeros);
}
```

## Adding and removing

The vector must be `mut` to change it:

```rust
fn main() {
    let mut fruits = Vec::new();
    fruits.push("apple");
    fruits.push("banana");
    fruits.push("cherry");

    let last = fruits.pop();        // Some("cherry"), removes the last element
    fruits.insert(0, "kiwi");       // insert at position 0
    let removed = fruits.remove(1); // remove at position 1 ("apple")

    println!("{:?} {:?} {}", fruits, last, removed);
    println!("length: {}, empty: {}", fruits.len(), fruits.is_empty());
}
```

- `push` adds to the end, `pop` removes from the end and returns an `Option`.
- `insert` and `remove` work with a position. They are slower for big vectors, because all elements after the position have to move.

## Reading elements

Two ways, with an important difference:

```rust
fn main() {
    let v = vec![10, 20, 30];

    let third: &i32 = &v[2];       // index: panics if the position doesn't exist
    println!("third: {third}");

    let tenth: Option<&i32> = v.get(9); // get: returns None instead of crashing
    match tenth {
        Some(x) => println!("tenth: {x}"),
        None => println!("there is no tenth element"),
    }
}
```

Use `[ ]` when the position is definitely valid. Use `.get()` when it might not be, for example when the index comes from the user.

## Borrowing rules apply

This doesn't compile, and the reason is interesting:

```text
let mut v = vec![1, 2, 3];
let first = &v[0];
v.push(4); // error: cannot borrow `v` as mutable because it is also borrowed as immutable
println!("{first}");
```

Why would adding at the end affect the first element? When a vector grows, it might need more space and move all its elements to a new place in memory. `first` would then point to freed memory. The borrow rules from Day 08 prevent this bug.

## Looping over a vector

```rust
fn main() {
    let mut scores = vec![50, 70, 90];

    for s in &scores {          // read each element
        print!("{s} ");
    }
    println!();

    for s in &mut scores {      // change each element
        *s += 5;
    }
    println!("{:?}", scores);

    for (i, s) in scores.iter().enumerate() { // with the position
        println!("{}. {}", i + 1, s);
    }
}
```

- `for s in &scores` borrows. `for s in scores` (without `&`) would move the vector into the loop, and it couldn't be used afterwards.
- With `&mut`, use `*s` to change the value.
- `.iter().enumerate()` gives `(position, element)` pairs.

## Useful methods

```rust
fn main() {
    let mut v = vec![5, 3, 8, 1, 9, 2];

    v.sort();                              // [1, 2, 3, 5, 8, 9]
    println!("{:?}", v);
    v.reverse();                           // [9, 8, 5, 3, 2, 1]
    println!("{:?}", v);

    println!("{}", v.contains(&8));        // true
    println!("{:?}", v.iter().max());      // Some(9)
    println!("{}", v.iter().sum::<i32>()); // 28

    v.retain(|&x| x > 2);                  // keep only elements > 2
    println!("{:?}", v);                   // [9, 8, 5, 3]

    v.clear();
    println!("{}", v.len());               // 0
}
```

`retain` takes a closure (`|&x| x > 2`), a small inline function. Closures get their own day (Day 24).

For floats, `sort()` doesn't work because floats can be `NaN`. Use `v.sort_by(|a, b| a.partial_cmp(b).unwrap())` instead.

## Vectors of structs

Vectors and structs together cover a lot of real programs:

```rust
#[derive(Debug)]
struct Task {
    title: String,
    done: bool,
}

fn main() {
    let mut tasks = vec![
        Task { title: String::from("Learn vectors"), done: true },
        Task { title: String::from("Do exercises"), done: false },
    ];
    tasks.push(Task { title: String::from("Commit"), done: false });

    let open = tasks.iter().filter(|t| !t.done).count();
    println!("{} tasks, {} open", tasks.len(), open);
}
```

## Storing different types

A vector holds only one type. To store different kinds of values, wrap them in an enum:

```rust
#[derive(Debug)]
enum Cell {
    Int(i32),
    Float(f64),
    Text(String),
}

fn main() {
    let row = vec![
        Cell::Int(3),
        Cell::Text(String::from("blue")),
        Cell::Float(10.12),
    ];
    println!("{:?}", row);
}
```

## Vec and slices

A `&Vec<T>` turns into a slice `&[T]` automatically. So functions should take `&[T]` to accept both vectors and arrays:

```rust
fn average(values: &[f64]) -> f64 {
    if values.is_empty() {
        return 0.0;
    }
    values.iter().sum::<f64>() / values.len() as f64
}

fn main() {
    let v = vec![1.0, 2.0, 3.0];
    let a = [4.0, 5.0];
    println!("{} {}", average(&v), average(&a));
}
```

## Read more

- [Ch. 8.1 Storing Lists of Values with Vectors](https://doc.rust-lang.org/book/ch08-01-vectors.html)

## Exercises: Day 15

### Exercises: Level 1

1. Create a vector with 5 city names and print it with `{:?}`.
2. Add two cities with `push`, remove the last one with `pop`, and print the length.
3. Print the second city with `[1]` and the tenth with `.get(9)`.
4. Loop over the vector and print each city with its number (`1. Berlin`).

### Exercises: Level 2

1. Create a vector of 8 numbers, sort it, and print the smallest, the biggest and the middle value.
2. Double every number in a vector using `for x in &mut v`.
3. Remove all odd numbers from a vector with `retain`.
4. Write `fn average(values: &[f64]) -> f64` and call it with a vector and an array.

### Exercises: Level 3

1. Write a function that returns a new vector without duplicates (hint: sort first, then look at `dedup`).
2. Create a `Vec<Vec<i32>>` for a 3x3 grid and print it as a table.

## Project: `shopping-list`

A shopping list app in the terminal. Items can be added, ticked off and removed, all stored in a `Vec`.

Everything goes in [`shopping-list/`](shopping-list/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](shopping-list/Cargo.toml)
- [`src/main.rs`](shopping-list/src/main.rs)

### Steps

1. [ ] `struct Item { name: String, amount: u32, bought: bool }`
2. [ ] Commands: `add <amount> <name>`, `list`, `buy <number>`, `remove <number>`, `clear`, `quit`
3. [ ] `list` prints numbered items, bought items with `[x]`, open ones with `[ ]`
4. [ ] Use `.get()` or `.get_mut()` for numbers typed by the user, so a wrong number prints a message instead of crashing
5. [ ] `clear` removes all bought items with `retain`
6. [ ] After every `list`, print how many items are still open

### Expected output (roughly)

```text
> add 2 milk
> add 6 eggs
> buy 1
> list
1. [x] 2 milk
2. [ ] 6 eggs
1 item still open
> buy 7
There is no item 7
```

### Bonus

`sort` command that sorts the list alphabetically, with open items before bought ones.

### Checklist

- [ ] The program never crashes on a wrong number
- [ ] I used `push`, `remove`, `retain` and `.get()`
- [ ] I can explain why I can't `push` while holding a reference to an element

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #26](https://github.com/yvanted17-byte/Rust-days/issues/26). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 14](../14_Day_Modules/14_modules.md) | [Overview](../README.md) | [Day 16 >>](../16_Day_Strings/16_strings.md)
