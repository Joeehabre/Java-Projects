# Java Projects by Joe Habre

<p align="left">
  <img src="https://img.shields.io/badge/Java-17%2B-orange?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/GUI-Swing-007396?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge"/>
</p>

![Build](https://github.com/Joeehabre/Java-Projects/actions/workflows/build.yml/badge.svg)

A collection of **Java 17** CLI and desktop applications by **Joe Habre (AUB)**.  
Each project is self-contained and covers a different area of Java: object-oriented design, CSV/file persistence, collections, and Swing GUI programming.

---

## Projects

| Folder | Description | Key Concepts |
|---|---|---|
| [`study-planner/`](./study-planner) | CLI study planner with priorities, due dates, tags, filtering, stats, and CSV import/export | Multi-class OOP, enums, CSV persistence, ANSI output |
| [`snake-game/`](./snake-game) | Desktop Snake built with Java Swing: live high score, pause overlay, and WASD / arrow controls | Swing, `Graphics2D`, timers, key events, collision logic |
| [`bank-account/`](./bank-account) | Multi-account CLI banking simulator with transfers and a persistent timestamped transaction log | Encapsulation, file persistence, input validation |
| [`expense-tracker/`](./expense-tracker) | Personal expense logger with category and month/year filtering, summaries, and escaped CSV storage | Stream API, collections, date filtering, CSV I/O |
| [`calculator/`](./calculator) | CLI calculator with `ans` chaining, `sqrt`, extended operations, and session history | `Deque`, exception handling, expression loop |
| [`todo-list/`](./todo-list) | Text-file-backed task manager with `[x]` / `[]` completion toggles and progress counter | `ArrayList`, file I/O, state persistence |

---

## Quick Start

**Requirements:** JDK 17+

```bash
git clone https://github.com/Joeehabre/Java-Projects.git
cd Java-Projects
```

Compile and run any project directly:

```bash
# Study Planner
cd study-planner && javac *.java && java Main

# Snake Game (Swing GUI)
cd snake-game && javac SnakeGame.java GamePanel.java && java SnakeGame

# Bank Account System
cd bank-account && javac BankAccount.java && java BankAccount

# Expense Tracker
cd expense-tracker && javac ExpenseTracker.java && java ExpenseTracker

# Calculator
cd calculator && javac Calculator.java && java Calculator

# To-Do List
cd todo-list && javac TodoApp.java && java TodoApp
```

---

## Contact

**Joe Habre**  
[joehabre48@gmail.com](mailto:joehabre48@gmail.com) · [LinkedIn](https://www.linkedin.com/in/joe-habre/) · [Instagram](https://www.instagram.com/joeehabre)

---

## License

[MIT](./LICENSE)
