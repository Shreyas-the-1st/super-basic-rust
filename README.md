# 🦀 Super Basic Rust

**A hands-on journey into Rust programming, from language fundamentals to systems programming and computational biology.**

This repository documents my progression through Rust using practical exercises, small programs, and experiments.

The objective is to establish a strong foundation in Rust while gradually exploring its applications in systems programming, scientific computing, and bioinformatics.

---

## 🎯 Learning Objectives

- Understand Rust syntax, variables, and data types.
- Explore Boolean logic, comparison operators, and expressions.
- Develop problem-solving skills through practical exercises.
- Learn conditional statements, loops, and functions.
- Understand ownership, borrowing, and memory safety.
- Explore Rust's applications in scientific computing and bioinformatics.

---

## 📂 Repository Structure

```text
super-basic-rust/
│
├── boolean_comparison.rs
├── solar_conditions.rs
├── README.md
└── .gitignore
```

---

## 🧪 Exercises

### 01. Boolean Comparison

**File:** `boolean_comparison.rs`

A simple program that compares two integer values and evaluates a Boolean expression.

**Concepts explored:**
- Integer data types (`i32`)
- Boolean data types (`bool`)
- Comparison operators (`>=`)
- Variable initialization
- Console output using `println!`

### 02. Solar Conditions Checker

**File:** `solar_conditions.rs`

A logical condition checker that evaluates whether environmental conditions satisfy a set of requirements for solar energy production.

**Conditions evaluated:**
- Sunny weather
- Wind speed below a specified threshold
- Solar panel output below a specified threshold
- Temperature above 20°C OR absence of clouds

**Concepts explored:**
- Boolean expressions
- Logical AND (`&&`)
- Logical OR (`||`)
- Logical NOT (`!`)
- Compound logical expressions
- Floating-point and integer data types

---

## ⚙️ Requirements

- Linux, macOS, or Windows
- [Rust toolchain](https://www.rust-lang.org/tools/install)
- `rustc` compiler
- Git

Verify your installation:

```bash
rustc --version
git --version
```

---

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/Shreyas-the-1st/super-basic-rust.git

cd super-basic-rust
```

### Running the exercises

Each exercise is an independent Rust program and can be compiled directly using `rustc`.

**Boolean Comparison**

```bash
rustc boolean_comparison.rs -o boolean_comparison
./boolean_comparison
```

**Solar Conditions Checker**

```bash
rustc solar_conditions.rs -o solar_conditions
./solar_conditions
```

The `-o` flag specifies the name of the compiled executable.

---

## 🛠️ Development Workflow

My current workflow involves:

- Writing individual Rust programs.
- Compiling directly using `rustc`.
- Testing program output through the terminal.
- Tracking changes with Git and GitHub.
- Maintaining descriptive filenames and documentation for each exercise.

---

## 🗺️ Learning Roadmap

| Stage | Focus |
|---|---|
| 01 | Variables and data types |
| 02 | Boolean logic and comparison operators |
| 03 | Conditional statements and loops |
| 04 | Functions and modular programming |
| 05 | Ownership and borrowing |
| 06 | Structs, enums and pattern matching |
| 07 | Collections and error handling |
| 08 | Systems programming and CLI development |
| 09 | Scientific computing and bioinformatics |

---

## 🔬 Long-Term Direction

Rust offers an interesting combination of performance, memory safety, and low-level control.

I intend to explore its applications in:

- Systems programming
- Command-line development
- Scientific computing
- Computational biology
- Bioinformatics tooling

This repository will serve as a record of that progression.

---

## 👨‍💻 Author

**Shreyas Bhat**

GitHub: [@Shreyas-the-1st](https://github.com/Shreyas-the-1st)

*Learning Rust, one program at a time.* 🦀

---

*This is a personal learning repository. Programs and documentation will evolve as I progress through the language.*
