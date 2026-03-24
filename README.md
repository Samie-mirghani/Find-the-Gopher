# Find the Gopher

A desktop Java puzzle game that modernizes Minesweeper-style gameplay with a risk-based reveal mechanic and gopher-themed win/loss logic.

## Overview

Find the Gopher is an 8x8, Swing-based board game where players strategically mark tiles, confirm reveals, and avoid hidden gophers while clearing safe spaces. The project demonstrates event-driven UI architecture, board-state management, and reusable tile abstractions suitable for coursework, game logic experimentation, and foundational Java GUI practice.

## Key Features

- **Interactive 8x8 game board** rendered with Java Swing components (`JPanel`, `JButton`, `JTextArea`, dialogs).
- **Three-state tile interaction model** (covered → question mark → reveal confirmation).
- **Board generation logic** for placing gophers and calculating neighboring danger counts.
- **Recursive/propagated reveal behavior** for safe tile expansion via board reveal methods.
- **Win validation workflow** through a submit action that checks whether all gophers were correctly identified.
- **Full-board reveal on terminal states** (win/loss) for immediate player feedback.

## Tech Stack

- **Language:** Java
- **UI Framework:** Java Swing / AWT
- **Architecture Style:** Object-oriented, event-driven desktop application
- **Assets:** Local image-based tile icons (`back.png`, number icons, gopher image, etc.)

## System Architecture

The application follows a straightforward UI-to-domain flow:

1. `project3Main` initializes the app window and loads `GUISetup`.
2. `GUISetup` builds the visual board and registers `ActionListener` handlers for each tile and submit button.
3. User actions are forwarded to the `board` domain object, which tracks tile states, gopher placement, reveal behavior, and win conditions.
4. The UI layer requests tile images/state from `board` and updates button icons/output text accordingly.
5. On submit or gopher reveal, the board transitions to a final state and all tiles are shown.

## Setup & Installation

### Prerequisites

- Java 8+ (JDK recommended)
- A desktop environment capable of running Swing applications

### Run from existing compiled classes

```bash
java project3Main
```

### Recompile (if you have all source files)

```bash
javac *.java
java project3Main
```

> Note: This repository currently includes compiled classes for `board` and `project3Main`; if source files are missing, running from classes is the fastest path.

## Suggested GitHub Topics/Tags

- `java`
- `swing`
- `desktop-game`
- `minesweeper`
- `event-driven`
- `oop`
- `game-development`
- `computer-science-education`
