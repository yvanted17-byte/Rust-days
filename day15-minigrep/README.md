# Day 15 – I/O Project: Building minigrep

[⬅ Previous day](../day14-testing/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day16-closures-iterators/README.md)

**Time:** about 2–3 hours (1 h reading · 30 min practice · 1–1.5 h mini project)

## 📖 1. Read

- [Ch. 12 An I/O Project](https://doc.rust-lang.org/book/ch12-00-an-io-project.html)

> Tip: type every code example yourself. Do not copy-paste. Your fingers learn too.

## 🎯 2. Goals for today

- Read command line arguments
- Read files, separate logic into lib.rs
- Use environment variables and stderr

## 🧠 3. Key concepts (simple words)

| Concept | What it means |
|---|---|
| `std::env::args()` | command line arguments |
| `fs::read_to_string` | read a whole file |
| `eprintln!` | print errors to stderr |
| `env::var` | read environment variables |

## 💡 Code example explained

Read the code first, then the explanation under it. Type it yourself and run it.

```rust
use std::env;
use std::fs;

pub fn search<'a>(query: &str, text: &'a str) -> Vec<&'a str> {
    let mut results = Vec::new();
    for line in text.lines() {
        if line.contains(query) { results.push(line); }
    }
    results
}

fn main() {
    let args: Vec<String> = env::args().collect();
    if args.len() < 3 {
        eprintln!("Usage: minigrep <query> <file>");
        std::process::exit(1);
    }
    let text = fs::read_to_string(&args[2]).expect("cannot read file");
    for line in search(&args[1], &text) { println!("{line}"); }
}
```

**What happens here:**

- `env::args()` – the words typed after the program name. `args[0]` is the program itself.
- `fs::read_to_string` reads a whole file into a String.
- `eprintln!` prints to the *error* output, so errors don't mix with real results.
- `std::process::exit(1)` stops the program; `1` signals 'error' to the terminal.

## ✍️ 4. Quick practice (warm-up)

- [ ] Follow the whole chapter and type the code yourself

## 🛠 5. Mini project: `minigrep-plus`

**Goal:** Your own grep with extra features.

Create it inside this folder: `day15-minigrep/minigrep-plus/`

### 📁 Starter files (empty – you write the code)

Open a terminal in `minigrep-plus/` and run `cargo run` when you have written code.

- [`Cargo.toml`](minigrep-plus/Cargo.toml)
- [`src/main.rs`](minigrep-plus/src/main.rs)
- [`src/lib.rs`](minigrep-plus/src/lib.rs)

### Requirements (do them in this order)

1. [ ] Everything from the book (search, case-insensitive with `IGNORE_CASE=1`)
2. [ ] Flag `-n` prints line numbers
3. [ ] Flag `-c` prints only the count of matching lines
4. [ ] Flag `-v` prints lines that do NOT match
5. [ ] Tests for every search function

### Example of how it should look

```text
$ cargo run -- -n rust poem.txt
3: rust is fun
7: I love rust
```

### ⭐ Bonus (only if you have time)

Support searching several files: `minigrep word a.txt b.txt` and show the file name.

## ✅ 6. Self-check – did I gain the skills?

Tick every box before you mark the day as done in the overview table.

- [ ] All logic is in lib.rs
- [ ] Errors go to stderr
- [ ] Every flag has a test
- [ ] I can explain today's topic out loud in 2 minutes (practise presenting!)
- [ ] I committed and pushed my code: `git add . && git commit -m "Day 15 done" && git push`

## 📝 7. My notes

**Date finished:** 

**What I learned (3 sentences in my own words):**

- 

**What was hard:**

- 

**Questions I still have:**

- 

---

[⬅ Previous day](../day14-testing/README.md) · [🏠 Overview](../README.md) · [Next day ➡](../day16-closures-iterators/README.md)
