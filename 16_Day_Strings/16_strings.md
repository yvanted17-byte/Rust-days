# 30 Days Of Rust: Day 16 - Strings

[<< Day 15](../15_Day_Vectors/15_vectors.md) | [Overview](../README.md) | [Day 17 >>](../17_Day_Hash_maps/17_hash_maps.md)

- [Two string types](#two-string-types)
- [Creating Strings](#creating-strings)
- [Growing a String](#growing-a-string)
- [Why there is no s[0]](#why-there-is-no-s0)
- [Going through text](#going-through-text)
- [char methods](#char-methods)
- [Common String methods](#common-string-methods)
- [Building a String step by step](#building-a-string-step-by-step)
- [Converting](#converting)
- [Read more](#read-more)
- [Exercises: Day 16](#exercises-day-16)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: caesar-cipher](#project-caesar-cipher)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Two string types

Rust has two main types for text, and that confuses everyone at first:

| | `String` | `&str` |
|---|---|---|
| What it is | owned, growable text on the heap | a borrowed view into text |
| Can change? | yes (if `mut`) | no |
| Created by | `String::from("..")`, `.to_string()`, `format!` | `"literals"`, slicing `&s[..]` |
| Use it for | storing text in structs, building text | function parameters, reading text |

A simple rule that works most of the time: **store** `String`, **pass around** `&str`.

## Creating Strings

```rust
fn main() {
    let a = String::new();                 // empty
    let b = String::from("hello");
    let c = "hello".to_string();
    let d = format!("{} {}", b, "world"); // build text from pieces
    println!("[{a}] {b} {c} {d}");
}
```

## Growing a String

```rust
fn main() {
    let mut s = String::from("foo");
    s.push_str("bar"); // add a &str
    s.push('!');       // add a single char
    println!("{s}");   // foobar!

    let hello = String::from("Hello, ");
    let world = String::from("world");
    let joined = hello + &world; // hello is moved here, world is only borrowed
    println!("{joined}");
}
```

The `+` operator takes ownership of the left side, which is surprising. For anything more than two pieces, `format!` is easier and doesn't move anything:

```rust
fn main() {
    let s1 = String::from("tic");
    let s2 = String::from("tac");
    let s3 = String::from("toe");
    let s = format!("{s1}-{s2}-{s3}");
    println!("{s} {s1}"); // s1 still works
}
```

## Why there is no s[0]

In many languages `s[0]` gives the first character. In Rust it doesn't compile:

```text
let s = String::from("hello");
let h = s[0]; // error: the type `str` cannot be indexed by `{integer}`
```

The reason is UTF-8. Rust strings are stored as UTF-8 bytes, and one character can be 1 to 4 bytes long:

```rust
fn main() {
    println!("{}", "hello".len()); // 5 bytes
    println!("{}", "hällo".len()); // 6 bytes, ä needs 2
    println!("{}", "Здравствуйте".len()); // 24 bytes for 12 letters
}
```

So "the character at position 0" would need a slow search, and "the byte at position 0" might be half a character. Rust doesn't guess which one I mean and makes me choose.

## Going through text

I choose with `chars()` (characters) or `bytes()` (raw bytes):

```rust
fn main() {
    let word = "Grüße";

    for c in word.chars() {
        print!("{c} ");
    }
    println!();
    println!("{} chars, {} bytes", word.chars().count(), word.len());

    let first = word.chars().next();   // Some('G')
    let third = word.chars().nth(2);   // Some('ü')
    println!("{:?} {:?}", first, third);
}
```

Slicing with `&s[0..2]` still works, but only at character boundaries. `&"Grüße"[0..3]` would panic, because byte 3 is in the middle of `ü`.

## char methods

Single characters have lots of helpful methods:

```rust
fn main() {
    let c = 'a';
    println!("{}", c.is_alphabetic());    // true
    println!("{}", '7'.is_ascii_digit()); // true
    println!("{}", ' '.is_whitespace());  // true
    println!("{}", c.to_ascii_uppercase()); // A
    println!("{}", c as u8);              // 97
    println!("{}", (b'a' + 2) as char);   // c
}
```

The last two lines are the trick behind today's project: letters are numbers, so I can shift them.

## Common String methods

```rust
fn main() {
    let text = "  Rust, Python, Go  ";

    println!("{}", text.trim());
    println!("{}", text.to_uppercase());
    println!("{}", text.replace("Go", "Java"));
    println!("{}", text.contains("Python"));
    println!("{:?}", text.find("Python")); // Some(8), byte position

    let langs: Vec<&str> = text.trim().split(", ").collect();
    println!("{:?}", langs);               // ["Rust", "Python", "Go"]

    let joined = langs.join(" | ");
    println!("{joined}");

    let reversed: String = "stressed".chars().rev().collect();
    println!("{reversed}");                // desserts
}
```

`.collect()` turns a sequence of values into a collection. The type annotation (`Vec<&str>` or `String`) tells it what to build. Iterators come on Day 25.

## Building a String step by step

When creating text in a loop, start with an empty `String` and `push`:

```rust
fn censor(text: &str) -> String {
    let mut result = String::new();
    for c in text.chars() {
        if "aeiou".contains(c) {
            result.push('*');
        } else {
            result.push(c);
        }
    }
    result
}

fn main() {
    println!("{}", censor("programming is fun"));
}
```

## Converting

```rust
fn main() {
    let n = 42;
    let s = n.to_string();          // number -> String
    let back: i32 = s.parse().unwrap(); // String -> number
    let slice: &str = &s;           // String -> &str
    let owned: String = slice.to_owned(); // &str -> String
    println!("{s} {back} {slice} {owned}");
}
```

## Read more

- [Ch. 8.2 Storing UTF-8 Encoded Text with Strings](https://doc.rust-lang.org/book/ch08-02-strings.html)

## Exercises: Day 16

### Exercises: Level 1

1. Build the text `"I love Rust"` from three separate words with `push_str` and `push(' ')`.
2. Print the number of bytes and the number of chars of `"Müller"`.
3. Print each character of your name on its own line.
4. Turn `"hello world"` into `"HELLO WORLD"` and `"Hello world"` (only the first letter uppercase).

### Exercises: Level 2

1. Write `fn count_vowels(s: &str) -> usize` that also counts uppercase vowels.
2. Write `fn reverse_words(s: &str) -> String` (`"I like Rust"` -> `"Rust like I"`).
3. Write `fn is_palindrome(s: &str) -> bool` that ignores spaces and case (`"Never odd or even"`).
4. Split `"name=Anna;age=23;city=Berlin"` into its three parts and print each key and value.

### Exercises: Level 3

1. Write `fn compress(s: &str) -> String` that turns `"aaabccdddd"` into `"a3b1c2d4"`.
2. Write `fn title_case(s: &str) -> String` that makes the first letter of every word uppercase.

## Project: `caesar-cipher`

A program that encrypts and decrypts messages with the Caesar cipher: every letter is shifted by a fixed number in the alphabet (with shift 3, `a` becomes `d`).

Everything goes in [`caesar-cipher/`](caesar-cipher/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](caesar-cipher/Cargo.toml)
- [`src/main.rs`](caesar-cipher/src/main.rs)

### Steps

1. [ ] `fn shift_char(c: char, shift: u8) -> char` that shifts `a-z` and `A-Z` and wraps around (`z` + 1 = `a`)
2. [ ] Everything that is not a letter (spaces, numbers, `!`, umlauts) stays the same
3. [ ] `fn encrypt(text: &str, shift: u8) -> String` and `fn decrypt(text: &str, shift: u8) -> String`
4. [ ] Ask the user for a mode (`e` or `d`), a shift and a text
5. [ ] Check: decrypting an encrypted text gives the original back

### Expected output (roughly)

```text
Mode (e/d): e
Shift: 3
Text: Hello, World!
Result: Khoor, Zruog!
```

### Bonus

Crack mode: try all 26 shifts on an encrypted text and print each result, so you can spot the readable one.

### Checklist

- [ ] Upper and lower case both work and wrap around
- [ ] I used `chars()` and built a new `String`
- [ ] I can explain why `s[0]` doesn't work in Rust

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #27](https://github.com/yvanted17-byte/Rust-days/issues/27). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 15](../15_Day_Vectors/15_vectors.md) | [Overview](../README.md) | [Day 17 >>](../17_Day_Hash_maps/17_hash_maps.md)
