# 30 Days Of Rust: Day 26 - Smart Pointers

[<< Day 25](../25_Day_Iterators/25_iterators.md) | [Overview](../README.md) | [Day 27 >>](../27_Day_Concurrency/27_concurrency.md)

- [What is a smart pointer?](#what-is-a-smart-pointer)
- [Box](#box)
- [Recursive types with Box](#recursive-types-with-box)
- [Deref and Drop](#deref-and-drop)
- [Rc: several owners](#rc-several-owners)
- [RefCell: changing data behind a shared reference](#refcell-changing-data-behind-a-shared-reference)
- [Rc and RefCell together](#rc-and-refcell-together)
- [Weak references](#weak-references)
- [Which one when?](#which-one-when)
- [Read more](#read-more)
- [Exercises: Day 26](#exercises-day-26)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: linked-structures](#project-linked-structures)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## What is a smart pointer?

A pointer is a value that holds a memory address, pointing to some other data. The references `&` I've used are the simplest pointers: they only borrow.

*Smart pointers* are structs that act like pointers but have extra abilities. They often **own** the data they point to. I've already used two without calling them that: `String` and `Vec<T>` both own heap memory and manage it for me.

Today: the three most important ones.

| Type | What it does |
|---|---|
| `Box<T>` | puts a value on the heap, one owner |
| `Rc<T>` | several owners of the same value (read only) |
| `RefCell<T>` | allows changing a value even through a shared reference, checked at runtime |

## Box

`Box<T>` stores a value on the heap. The box itself (a small pointer) sits on the stack.

```rust
fn main() {
    let b = Box::new(5);
    println!("b = {b}"); // used like the value itself
}
```

Putting a single number in a box is pointless. Boxes are useful when:

- a type's size can't be known at compile time, like **recursive types**
- I want a list of different types that share a trait: `Vec<Box<dyn Shape>>` (Day 20)
- a large value should be moved without copying all its data

## Recursive types with Box

A linked list where each element contains the next one:

```text
enum List {
    Cons(i32, List), // error: recursive type `List` has infinite size
    Nil,
}
```

The compiler can't calculate the size: a `List` contains a `List` which contains a `List`... A `Box` has a known size (it's just a pointer), so this works:

```rust
#[derive(Debug)]
enum List {
    Cons(i32, Box<List>),
    Nil,
}

use List::{Cons, Nil};

fn sum(list: &List) -> i32 {
    match list {
        Cons(value, rest) => value + sum(rest),
        Nil => 0,
    }
}

fn main() {
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
    println!("{:?}", list);
    println!("sum = {}", sum(&list));
}
```

`sum` is a *recursive* function: it calls itself on the rest of the list until it reaches `Nil`.

## Deref and Drop

Two traits make smart pointers feel natural:

- `Deref` lets me use `*b` and call methods of the inner value directly on the box.
- `Drop` runs code when the value goes out of scope. For `Box`, that frees the heap memory.

```rust
struct Noisy {
    name: String,
}

impl Drop for Noisy {
    fn drop(&mut self) {
        println!("dropping {}", self.name);
    }
}

fn main() {
    let _a = Noisy { name: String::from("a") };
    {
        let _b = Noisy { name: String::from("b") };
    } // "dropping b" is printed here
    println!("end of main");
} // "dropping a" is printed here
```

This is ownership rule 3 in action: when the owner leaves the scope, the value is dropped.

## Rc: several owners

Sometimes one value really has several owners. Example: in a family tree, a child belongs to both parents. Normal ownership allows only one owner. `Rc<T>` (*reference counted*) allows several:

```rust
use std::rc::Rc;

fn main() {
    let shared = Rc::new(String::from("shared data"));
    println!("count after creating = {}", Rc::strong_count(&shared)); // 1

    let a = Rc::clone(&shared);
    println!("count after a = {}", Rc::strong_count(&shared)); // 2

    {
        let b = Rc::clone(&shared);
        println!("count after b = {}, b = {b}", Rc::strong_count(&shared)); // 3
    }

    println!("count after b is gone = {}", Rc::strong_count(&shared)); // 2
    println!("{a}");
}
```

- `Rc::clone` doesn't copy the data. It only increases the counter.
- When an `Rc` is dropped, the counter goes down. When it reaches 0, the data is freed.
- `Rc` gives only **read** access. Several owners changing the same data would break the borrowing rules.
- `Rc` is for one thread only. For threads there is `Arc` (Day 27).

## RefCell: changing data behind a shared reference

The borrowing rules (many readers OR one writer) are normally checked at compile time. `RefCell<T>` checks them at **runtime** instead. That allows changing a value even when I only have a shared reference to the `RefCell`. This is called *interior mutability*:

```rust
use std::cell::RefCell;

fn main() {
    let notes = RefCell::new(vec![String::from("first")]);

    notes.borrow_mut().push(String::from("second")); // mutable borrow
    println!("{:?}", notes.borrow());                // immutable borrow
    println!("{} notes", notes.borrow().len());
}
```

- `.borrow()` gives read access, `.borrow_mut()` gives write access.
- The rules are the same as always, but if I break them (two `borrow_mut` at the same time), the program **panics** instead of failing to compile.

## Rc and RefCell together

The common combination: several owners that can all change the shared value:

```rust
use std::cell::RefCell;
use std::rc::Rc;

#[derive(Debug)]
struct Account {
    balance: i32,
}

fn main() {
    let joint = Rc::new(RefCell::new(Account { balance: 100 }));

    let anna = Rc::clone(&joint);
    let ben = Rc::clone(&joint);

    anna.borrow_mut().balance -= 30;
    ben.borrow_mut().balance += 50;

    println!("{:?}", joint.borrow()); // Account { balance: 120 }
}
```

## Weak references

If two values point to each other with `Rc` (parent to child and child to parent), the counters never reach 0 and the memory is never freed. That's a *reference cycle*. The fix is `Weak<T>`: a pointer that doesn't count as an owner. Typically parents own their children with `Rc`, and children point back to their parent with `Weak`. `weak.upgrade()` returns an `Option<Rc<T>>`, which is `None` if the value is already gone. The book chapter 15.6 has a full tree example.

## Which one when?

- One owner, data on the heap: `Box<T>`
- Several owners, read only: `Rc<T>`
- Need to change data that is shared: `Rc<RefCell<T>>`
- Shared across threads: `Arc<T>` and `Arc<Mutex<T>>` (tomorrow)

## Read more

- [Ch. 15.1 Using Box to Point to Data on the Heap](https://doc.rust-lang.org/book/ch15-01-box.html)
- [Ch. 15.4 Rc, the Reference Counted Smart Pointer](https://doc.rust-lang.org/book/ch15-04-rc.html)
- [Ch. 15.5 RefCell and the Interior Mutability Pattern](https://doc.rust-lang.org/book/ch15-05-interior-mutability.html)
- [Ch. 15.6 Reference Cycles Can Leak Memory](https://doc.rust-lang.org/book/ch15-06-reference-cycles.html)

## Exercises: Day 26

### Exercises: Level 1

1. Put a `String` in a `Box` and print it and its length.
2. Implement `Drop` for a struct and watch in which order values are dropped.
3. Create an `Rc<String>`, clone it twice and print `Rc::strong_count` after each step.
4. Use a `RefCell<i32>` and change its value with `borrow_mut`.

### Exercises: Level 2

1. Build the `List` from this lesson with 5 elements and write `fn count(list: &List) -> usize`.
2. Write `fn max(list: &List) -> Option<i32>` for the same list.
3. Call `borrow_mut()` twice at the same time on a `RefCell` and see the panic.

### Exercises: Level 3

1. Build a binary tree: `enum Tree { Leaf, Node(Box<Tree>, i32, Box<Tree>) }` with a function that adds up all values.
2. Share a `Rc<RefCell<Vec<String>>>` between three "users" who each add a message, then print all messages.

## Project: `linked-structures`

A linked list and a small family tree, built with `Box`, `Rc` and `RefCell`.

Everything goes in [`linked-structures/`](linked-structures/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](linked-structures/Cargo.toml)
- [`src/main.rs`](linked-structures/src/main.rs)

### Steps

1. [ ] Linked list: `enum List { Node(i32, Box<List>), Nil }` with `push`, `sum`, `print`
2. [ ] Family tree: `struct Person { name: String, children: RefCell<Vec<Rc<Person>>> }`
3. [ ] Create a grandparent -> 2 parents -> 3 children tree
4. [ ] Print the tree with indentation (recursive function)
5. [ ] Print `Rc::strong_count` for one child and explain the number in a comment

### Expected output (roughly)

```text
Oma
  Papa
    Lina
    Max
  Tante
    Jonas
```

### Bonus

Add `parent: RefCell<Weak<Person>>` and print a child's parent.

### Checklist

- [ ] I know when to use Box vs Rc
- [ ] I used RefCell::borrow_mut
- [ ] I can explain strong_count

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #37](https://github.com/yvanted17-byte/Rust-days/issues/37). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 25](../25_Day_Iterators/25_iterators.md) | [Overview](../README.md) | [Day 27 >>](../27_Day_Concurrency/27_concurrency.md)
