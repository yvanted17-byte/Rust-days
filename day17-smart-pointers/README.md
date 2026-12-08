# Day 17 - Smart Pointers: Box, Rc, RefCell

[← Day 16](../day16-closures-iterators/README.md) | [Overview](../README.md) | [Day 18 →](../day18-concurrency/README.md)

**Time:** 3-4 hours

## Reading

- [Ch. 15.1 Box<T>](https://doc.rust-lang.org/book/ch15-01-box.html)
- [Ch. 15.4 Rc<T>](https://doc.rust-lang.org/book/ch15-04-rc.html)
- [Ch. 15.5 RefCell<T>](https://doc.rust-lang.org/book/ch15-05-interior-mutability.html)

## Goals

- Use Box for recursive types
- Share ownership with Rc
- Mutate shared data with RefCell

## Key ideas

| Concept | Meaning |
|---|---|
| `Box<T>` | put data on the heap |
| `Rc<T>` | several owners, counted (single thread) |
| `RefCell<T>` | borrow rules checked at runtime |
| `Rc<RefCell<T>>` | shared AND mutable |

## Example

```rust
use std::cell::RefCell;
use std::rc::Rc;

#[derive(Debug)]
enum List { Node(i32, Box<List>), Nil }   // Box makes recursion possible

fn main() {
    let list = List::Node(1, Box::new(List::Node(2, Box::new(List::Nil))));
    println!("{:?}", list);

    let shared = Rc::new(RefCell::new(vec![1, 2]));
    let other_owner = Rc::clone(&shared);       // 2 owners now
    other_owner.borrow_mut().push(3);           // change through one owner
    println!("{:?}", shared.borrow());          // [1, 2, 3]
    println!("owners: {}", Rc::strong_count(&shared));
}
```

- `Box<T>` puts data on the heap. Needed for recursive types (a list inside a list).
- `Rc<T>` = *reference counted*: several owners share one value. Freed when the last owner is gone.
- `RefCell<T>` allows changing data even when it's shared; the rules are checked while running.
- `Rc::clone` doesn't copy the data. It only increases the owner counter.

## Warm-up

- [ ] The cons list from the book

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

## Checklist

- [ ] I know when to use Box vs Rc
- [ ] I used RefCell::borrow_mut
- [ ] I can explain strong_count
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

[← Day 16](../day16-closures-iterators/README.md) | [Overview](../README.md) | [Day 18 →](../day18-concurrency/README.md)
