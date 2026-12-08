# Day 18 - Fearless Concurrency

[← Day 17](../day17-smart-pointers/README.md) | [Overview](../README.md) | [Day 19 →](../day19-patterns/README.md)

**Time:** 3-4 hours

## Reading

- [Ch. 16.1 Threads](https://doc.rust-lang.org/book/ch16-01-threads.html)
- [Ch. 16.2 Message Passing](https://doc.rust-lang.org/book/ch16-02-message-passing.html)
- [Ch. 16.3 Shared State](https://doc.rust-lang.org/book/ch16-03-shared-state.html)

## Goals

- Start threads and join them
- Send data with channels
- Share data with Arc<Mutex<T>>

## Key ideas

| Concept | Meaning |
|---|---|
| `thread::spawn` + `move` | run code in parallel |
| `mpsc::channel` | many senders, one receiver |
| `Arc<Mutex<T>>` | thread-safe shared, mutable data |

## Example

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

- `thread::spawn` runs code in parallel. `move` gives the thread ownership of the variables it uses.
- `mpsc::channel()` works like a pipe. Threads `send` into it, and the main thread receives with `for msg in rx`.
- `Arc` = `Rc` that is safe between threads. `Mutex` = only one thread can change the value at a time (`lock()`).
- `join()` waits until a thread is finished.

## Warm-up

- [ ] Spawn 5 threads that each print their number

## Project: `parallel-word-count`

Count the words in several files at the same time, one thread per file.

Everything goes in [`parallel-word-count/`](parallel-word-count/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](parallel-word-count/Cargo.toml)
- [`src/main.rs`](parallel-word-count/src/main.rs)

### Steps

1. [ ] Create 4 text files with different texts
2. [ ] Start one thread per file
3. [ ] Each thread counts words and sends `(filename, count)` through a channel
4. [ ] Main thread receives and prints results and total
5. [ ] Version 2: use `Arc<Mutex<HashMap<String, usize>>>` to count each word across all files, print the top 10

### Expected output (roughly)

```text
a.txt: 120 words
b.txt: 98 words
Total: 410 words
Top words: the (31), rust (12), ...
```

### Bonus

Measure the time with `std::time::Instant` for 1 thread vs 4 threads.

## Checklist

- [ ] I used `move` closures
- [ ] I used channels AND Mutex
- [ ] No data races (the compiler checked it!)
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

[← Day 17](../day17-smart-pointers/README.md) | [Overview](../README.md) | [Day 19 →](../day19-patterns/README.md)
