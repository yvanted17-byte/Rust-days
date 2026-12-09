# 30 Days Of Rust: Day 06 - Control Flow

[<< Day 05](../05_Day_Functions/05_functions.md) | [Overview](../README.md) | [Day 07 >>](../07_Day_Ownership/07_ownership.md)

- [Control flow](#control-flow)
- [if, else if, else](#if-else-if-else)
- [if is an expression](#if-is-an-expression)
- [loop](#loop)
- [Loop labels](#loop-labels)
- [while](#while)
- [for and ranges](#for-and-ranges)
- [Remainder and FizzBuzz](#remainder-and-fizzbuzz)
- [Read more](#read-more)
- [Exercises: Day 06](#exercises-day-06)
  - [Exercises: Level 1](#exercises-level-1)
  - [Exercises: Level 2](#exercises-level-2)
  - [Exercises: Level 3](#exercises-level-3)
- [Project: number-tools](#project-number-tools)
  - [Steps](#steps)
  - [Expected output (roughly)](#expected-output-roughly)
  - [Bonus](#bonus)
  - [Checklist](#checklist)
- [Community solutions](#community-solutions)

## Control flow

Control flow decides which code runs and how often. Rust has `if` for decisions and three kinds of loops: `loop`, `while` and `for`.

## if, else if, else

```rust
fn main() {
    let temperature = 18;

    if temperature > 25 {
        println!("It's hot");
    } else if temperature > 15 {
        println!("It's nice");
    } else {
        println!("It's cold");
    }
}
```

- No brackets are needed around the condition.
- The braces `{ }` are always required, even for one line.
- The condition **must** be a `bool`. Unlike some other languages, `if 1 { }` doesn't compile. Write `if x != 0 { }` instead.

Comparison and logic operators:

| Operator | Meaning |
|---|---|
| `==` / `!=` | equal / not equal |
| `<` `>` `<=` `>=` | smaller, bigger, smaller or equal, bigger or equal |
| `&&` | and |
| `\|\|` | or |
| `!` | not |

```rust
fn main() {
    let age = 20;
    let has_ticket = true;

    if age >= 18 && has_ticket {
        println!("You can enter");
    }
    if !has_ticket || age < 18 {
        println!("Sorry, no entry");
    }
}
```

## if is an expression

Because `if` is an expression, it can give a value. This replaces the "ternary operator" from other languages:

```rust
fn main() {
    let points = 72;
    let result = if points >= 50 { "passed" } else { "failed" };
    println!("You {result}");
}
```

Both branches must have the **same type**. `if x { 5 } else { "five" }` doesn't compile.

## loop

`loop` repeats forever until `break`:

```rust
fn main() {
    let mut count = 0;
    loop {
        count += 1;
        if count == 3 {
            continue; // skip the rest of this round
        }
        println!("count = {count}");
        if count >= 5 {
            break;
        }
    }
}
```

- `continue` jumps to the next round.
- `break` leaves the loop.
- `count += 1` is short for `count = count + 1`.

A `loop` can even return a value with `break`:

```rust
fn main() {
    let mut n = 1;
    let first_big_power = loop {
        n *= 2;
        if n > 1000 {
            break n;
        }
    };
    println!("{first_big_power}"); // 1024
}
```

## Loop labels

With nested loops, `break` only leaves the inner loop. A label (starting with `'`) lets me break the outer one:

```rust
fn main() {
    'outer: for x in 1..=3 {
        for y in 1..=3 {
            if x * y == 4 {
                println!("found 4 at x={x}, y={y}");
                break 'outer;
            }
        }
    }
}
```

## while

`while` repeats as long as a condition is true:

```rust
fn main() {
    let mut countdown = 3;
    while countdown > 0 {
        println!("{countdown}...");
        countdown -= 1;
    }
    println!("Go!");
}
```

## for and ranges

`for` goes through every element of something. It's the loop I'll use most:

```rust
fn main() {
    for i in 1..5 {
        print!("{i} "); // 1 2 3 4
    }
    println!();

    for i in 1..=5 {
        print!("{i} "); // 1 2 3 4 5
    }
    println!();

    for i in (1..=3).rev() {
        print!("{i} "); // 3 2 1
    }
    println!();
}
```

- `1..5` goes from 1 to 4. The end is **not** included.
- `1..=5` goes from 1 to 5. The `=` includes the end.
- `.rev()` goes backwards.

`for` also works on arrays:

```rust
fn main() {
    let grades = [1.3, 2.0, 2.7];
    let mut sum = 0.0;
    for grade in grades {
        sum += grade;
    }
    println!("average: {:.2}", sum / grades.len() as f64);
}
```

Using `for` over an array is safer than a `while` loop with an index, because I can never read past the end.

## Remainder and FizzBuzz

`%` gives the remainder of a division. `10 % 3` is `1`. It's how I check if a number is divisible by another: `n % 3 == 0`. The classic loop exercise uses it:

```rust
fn main() {
    for n in 1..=15 {
        if n % 15 == 0 {
            println!("FizzBuzz");
        } else if n % 3 == 0 {
            println!("Fizz");
        } else if n % 5 == 0 {
            println!("Buzz");
        } else {
            println!("{n}");
        }
    }
}
```

The order of the checks matters: `15` must be checked first, otherwise `15` would print `Fizz`.

## Read more

- [Ch. 3.5 Control Flow](https://doc.rust-lang.org/book/ch03-05-control-flow.html)

## Exercises: Day 06

### Exercises: Level 1

1. Check if a number is positive, negative or zero and print the result.
2. Print the numbers from 1 to 10 with a `for` loop, then from 10 to 1.
3. Print all even numbers from 0 to 20 (hint: `%`).
4. Write a `while` loop that counts down from 5 and prints `Liftoff!`.
5. Use `if` as an expression to store `"adult"` or `"minor"` in a variable.

### Exercises: Level 2

1. Add up all numbers from 1 to 100 with a loop (the result is 5050).
2. Print a multiplication table from 1 to 5 using two nested `for` loops.
3. Use `loop` and `break` with a value to find the first number above 100 that is divisible by 7.
4. Go through an array of 6 temperatures and print the highest and the lowest one.

### Exercises: Level 3

1. Print this pattern with loops:

   ```text
   #
   ##
   ###
   ####
   #####
   ```

2. Print all prime numbers below 50.
3. Find the first pair `(x, y)` with `x` and `y` from 1 to 20 where `x * x + y * y == 400`, using a loop label to stop both loops.

## Project: `number-tools`

One app with a few small number tools behind a menu.

Everything goes in [`number-tools/`](number-tools/). `Cargo.toml` is already set up and the code files are empty. Run it with `cargo run` from inside that folder.

- [`Cargo.toml`](number-tools/Cargo.toml)
- [`src/main.rs`](number-tools/src/main.rs)

### Steps

1. [ ] Menu with 4 tools + quit
2. [ ] Tool 1: FizzBuzz up to N
3. [ ] Tool 2: multiplication table of N (1..=10), nicely aligned with `{:>4}`
4. [ ] Tool 3: first N Fibonacci numbers (use `u64`)
5. [ ] Tool 4: is N a prime number? (use a `for` loop and `break`)

### Expected output (roughly)

```text
Choose: 4
N: 97
97 is a prime number
```

### Bonus

Tool 5: print all primes between 1 and N, 10 per line.

### Checklist

- [ ] I used every loop type at least once
- [ ] I used `if` as an expression
- [ ] I know the difference between `..` and `..=`

## Community solutions

The exercises and the project of this day are numbered as tasks in [issue #17](https://github.com/yvanted17-byte/Rust-days/issues/17). Pick a task there and share your code in the [`solutions/`](solutions/) folder, or have a look at how others solved it. [CONTRIBUTING.md](../CONTRIBUTING.md) explains how to add your files.

---

[<< Day 05](../05_Day_Functions/05_functions.md) | [Overview](../README.md) | [Day 07 >>](../07_Day_Ownership/07_ownership.md)
