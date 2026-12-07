# Day 18 – Fearless Concurrency

[⬅ Previous day](../day17-smart-pointers/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day19-patterns/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 16.1 Threads](https://doc.rust-lang.org/book/ch16-01-threads.html)
- [Ch. 16.2 Message Passing](https://doc.rust-lang.org/book/ch16-02-message-passing.html)
- [Ch. 16.3 Shared State](https://doc.rust-lang.org/book/ch16-03-shared-state.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Start threads and join them
- Send data with channels
- Share data with Arc<Mutex<T>>

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `thread::spawn + move` | run code in parallel |
| `mpsc::channel` | many senders, one receiver |
| `Arc<Mutex<T>>` | thread-safe shared, mutable data |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
use std::sync::{mpsc, Arc, Mutex};
use std::thread;

fn main() {
    // 1) channels
    let (tx, rx) = mpsc::channel();
    for id in 0..3 {
        let tx = tx.clone();
        thread::spawn(move || {
            tx.send(format!("thread {id} done")).unwrap();
        });
    }
    drop(tx);                                  // close original sender
    for msg in rx { println!("{msg}"); }

    // 2) shared counter
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];
    for _ in 0..10 {
        let c = Arc::clone(&counter);
        handles.push(thread::spawn(move || { *c.lock().unwrap() += 1; }));
    }
    for h in handles { h.join().unwrap(); }
    println!("count = {}", *counter.lock().unwrap());
}
```

**What happens here:**

- `thread::spawn` runs code in parallel. `move` gives the thread ownership of the variables it uses.
- `mpsc::channel()` – a pipe: threads `send`, main thread receives with `for msg in rx`.
- `Arc` = `Rc` that is safe between threads. `Mutex` = only one thread can change the value at a time (`lock()`).
- `join()` waits until a thread is finished.

## ✍️ 4. Quick practice (warm-up)

- [ ] Spawn 5 threads that each print their number

## 🛠 5. Mini project: `parallel-word-count`

**Goal:** Count words in several files at the same time.

Create it inside this folder: `day18-concurrency/parallel-word-count/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `parallel-word-count/` and run `cargo run` when you have written code.

- [`Cargo.toml`](parallel-word-count/Cargo.toml)
- [`src/main.rs`](parallel-word-count/src/main.rs)

### Requirements (do them in this order)

1. [ ] Create 4 text files with different texts
2. [ ] Start one thread per file
3. [ ] Each thread counts words and sends `(filename, count)` through a channel
4. [ ] Main thread receives and prints results and total
5. [ ] Version 2: use `Arc<Mutex<HashMap<String, usize>>>` to count each word across all files, print the top 10

### Example of how it should look

```text
a.txt: 120 words
b.txt: 98 words
Total: 410 words
Top words: the (31), rust (12), ...
```

### ⭐ Bonus (only if you have time)

Measure the time with `std::time::Instant` for 1 thread vs 4 threads.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] I used `move` closures
- [ ] I used channels AND Mutex
- [ ] No data races (the compiler checked it!)
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 18 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day17-smart-pointers/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day19-patterns/README.md)
