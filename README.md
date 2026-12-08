# Rust Days

This is where I learn Rust, one topic at a time. Every day covers a part of [The Rust Programming Language](https://doc.rust-lang.org/book/) (the official Rust book) and ends with a small project that I build myself, so I can check if I really understood it.

A "day" means one study session, not one calendar day. With uni going on, 3-4 days a week is realistic for me, so the whole plan will take more than 20 days, and that's fine.

## Progress

Done: **0 / 20**

| Day | Topic | Project | Status | Finished |
|:-:|---|---|:-:|:-:|
| 01 | [Setup, Hello World and Cargo](day01-setup-hello-cargo/README.md) | [`greeter`](day01-setup-hello-cargo/greeter/) | todo | |
| 02 | [Programming a Guessing Game](day02-guessing-game/README.md) | [`guess-plus`](day02-guessing-game/guess-plus/) | todo | |
| 03 | [Variables, Data Types and Functions](day03-variables-types-functions/README.md) | [`unit-converter`](day03-variables-types-functions/unit-converter/) | todo | |
| 04 | [Control Flow: if, loop, while, for](day04-control-flow/README.md) | [`number-tools`](day04-control-flow/number-tools/) | todo | |
| 05 | [Ownership](day05-ownership/README.md) | [`ownership-lab`](day05-ownership/ownership-lab/) | todo | |
| 06 | [References, Borrowing and Slices](day06-references-slices/README.md) | [`text-stats`](day06-references-slices/text-stats/) | todo | |
| 07 | [Structs and Methods](day07-structs/README.md) | [`grade-book`](day07-structs/grade-book/) | todo | |
| 08 | [Enums, Option and match](day08-enums-match/README.md) | [`enum-calculator`](day08-enums-match/enum-calculator/) | todo | |
| 09 | [Packages, Crates and Modules](day09-modules-crates/README.md) | [`calculator-modules`](day09-modules-crates/calculator-modules/) | todo | |
| 10 | [Common Collections: Vec, String, HashMap](day10-collections/README.md) | [`employee-directory`](day10-collections/employee-directory/) | todo | |
| 11 | [Error Handling: panic!, Result and ?](day11-error-handling/README.md) | [`config-reader`](day11-error-handling/config-reader/) | todo | |
| 12 | [Generics and Traits](day12-generics-traits/README.md) | [`shapes`](day12-generics-traits/shapes/) | todo | |
| 13 | [Lifetimes](day13-lifetimes/README.md) | [`text-highlighter`](day13-lifetimes/text-highlighter/) | todo | |
| 14 | [Writing Automated Tests](day14-testing/README.md) | [`tested-stack`](day14-testing/tested-stack/) | todo | |
| 15 | [I/O Project: minigrep](day15-minigrep/README.md) | [`minigrep-plus`](day15-minigrep/minigrep-plus/) | todo | |
| 16 | [Closures and Iterators](day16-closures-iterators/README.md) | [`student-pipeline`](day16-closures-iterators/student-pipeline/) | todo | |
| 17 | [Smart Pointers: Box, Rc, RefCell](day17-smart-pointers/README.md) | [`linked-structures`](day17-smart-pointers/linked-structures/) | todo | |
| 18 | [Fearless Concurrency](day18-concurrency/README.md) | [`parallel-word-count`](day18-concurrency/parallel-word-count/) | todo | |
| 19 | [Patterns and Matching](day19-patterns/README.md) | [`command-shell`](day19-patterns/command-shell/) | todo | |
| 20 | [Final Project: Todo CLI](day20-final-project/README.md) | [`todo-cli`](day20-final-project/todo-cli/) | todo | |

Status is one of: `todo`, `in progress`, `done`.

## How I work through a day

1. Open the day's folder and read its README.
2. Read the book chapters. I type the code examples myself instead of copy-pasting them, it sticks much better that way.
3. Do the warm-up, then build the project inside that day's folder.
4. Go through the checklist. A day only counts as done when every box is ticked.
5. Fill in "My notes" at the bottom of the day README, then update the table above (status and date).
6. Commit and push:

   ```bash
   git add .
   git commit -m "Day 01 done"
   git push
   ```

If I don't finish in one session, I just continue next time. Being consistent matters more than being fast.

## Setup

1. Install Rust from https://rustup.rs (on Windows it also asks for the Visual Studio C++ Build Tools, install those too)
2. Check that it works: `rustc --version` and `cargo --version`
3. Editor: VS Code with the **rust-analyzer** extension
4. Clone the repo and open the folder in VS Code:

   ```bash
   git clone https://github.com/yvanted17-byte/Rust-days.git
   ```

5. Extra practice when I have time: [Rustlings](https://github.com/rust-lang/rustlings) (small exercises) and [Rust by Example](https://doc.rust-lang.org/rust-by-example/)

## Learning journal

One line per study session. Short is fine.

| Date | Day | Time spent | One thing I learned |
|---|:-:|---|---|
| | | | |

## Milestones

- [ ] Day 05: I understand ownership
- [ ] Day 10: I can build programs with structs, enums and collections
- [ ] Day 15: I built my own grep tool
- [ ] Day 20: I built a real todo app with tests and file storage
