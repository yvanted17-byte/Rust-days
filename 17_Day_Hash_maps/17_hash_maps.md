# 30 Days Of Rust: Day 17 - Hash Maps

[<< Day 16](../16_Day_Strings/16_strings.md) | [Overview](../README.md) | [Day 18 >>](../18_Day_Error_handling/18_error_handling.md)

- [Hash maps](#hash-maps)
- [Creating and inserting](#creating-and-inserting)
- [Reading values](#reading-values)
- [Looping](#looping)
- [Ownership](#ownership)
- [Updating values](#updating-values)
- [Counting words](#counting-words)
- [Vectors as values](#vectors-as-values)
- [Removing](#removing)
- [Read more](#read-more)
- [Exercises: Day 17](#exercises-day-17)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: employee-directory](#project-employee-directory)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Hash maps

A `HashMap<K, V>` stores **key-value pairs**. Instead of finding a value by its position (like in a vector), I find it by its key. Like a dictionary: look up a word (the key), get its meaning (the value). Python calls this a `dict`.

Typical uses: word counts, phone books, settings, scores per player.

## Creating and inserting

`HashMap` is not imported automatically, so it needs a `use`:

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Yellow"), 50);

    println!("{:?}", scores);
}
```

- All keys have the same type, and all values have the same type.
- The order of the entries is **random**. A hash map is not sorted.

## Reading values

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert(String::from("Blue"), 10);

    let blue = scores.get("Blue");    // Option<&i32>: Some(&10)
    let red = scores.get("Red");      // None
    println!("{:?} {:?}", blue, red);

    let blue_score = scores.get("Blue").copied().unwrap_or(0);
    println!("{blue_score}");

    println!("{}", scores.contains_key("Blue")); // true
}
```

`get` returns an `Option`, because the key might not exist. `.copied()` turns `Option<&i32>` into `Option<i32>`, and `unwrap_or(0)` gives 0 for a missing key.

`scores["Blue"]` also works, but panics if the key is missing. Same rule as with vectors: use `get` when the key might not be there.

## Looping

```rust
use std::collections::HashMap;

fn main() {
    let mut ages = HashMap::new();
    ages.insert("Anna", 23);
    ages.insert("Ben", 31);

    for (name, age) in &ages {
        println!("{name}: {age}");
    }
}
```

The order is random. To print in a fixed order, collect the keys into a vector and sort it:

```rust
use std::collections::HashMap;

fn main() {
    let mut ages = HashMap::new();
    ages.insert("Ben", 31);
    ages.insert("Anna", 23);
    ages.insert("Cem", 27);

    let mut names: Vec<_> = ages.keys().collect();
    names.sort();
    for name in names {
        println!("{name}: {}", ages[name]);
    }
}
```

## Ownership

For owned types like `String`, the values are **moved** into the map:

```rust
use std::collections::HashMap;

fn main() {
    let key = String::from("color");
    let value = String::from("blue");

    let mut map = HashMap::new();
    map.insert(key, value);
    // println!("{key}"); // error: key was moved into the map
    println!("{:?}", map);
}
```

Copy types like `i32` are copied, as usual.

## Updating values

Three common situations:

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();

    // 1. overwrite: insert with an existing key replaces the value
    scores.insert("Blue", 10);
    scores.insert("Blue", 25);

    // 2. insert only if the key doesn't exist yet
    scores.entry("Yellow").or_insert(50);
    scores.entry("Blue").or_insert(50); // Blue exists, stays 25

    // 3. change the value based on the old one
    let blue = scores.entry("Blue").or_insert(0);
    *blue += 1; // 26

    println!("{:?}", scores);
}
```

`entry(key).or_insert(default)` returns a mutable reference to the value: the existing one, or the default that was just inserted. This is the pattern for counting.

## Counting words

The classic hash map example:

```rust
use std::collections::HashMap;

fn main() {
    let text = "hello world wonderful world";

    let mut counts = HashMap::new();
    for word in text.split_whitespace() {
        let count = counts.entry(word).or_insert(0);
        *count += 1;
    }

    println!("{:?}", counts); // {"world": 2, "hello": 1, "wonderful": 1} in some order
}
```

## Vectors as values

Values can be anything, including vectors. This groups items by a key:

```rust
use std::collections::HashMap;

fn main() {
    let mut by_course: HashMap<String, Vec<String>> = HashMap::new();

    by_course.entry(String::from("Math")).or_default().push(String::from("Anna"));
    by_course.entry(String::from("Math")).or_default().push(String::from("Ben"));
    by_course.entry(String::from("Art")).or_default().push(String::from("Cem"));

    println!("{:?}", by_course.get("Math")); // Some(["Anna", "Ben"])
}
```

`or_default()` inserts the type's default value (an empty `Vec` here) when the key is missing.

## Removing

```rust
use std::collections::HashMap;

fn main() {
    let mut stock = HashMap::new();
    stock.insert("apples", 5);
    stock.insert("pears", 0);

    let removed = stock.remove("pears"); // Some(0)
    println!("{:?} {:?}", removed, stock);
    println!("{}", stock.len());
}
```

## Read more

- [Ch. 8.3 Storing Keys with Associated Values in Hash Maps](https://doc.rust-lang.org/book/ch08-03-hash-maps.html)

## Exercises: Day 17

### Exercises: Level 1

1. Create a hash map with 4 countries and their capitals. Print the capital of one country.
2. Use `get` with a country that isn't in the map and print a friendly message.
3. Loop over the map and print every pair.
4. Remove one country and print the length of the map.

### Exercises: Level 2

1. Count how often each letter appears in `"mississippi"`.
2. Count the words in a sentence and print them sorted alphabetically.
3. Store students and their grades as `HashMap<String, Vec<f64>>` and print each student's average.
4. Find the most common word in a text.

### Exercises: Level 3

1. Given a list of numbers, use a hash map to find the mode (the number that appears most often).
2. Group a list of words by their first letter: `HashMap<char, Vec<&str>>`.

## Project: `employee-directory`

The company directory exercise from the end of chapter 8, done properly.

Everything goes in [`employee-directory/`](employee-directory/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](employee-directory/Cargo.toml)
- [`src/main.rs`](employee-directory/src/main.rs)

### Steps

1. [ ] Commands: `Add Sally to Engineering`, `List Engineering`, `List all`, `Remove Sally from Engineering`, `Quit`
2. [ ] Store data in `HashMap<String, Vec<String>>`
3. [ ] `List` prints names sorted alphabetically
4. [ ] `List all` prints departments sorted, each with its people
5. [ ] Unknown command -> helpful message

### Expected output (roughly)

```text
> Add Sally to Engineering
> Add Amir to Sales
> List all
Engineering: Sally
Sales: Amir
```

### Bonus

Word frequency mode: `Count <sentence>` prints each word and how often it appears.

### Checklist

- [ ] I used `entry().or_insert()`
- [ ] I used `.get()` instead of `[ ]` where data might be missing
- [ ] I sorted with `.sort()`

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #28](https://github.com/yvanted17-byte/Rust-days/issues/28). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 16](../16_Day_Strings/16_strings.md) | [Overview](../README.md) | [Day 18 >>](../18_Day_Error_handling/18_error_handling.md)
