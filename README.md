# Linux Shell Scripting Assignment

A collection of 12 Bash shell scripts with their questions, source code and sample output, presented as a terminal-themed website.

**Live website:** https://chhipachetan1-lab.github.io/YOUR-REPO-NAME/

| | |
|---|---|
| **Student** | Chetan Chhipa |
| **Course** | BCA, 1st Semester |
| **College** | Dezyne École College |
| **Subject** | Linux / Shell Scripting |

---

## About the project

This repository contains my Linux shell scripting assignment. Each program is written in Bash and covers a core topic: input and output, conditions, loops, arrays, strings and arithmetic.

The website shows every program in the same format:

- the question
- the full source code with Linux-style syntax colours and a **Copy** button
- the sample output, shown as it appears in a real terminal

The assignment is also available as a PDF in this repository.

## Programs

| No. | Program | Concepts used |
|:---:|---|---|
| 1 | Sum of digits of a three digit number | `while`, `%`, `/` |
| 2 | Total marks and percentage of three subjects | Arithmetic expansion |
| 3 | Largest of two numbers | `if else` |
| 4 | Youngest age, eldest age and their difference | `if elif else` ladder |
| 5 | Simple calculator (`+`, `-`, `/`, `*`) | `case` statement |
| 6 | Factorial of a number | `while` loop |
| 7 | Reverse of a number | `while` loop |
| 8 | Sort 10 numbers in ascending order | Arrays, Bubble Sort |
| 9 | Count prime numbers among 10 numbers | Arrays, nested loops |
| 10 | Concatenate two strings | String variables |
| 11 | Convert a string to uppercase and lowercase | `${str^^}`, `${str,,}` |
| 12 | Check an Armstrong number | `while`, `**`, `${#num}` |

## Repository structure

```
.
├── index.html            # Assignment website
├── README.md             # Project documentation
├── Assignment.pdf        # Assignment in PDF format
└── scripts/
    ├── assi1.sh
    ├── assi2.sh
    ├── ...
    └── assi12.sh
```

Update the file names above to match your repository.

## How to run a script

Requirements: a Linux terminal (or WSL on Windows) with **Bash 4.0 or newer**. Programs 8, 9 and 11 use arrays and case conversion, which need Bash.

```bash
# 1. Clone the repository
git clone https://github.com/chhipachetan1-lab/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME/scripts

# 2. Run any program
bash assi1.sh

# Or make it executable
chmod +x assi1.sh
./assi1.sh
```

> If you run a script with `sh` instead of `bash`, programs that use arrays or `${var^^}` will fail. Always use `bash`.

## Sample run

```text
chetan@linux:~$ bash assi12.sh
Enter A number
153
153 Is Armstrong Number
```

## Website features

- Terminal-style dark theme with syntax colours for Bash
- Fixed Program List sidebar with one-click navigation
- Copy button for every script
- Responsive layout for desktop and mobile

## Built with

- Bash
- HTML, CSS and JavaScript (single file, no external libraries)
- GitHub Pages for hosting

## Author

**Chetan Chhipa**
BCA 1st Semester, Dezyne École College

GitHub: [@chhipachetan1-lab](https://github.com/chhipachetan1-lab)

---

© 2026 Chetan Chhipa. All rights reserved.
