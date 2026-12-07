# Day 17 – Smart Pointers: Box, Rc, RefCell

[⬅ Previous day](../day16-closures-iterators/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day18-concurrency/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 15.1 Box<T>](https://doc.rust-lang.org/book/ch15-01-box.html)
- [Ch. 15.4 Rc<T>](https://doc.rust-lang.org/book/ch15-04-rc.html)
- [Ch. 15.5 RefCell<T>](https://doc.rust-lang.org/book/ch15-05-interior-mutability.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Use Box for recursive types
- Share ownership with Rc
- Mutate shared data with RefCell

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `Box<T>` | put data on the heap |
| `Rc<T>` | several owners, counted (single thread) |
| `RefCell<T>` | borrow rules checked at runtime |
| `Rc<RefCell<T>>` | shared AND mutable |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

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

**What happens here:**

- `Box<T>` puts data on the heap. Needed for recursive types (a list inside a list).
- `Rc<T>` = *reference counted*: several owners share one value. Freed when the last owner is gone.
- `RefCell<T>` allows changing data even when it's shared; the rules are checked while running.
- `Rc::clone` doesn't copy the data – it only increases the owner counter.

## ✍️ 4. Quick practice (warm-up)

- [ ] The cons list from the book

## 🛠 5. Mini project: `linked-structures`

**Goal:** Build a linked list and a small family tree.

Create it inside this folder: `day17-smart-pointers/linked-structures/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `linked-structures/` and run `cargo run` when you have written code.

- [`Cargo.toml`](linked-structures/Cargo.toml)
- [`src/main.rs`](linked-structures/src/main.rs)

### Requirements (do them in this order)

1. [ ] Linked list: `enum List { Node(i32, Box<List>), Nil }` with `push`, `sum`, `print`
2. [ ] Family tree: `struct Person { name: String, children: RefCell<Vec<Rc<Person>>> }`
3. [ ] Create a grandparent → 2 parents → 3 children tree
4. [ ] Print the tree with indentation (recursive function)
5. [ ] Print `Rc::strong_count` for one child and explain the number in a comment

### Example of how it should look

```text
Oma
  Papa
    Lina
    Max
  Tante
    Jonas
```

### ⭐ Bonus (only if you have time)

Add `parent: RefCell<Weak<Person>>` and print a child's parent.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I know when to use Box vs Rc
- [ ] I used RefCell::borrow_mut
- [ ] I can explain strong_count
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 17 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day16-closures-iterators/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day18-concurrency/README.md)
