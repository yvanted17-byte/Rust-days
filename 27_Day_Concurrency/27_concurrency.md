# 30 Days Of Rust: Day 27 - Concurrency

[<< Day 26](../26_Day_Smart_pointers/26_smart_pointers.md) | [Overview](../README.md) | [Day 28 >>](../28_Day_Patterns/28_patterns.md)

- [Doing several things at once](#doing-several-things-at-once)
- [Starting a thread](#starting-a-thread)
- [move closures](#move-closures)
- [Getting results back](#getting-results-back)
- [Channels: sending messages](#channels-sending-messages)
- [Shared state: Arc and Mutex](#shared-state-arc-and-mutex)
- [Send and Sync](#send-and-sync)
- [Which approach?](#which-approach)
- [Read more](#read-more)
- [Exercises: Day 27](#exercises-day-27)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: parallel-word-count](#project-parallel-word-count)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Doing several things at once

Concurrency means parts of a program run independently, at the same time. Modern computers have several CPU cores, and using them can make programs much faster. The problem: when several threads share data, very hard bugs can happen (data races, deadlocks). Rust calls its approach *fearless concurrency*: the ownership and type rules catch most of these bugs at compile time.

## Starting a thread

```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..5 {
            println!("spawned thread: {i}");
            thread::sleep(Duration::from_millis(1));
        }
    });

    for i in 1..3 {
        println!("main thread: {i}");
        thread::sleep(Duration::from_millis(1));
    }

    handle.join().unwrap(); // wait for the spawned thread to finish
}
```

- `thread::spawn` takes a closure and runs it in a new thread.
- The order of the output changes from run to run. The operating system decides which thread runs when.
- `join()` waits until the thread is done. Without it, the program might end before the thread finishes, because when `main` ends, all threads are stopped.

## move closures

A thread might live longer than the function that started it. So it can't just borrow local variables:

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(move || {
        println!("Here's a vector: {:?}", v);
    });

    // println!("{:?}", v); // error: v was moved into the thread
    handle.join().unwrap();
}
```

Without `move`, the compiler says the closure may outlive `main`'s `v`. With `move`, the thread takes ownership, and the problem is gone.

## Getting results back

`join()` returns whatever the thread's closure returns:

```rust
use std::thread;

fn main() {
    let mut handles = Vec::new();

    for id in 1..=3 {
        handles.push(thread::spawn(move || {
            let sum: u64 = (1..=id * 1_000_000).sum();
            (id, sum)
        }));
    }

    for h in handles {
        let (id, sum) = h.join().unwrap();
        println!("thread {id}: {sum}");
    }
}
```

## Channels: sending messages

One way for threads to work together: they don't share data at all, they send messages. A channel has a sender (`tx`) and a receiver (`rx`):

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    for id in 0..3 {
        let tx = tx.clone(); // every thread gets its own sender
        thread::spawn(move || {
            tx.send(format!("hello from thread {id}")).unwrap();
        });
    }
    drop(tx); // drop the original sender, so the loop below can end

    for message in rx {
        println!("{message}");
    }
}
```

- `mpsc` stands for *multiple producer, single consumer*: many senders, one receiver.
- `send` **moves** the value into the channel. The sending thread can't use it anymore, so there's no way to change it after sending.
- `for message in rx` waits for messages and ends when all senders are dropped. That's why the original `tx` must be dropped too.

## Shared state: Arc and Mutex

The other way: threads share the same data, but only one at a time can change it. A `Mutex` (*mutual exclusion*) is a lock around data:

```rust
use std::sync::Mutex;

fn main() {
    let m = Mutex::new(5);
    {
        let mut num = m.lock().unwrap(); // get the lock
        *num = 6;
    } // the lock is released here automatically
    println!("m = {:?}", m);
}
```

To give several threads access to the same `Mutex`, it needs several owners. `Rc` isn't safe across threads, so there is `Arc` (*atomic reference counted*), which works the same but is thread-safe:

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            let mut num = counter.lock().unwrap();
            *num += 1;
        }));
    }

    for h in handles {
        h.join().unwrap();
    }

    println!("Result: {}", *counter.lock().unwrap()); // always 10
}
```

`Arc<Mutex<T>>` for threads is the same idea as `Rc<RefCell<T>>` inside one thread.

If I try to use `Rc` instead of `Arc` here, the code doesn't compile: the compiler says `Rc` cannot be sent between threads safely. This is Rust catching a concurrency bug before the program even runs.

## Send and Sync

Two marker traits make this possible:

- `Send`: the value can be moved to another thread.
- `Sync`: the value can be referenced from several threads at once.

Almost all types are `Send` and `Sync` automatically. `Rc` and `RefCell` are not. I don't implement these traits myself, I just read them in error messages.

## Which approach?

- Threads work on separate pieces and report results: channels, or the return value of `join`.
- Threads need to update the same data: `Arc<Mutex<T>>`.
- Keep the time a lock is held short. Get the lock, do the change, let it go.

## Read more

- [Ch. 16.1 Using Threads to Run Code Simultaneously](https://doc.rust-lang.org/book/ch16-01-threads.html)
- [Ch. 16.2 Transfer Data Between Threads with Message Passing](https://doc.rust-lang.org/book/ch16-02-message-passing.html)
- [Ch. 16.3 Shared-State Concurrency](https://doc.rust-lang.org/book/ch16-03-shared-state.html)

## Exercises: Day 27

### Exercises: Level 1

1. Start one thread that prints the numbers 1 to 5 and wait for it with `join`.
2. Run the first example several times. Is the output always in the same order?
3. Move a `Vec` into a thread with `move` and print it there.
4. Start 4 threads that each print their number.

### Exercises: Level 2

1. Each of 4 threads adds up a quarter of the numbers from 1 to 1,000,000 and returns its result through `join`. Print the total.
2. Send 5 messages from one thread to `main` through a channel.
3. Use `Arc<Mutex<Vec<String>>>` so that 3 threads can each push a message into the same list.

### Exercises: Level 3

1. Replace `Arc` with `Rc` in the counter example and read the full error message. Which trait is missing?
2. Use `std::time::Instant` to compare how long adding up the numbers from 1 to 100,000,000 takes with 1 thread and with 4 threads.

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

### Checklist

- [ ] I used `move` closures
- [ ] I used channels AND Mutex
- [ ] No data races (the compiler checked it!)

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #38](https://github.com/yvanted17-byte/Rust-days/issues/38). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 26](../26_Day_Smart_pointers/26_smart_pointers.md) | [Overview](../README.md) | [Day 28 >>](../28_Day_Patterns/28_patterns.md)
