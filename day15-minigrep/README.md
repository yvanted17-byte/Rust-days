# Day 15 - I/O Project: minigrep

[← Day 14](../day14-testing/README.md) | [Overview](../README.md) | [Day 16 →](../day16-closures-iterators/README.md)

**Time:** 3-4 hours

## Reading

- [Ch. 12 An I/O Project](https://doc.rust-lang.org/book/ch12-00-an-io-project.html)

## Goals

- Read command line arguments
- Read files, separate logic into lib.rs
- Use environment variables and stderr

## Key ideas

| Concept | Meaning |
|---|---|
| `std::env::args()` | command line arguments |
| `fs::read_to_string` | read a whole file |
| `eprintln!` | print errors to stderr |
| `env::var` | read environment variables |

## Example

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

- `env::args()`: the words typed after the program name. `args[0]` is the program itself.
- `fs::read_to_string` reads a whole file into a String.
- `eprintln!` prints to the *error* output, so errors don't mix with real results.
- `std::process::exit(1)` stops the program; `1` signals 'error' to the terminal.

## Warm-up

- [ ] Follow the whole chapter and type the code yourself

## Project: `minigrep-plus`

My own version of grep with a few extra flags.

Everything goes in [`minigrep-plus/`](minigrep-plus/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](minigrep-plus/Cargo.toml)
- [`src/main.rs`](minigrep-plus/src/main.rs)
- [`src/lib.rs`](minigrep-plus/src/lib.rs)

### Steps

1. [ ] Everything from the book (search, case-insensitive with `IGNORE_CASE=1`)
2. [ ] Flag `-n` prints line numbers
3. [ ] Flag `-c` prints only the count of matching lines
4. [ ] Flag `-v` prints lines that do NOT match
5. [ ] Tests for every search function

### Expected output (roughly)

```text
$ cargo run -- -n rust poem.txt
3: rust is fun
7: I love rust
```

### Bonus

Support searching several files: `minigrep word a.txt b.txt` and show the file name.

## Checklist

- [ ] All logic is in lib.rs
- [ ] Errors go to stderr
- [ ] Every flag has a test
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

[← Day 14](../day14-testing/README.md) | [Overview](../README.md) | [Day 16 →](../day16-closures-iterators/README.md)
