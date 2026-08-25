# Quiz CLI

An interactive command-line quiz game for learning JavaScript and general programming concepts.

## Project Overview

`quiz-cli` is a Node.js command-line application that presents multiple-choice quiz questions in the terminal. It supports category selection, question-count selection, score tracking, progress display, answer explanations, and an option to replay after finishing a quiz.

The project is implemented with native Node.js features and ES modules. It does not rely on any external npm dependencies.

## Features

- Interactive terminal quiz experience
- Category selection
- Choice of how many questions to answer
- Randomized question order
- Score tracking and final results summary
- Per-question explanations when available
- Replay option after each round
- ANSI-colored terminal output

## Requirements

- Node.js **18.0.0 or newer**

This requirement is defined in `package.json`.

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/jcromanu/elitea.git
cd elitea
```

### 2. Verify your Node.js version

```bash
node --version
```

Make sure the version is 18.0.0 or newer.

### 3. Install dependencies

This project does not declare any external npm dependencies in `package.json`, so there is nothing to install beyond Node.js itself.

If you want to initialize a local lockfile or use npm tooling, you can run:

```bash
npm install
```

## Usage

Start the quiz with npm:

```bash
npm start
```

Or run the entry file directly:

```bash
node index.js
```

### What the app does

When launched, the app will:

1. Display a welcome banner
2. Ask you to choose a category
3. Ask how many questions you want to answer
4. Present multiple-choice questions one by one
5. Show whether each answer is correct or incorrect
6. Display explanations when provided in the question data
7. Show a final score summary
8. Offer to play again

## Usage Example

Example terminal session flow:

```text
📚 QUIZ CLI
Test your programming knowledge!

Choose a category:
  1. JavaScript Basics
  2. Node.js Fundamentals
  3. General Programming

How many questions?
  1. All questions
  2. 3 questions
  3. 5 questions

Starting quiz...
Select your answer by entering the number.
```

## Questions and Content

Quiz data is stored in `data/questions.json` and currently includes these categories:

- JavaScript Basics
- Node.js Fundamentals
- General Programming

Each question includes:

- the question text
- multiple answer options
- the correct answer index
- an optional explanation

## File Structure

```text
.
├── README.md
├── index.js
├── package.json
├── data
│   └── questions.json
└── src
    ├── colors.js
    ├── input.js
    └── quiz.js
```

## How It Works

- `index.js` is the application entry point.
- `src/input.js` handles terminal input and menu selection.
- `src/quiz.js` contains the quiz logic, scoring, and results output.
- `src/colors.js` provides ANSI color helpers for terminal styling.
- `data/questions.json` stores the quiz questions.

## Scripts

Defined in `package.json`:

```bash
npm start
npm test
```

- `npm start` runs `node index.js`
- `npm test` runs `node --test`

## Notes

- The quiz uses randomized question order each time a round begins.
- The project is written as an ES module project (`"type": "module"`).
- A `.DS_Store` file is present in the repository listing, but it is not part of the application itself.

## License

This project is licensed under the MIT License, as declared in `package.json`.
