# 30 Days Of Rust

| Day | Topic | Project | Status |
|:-:|---|---|:-:|
| 01 | [Introduction](./01_Day_Introduction/01_introduction.md) | `greeter` | todo |
| 02 | [Guessing Game](./02_Day_Guessing_game/02_guessing_game.md) | `guess-plus` | todo |
| 03 | [Variables](./03_Day_Variables/03_variables.md) | `profile-card` | todo |
| 04 | [Data Types](./04_Day_Data_types/04_data_types.md) | `type-explorer` | todo |
| 05 | [Functions](./05_Day_Functions/05_functions.md) | `unit-converter` | todo |
| 06 | [Control Flow](./06_Day_Control_flow/06_control_flow.md) | `number-tools` | todo |
| 07 | [Ownership](./07_Day_Ownership/07_ownership.md) | `ownership-lab` | todo |
| 08 | [References and Borrowing](./08_Day_References_and_borrowing/08_references_and_borrowing.md) | `name-tools` | todo |
| 09 | [Slices](./09_Day_Slices/09_slices.md) | `text-stats` | todo |
| 10 | [Structs](./10_Day_Structs/10_structs.md) | `movie-cards` | todo |
| 11 | [Methods](./11_Day_Methods/11_methods.md) | `grade-book` | todo |
| 12 | [Enums and match](./12_Day_Enums_and_match/12_enums_and_match.md) | `enum-calculator` | todo |
| 13 | [Option and if let](./13_Day_Option_and_if_let/13_option_and_if_let.md) | `contact-lookup` | todo |
| 14 | [Modules](./14_Day_Modules/14_modules.md) | `calculator-modules` | todo |
| 15 | [Vectors](./15_Day_Vectors/15_vectors.md) | `shopping-list` | todo |
| 16 | [Strings](./16_Day_Strings/16_strings.md) | `caesar-cipher` | todo |
| 17 | [Hash Maps](./17_Day_Hash_maps/17_hash_maps.md) | `employee-directory` | todo |
| 18 | [Error Handling](./18_Day_Error_handling/18_error_handling.md) | `config-reader` | todo |
| 19 | [Generics](./19_Day_Generics/19_generics.md) | `generic-tools` | todo |
| 20 | [Traits](./20_Day_Traits/20_traits.md) | `shapes` | todo |
| 21 | [Lifetimes](./21_Day_Lifetimes/21_lifetimes.md) | `text-highlighter` | todo |
| 22 | [Testing](./22_Day_Testing/22_testing.md) | `tested-stack` | todo |
| 23 | [Minigrep](./23_Day_Minigrep/23_minigrep.md) | `minigrep-plus` | todo |
| 24 | [Closures](./24_Day_Closures/24_closures.md) | `price-rules` | todo |
| 25 | [Iterators](./25_Day_Iterators/25_iterators.md) | `student-pipeline` | todo |
| 26 | [Smart Pointers](./26_Day_Smart_pointers/26_smart_pointers.md) | `linked-structures` | todo |
| 27 | [Concurrency](./27_Day_Concurrency/27_concurrency.md) | `parallel-word-count` | todo |
| 28 | [Patterns](./28_Day_Patterns/28_patterns.md) | `command-shell` | todo |
| 29 | [Cargo and Crates](./29_Day_Cargo_and_crates/29_cargo_and_crates.md) | `json-notes` | todo |
| 30 | [Final Project](./30_Day_Final_project/30_final_project.md) | `todo-cli` | todo |

Status is one of: `todo`, `in progress`, `done`.

## About this repo

This is my 30-day path through Rust, from "hello world" to a real command line app. I set it up like the popular 30 Days Of Python challenge: one folder per day, and each folder has a lesson, exercises and a small project.

The order follows [The Rust Programming Language](https://doc.rust-lang.org/book/) (the official Rust book), but the topics are cut into smaller pieces so that one day stays doable next to uni. Every lesson links to the book chapters it is based on, so I can read the long version when something isn't clear.

A "day" means one study session, not one calendar day. 3-4 days a week is realistic for me, and that's fine.

## What a day looks like

Every day folder has the same parts:

- **The lesson** (`NN_topic.md`): explanations and small code examples
- **Exercises** at the end of the lesson, in three levels:
  - Level 1: small tasks to check that I got the basics
  - Level 2: a bit more thinking
  - Level 3: harder, optional when I'm short on time
- **A project**: a Cargo project in its own folder. `Cargo.toml` is ready and the code files are empty, so I write everything myself.
- **A `solutions/` folder** where anyone can share their exercises and project code, each person in a folder with their GitHub username.

## How I work through a day

1. Read the lesson. I type the code examples myself instead of copy-pasting, it sticks much better.
2. Do the Level 1 and Level 2 exercises (Level 3 if I have time). For quick exercises I use a scratch project: `cargo new scratch`.
3. Build the project and go through its checklist.
4. Update the table above and add a line to the learning journal below.
5. Commit and push:

   ```bash
   git add .
   git commit -m "Day 01 done"
   git push
   ```

If I don't finish a day in one session, I continue next time. Being consistent matters more than being fast.

## Setup

1. Install Rust from https://rustup.rs (on Windows it also asks for the Visual Studio C++ Build Tools, install those too)
2. Check that it works: `rustc --version` and `cargo --version`
3. Editor: VS Code with the **rust-analyzer** extension
4. Clone the repo and open the folder in VS Code:

   ```bash
   git clone https://github.com/yvanted17-byte/Rust-days.git
   ```

5. Extra practice when I have time: [Rustlings](https://github.com/rust-lang/rustlings) (small exercises) and [Rust by Example](https://doc.rust-lang.org/rust-by-example/)

## Contributing

Learning together is more fun, so everyone is welcome to join, beginners too. You can:

- solve tasks from the [daily issues](https://github.com/yvanted17-byte/Rust-days/labels/daily%20tasks) (every exercise has a task number) and share your code in the `solutions/` folder of that day
- fix typos, unclear explanations or broken code examples
- add exercises, project ideas or translations
- pick one of the [open issues](https://github.com/yvanted17-byte/Rust-days/issues), the ones labelled `good first issue` are a good start

[CONTRIBUTING.md](CONTRIBUTING.md) explains everything step by step, including how to make your first pull request.

## Learning journal

One line per study session. Short is fine.

| Date | Day | Time spent | One thing I learned |
|---|:-:|---|---|
| | | | |

## Milestones

- [ ] Day 07: I understand ownership
- [ ] Day 15: I can build programs with structs, enums and vectors
- [ ] Day 23: I built my own grep tool
- [ ] Day 30: I built a real todo app with tests and file storage
