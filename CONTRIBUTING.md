# Contributing to 30 Days Of Rust

Thanks for wanting to help! This repo is a learning project, and everyone is welcome, especially beginners. You don't need to be good at Rust to contribute. Sharing a solution that you're not sure about is already useful, because other learners can compare and we can all learn from the review.

## Ways to help

- **Solve daily tasks** and share your solutions (see below)
- **Fix mistakes**: typos, broken links, code that doesn't compile, explanations that are hard to understand
- **Add exercises** or project ideas
- **Translate** a lesson into another language
- **Pick an open issue**: look at the [issues](https://github.com/yvanted17-byte/Rust-days/issues), especially the ones labelled `good first issue`

If you want to work on an issue, write a short comment like "I'd like to do this" so two people don't do the same thing.

## Daily issues and task numbers

Every day of the course has its own issue with the label [`daily tasks`](https://github.com/yvanted17-byte/Rust-days/labels/daily%20tasks), for example "Day 05 - Functions (11 tasks)". In it, every exercise of the lesson and the project has a **task number**:

- Task 1, Task 2, ... are the Level 1, 2 and 3 exercises, in the order of the lesson
- the last task is the project of that day

To take a task, write a comment in the issue, for example `I'm taking task 3`. Several people can solve the same task, that's fine and interesting to compare. The comment just helps everyone see what's being worked on.

## Sharing your solutions

Every day folder has a `solutions/` folder. Inside it, create a folder with **your GitHub username** and put one file per task there:

```text
05_Day_Functions/
├── 05_functions.md
├── unit-converter/            <- the empty starter project, don't change it
└── solutions/
    ├── README.md
    └── your-username/         <- your folder
        ├── task01.rs          <- Task 1
        ├── task02.rs          <- Task 2
        └── unit-converter/    <- the project (a Cargo project)
```

Name the files after the task number with two digits (`task01.rs`, `task09.rs`, `task10.rs`), so they're sorted correctly. A task without code (like "explain in your own words") can be a `.md` file instead, for example `task05.md`.

Rules for solutions:

1. Only add or change files inside **your own** folder.
2. Don't change the starter project next to the lesson. Copy it into your folder if you want to start from it.
3. Your code should compile: run `cargo build` (or `rustc file.rs` for single files) before you open the pull request.
4. Don't upload `target/` folders. They're build output and are ignored by `.gitignore` anyway.
5. Comments in your code are welcome. Explaining your thinking helps others.
6. It's fine if your solution is different from someone else's. There is usually more than one good way.

## Step by step: your first pull request

If you've never made a pull request before, this is all you need.

1. **Fork** the repo: click "Fork" at the top right of the [repo page](https://github.com/yvanted17-byte/Rust-days). This makes your own copy on GitHub.
2. **Clone** your fork to your computer:

   ```bash
   git clone https://github.com/YOUR-USERNAME/Rust-days.git
   cd Rust-days
   ```

3. **Create a branch** for your change:

   ```bash
   git checkout -b day05-task03
   ```

4. **Add your files**, for example in `05_Day_Functions/solutions/YOUR-USERNAME/`.
5. **Commit and push**:

   ```bash
   git add .
   git commit -m "Day 05 - Task 3"
   git push origin day05-task03
   ```

6. **Open a pull request**: go to your fork on GitHub. A button "Compare & pull request" appears. Click it, give it a title like `Day 05 - Task 3`, fill in the short template and send it. Mention the daily issue (for example `Part of #16`), but don't write "Closes", because the daily issue stays open for others.

I'll look at it and either merge it or leave a comment. Don't worry about making mistakes, they're easy to fix in a pull request.

## Changing a lesson

The lessons are the `NN_topic.md` files in each day folder. If you change one:

- keep the English simple: short sentences, explain new words
- every Rust code example must compile, so please test it
- keep the structure: lesson sections, then "Read more", then the exercises, then the project
- don't change the project tasks without opening an issue first

## Opening an issue

Found a problem or have an idea? [Open an issue](https://github.com/yvanted17-byte/Rust-days/issues/new/choose). There are templates for typos and unclear explanations, broken code examples, questions and new ideas. They only take a minute to fill in.

## Be kind

Everyone here is learning. Give feedback on code, not on people, and remember that a question that seems simple to you might have taken someone an hour to ask.
