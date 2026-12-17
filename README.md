# Java Calculator Projects — CLI Calculator, Swing GUI Calculator and History Calculator

![Java](https://img.shields.io/badge/Java-core%20Java-orange) ![Java Swing](https://img.shields.io/badge/GUI-Java%20Swing-blue) ![Beginner friendly](https://img.shields.io/badge/level-beginner-green)

Three beginner Java calculator projects in one repository — a command-line calculator, a Java Swing GUI calculator, and a Swing calculator that saves calculation history to a file — built by Thushan Rathnayaka, a Sri Lankan software student in Japan, to practise core Java, Swing event handling and file I/O step by step.

## What are these Java calculator projects?

Three standalone versions of a basic arithmetic calculator (+, −, ×, ÷), each in its own folder with its own README and screenshot. Version 01 runs in the terminal, version 02 adds a Swing button GUI, and version 03 adds a History button that logs every calculation to `history.txt`.

## The three calculator versions

| Folder | What it is | Key classes |
|---|---|---|
| `01-calculator-cmd/` | Command-line calculator using `Scanner` | `Main` |
| `02-calculator-gui/` | Java Swing calculator GUI | `Main`, `Calculator extends JFrame` |
| `03-calculator-history/` | Swing calculator with history file | `Main`, `Calculator extends JFrame` |

## Features

- Basic arithmetic in all three versions.
- CLI divide-by-zero and invalid-operator messages (01).
- Swing GUI digit/operator/C/= buttons (02, 03).
- Calculation history saved to `history.txt` with History popup (03).
- Screenshot in each version's `screenshots/` folder.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Core Java (JDK 8 or newer) |
| GUI | Java Swing / AWT events (02, 03) |
| File I/O | `java.nio.file.Files` writing `history.txt` (03) |
| Build | No build tool; compile with `javac` |

## How the versions relate

```mermaid
flowchart LR
    V1[01 calculator cmd - Scanner CLI] --> V2[02 calculator gui - Swing buttons]
    V2 --> V3[03 calculator history - Swing plus history.txt]
    V3 --> History[(history.txt log file)]
```

## Project structure

```text
calculator-projects-Java-/
├── 01-calculator-cmd/ (README, screenshots, src/Main.java)
├── 02-calculator-gui/ (README, screenshots, src/Main.java + Calculator.java)
└── 03-calculator-history/ (README, screenshots, src/Main.java + Calculator.java + history.txt)
```

## How to run

Prerequisite: JDK 8 or newer. In each version's `src/` folder: `javac Main.java` (plus `Calculator.java` for 02/03), then `java Main`. Version 03 reads/writes `history.txt` relative to the launch folder.

## FAQ

**Which version should a beginner start with?** 01 for core Java, then 02 for Swing, then 03 for file I/O.

**Does the history calculator need a database?** No — plain text file via `java.nio.file.Files`.

## Project summary

| Field | Detail |
|---|---|
| Project | Java Calculator Projects |
| Author | Thushan Rathnayaka, Sri Lankan software student in Japan |
| Tech | Core Java, Java Swing, file I/O |
| Purpose | Beginner learning progression: CLI → Swing GUI → GUI with history |
| Status | Three standalone versions with READMEs and screenshots |

## Author

Thushan Rathnayaka — GitHub: https://github.com/tt25304025-dev · Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
