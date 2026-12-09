# 30 Days Of Rust: Day 09 - Slices

[<< Day 08](../08_Day_References_and_borrowing/08_references_and_borrowing.md) | [Overview](../README.md) | [Day 10 >>](../10_Day_Structs/10_structs.md)

- [Slices](#slices)
- [A problem without slices](#a-problem-without-slices)
- [String slices](#string-slices)
- [String literals are slices](#string-literals-are-slices)
- [Use &str for parameters](#use-str-for-parameters)
- [Useful string slice methods](#useful-string-slice-methods)
- [Array slices](#array-slices)
- [Read more](#read-more)
- [Exercises: Day 09](#exercises-day-09)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: text-stats](#project-text-stats)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Slices

A slice is a reference to **part** of a collection, for example a few characters of a `String` or a few elements of an array. Like a reference, a slice doesn't own anything.

## A problem without slices

Task: write a function that returns the first word of a sentence. Without slices I could only return the position where the word ends:

```rust
fn first_word_end(s: &String) -> usize {
    let bytes = s.as_bytes();
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return i;
        }
    }
    s.len()
}

fn main() {
    let mut s = String::from("hello world");
    let end = first_word_end(&s); // 5
    s.clear(); // the String is now empty, but `end` is still 5
    println!("{end}"); // this number means nothing anymore
}
```

The number is not connected to the string. If the string changes, the number is wrong and nobody notices.

## String slices

A string slice `&str` is a reference to a part of a `String`:

```rust
fn main() {
    let s = String::from("hello world");

    let hello = &s[0..5];  // characters 0 to 4
    let world = &s[6..11]; // characters 6 to 10
    let start = &s[..5];   // same as [0..5]
    let end = &s[6..];     // from 6 to the end
    let all = &s[..];      // the whole string

    println!("{hello} {world} {start} {end} {all}");
}
```

- `[start..end]` includes `start` but not `end`, like ranges in loops.
- The numbers are **byte** positions. For normal English text one character is one byte. Letters like `ä` or emoji use more bytes, and cutting in the middle of one makes the program panic. Day 16 covers this.

Now `first_word` can return the word itself:

```rust
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[..i];
        }
    }
    &s[..]
}

fn main() {
    let sentence = String::from("hello world");
    let word = first_word(&sentence);
    println!("First word: {word}");
}
```

And the bug from before can't happen anymore. The slice borrows the string, so `s.clear()` (which needs a mutable borrow) is refused by the compiler while `word` is still used.

## String literals are slices

Text in quotes like `"hello"` has the type `&str`. It's a slice pointing into the program file itself. That's why string literals can't be changed.

## Use &str for parameters

A function with a `&str` parameter accepts both:

```rust
fn shout(s: &str) {
    println!("{}!", s.to_uppercase());
}

fn main() {
    let owned = String::from("hello");
    shout(&owned);       // &String turns into &str automatically
    shout(&owned[1..3]); // a slice
    shout("hi");         // a literal
}
```

`&str` is more flexible than `&String`, so for read-only text parameters I'll always use `&str`.

## Useful string slice methods

Most text methods return slices or work on them:

```rust
fn main() {
    let text = "  Rust is fast and safe  ";

    println!("[{}]", text.trim());          // without spaces at both ends
    println!("{}", text.trim().len());      // length in bytes
    println!("{}", text.contains("fast"));  // true
    println!("{}", text.trim().starts_with("Rust")); // true

    for word in text.split_whitespace() {   // each word as a &str
        println!("{word}");
    }
}
```

`split_whitespace()` is the easy way to go through the words of a sentence. I'll use it a lot.

## Array slices

Slices work on arrays too. The type is `&[T]`:

```rust
fn sum(numbers: &[i32]) -> i32 {
    let mut total = 0;
    for n in numbers {
        total += n;
    }
    total
}

fn main() {
    let a = [1, 2, 3, 4, 5];
    println!("{}", sum(&a));       // 15
    println!("{}", sum(&a[1..3])); // 2 + 3 = 5
}
```

## Read more

- [Ch. 4.3 The Slice Type](https://doc.rust-lang.org/book/ch04-03-slices.html)

## Exercises: Day 09

### Exercises: Level 1

1. Create `let s = String::from("programming");` and print the slices `program`, `gram` and `ming`.
2. Write `fn first_word(s: &str) -> &str` using `split_whitespace().next()` (hint: it returns an `Option`, use `.unwrap_or("")`).
3. Print every word of a sentence on its own line with `split_whitespace()`.
4. Write `fn sum(numbers: &[i32]) -> i32` and call it with a whole array and with a part of it.

### Exercises: Level 2

1. Write `fn last_word(s: &str) -> &str`.
2. Write `fn count_words(s: &str) -> usize`.
3. Call `first_word` on a `String`, then try to `clear()` the string while still using the word afterwards. Read the error.
4. Write `fn largest(numbers: &[i32]) -> i32` that returns the biggest number in a slice.

### Exercises: Level 3

1. Write `fn second_word(s: &str) -> &str` that returns an empty string if there is no second word.
2. Try `&"häuser"[0..2]`. What happens and why?

## Project: `text-stats`

Analyse a sentence without cloning anything. Only borrowing is allowed.

Everything goes in [`text-stats/`](text-stats/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](text-stats/Cargo.toml)
- [`src/main.rs`](text-stats/src/main.rs)

### Steps

1. [ ] Read one line of text from the user
2. [ ] `fn first_word(s: &str) -> &str`
3. [ ] `fn longest_word(s: &str) -> &str`
4. [ ] `fn count_vowels(s: &str) -> usize`
5. [ ] `fn shout(s: &mut String)` that makes the text uppercase in place
6. [ ] Rule: no `.clone()` allowed in the whole project

### Expected output (roughly)

```text
Text: rust makes memory safe
First word: rust
Longest word: memory
Vowels: 7
Shout: RUST MAKES MEMORY SAFE
```

### Bonus

`fn last_word(s: &str) -> &str` and `fn word_count(s: &str) -> usize`.

### Checklist

- [ ] No `.clone()` in my code
- [ ] I can explain why two `&mut` at once is forbidden
- [ ] I know why `&str` parameters are better than `&String`

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #20](https://github.com/yvanted17-byte/Rust-days/issues/20). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 08](../08_Day_References_and_borrowing/08_references_and_borrowing.md) | [Overview](../README.md) | [Day 10 >>](../10_Day_Structs/10_structs.md)
