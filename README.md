# Quiz CLI

Quiz CLI (`quiz-cli`) is an interactive Node.js terminal game for practicing programming concepts. Its bundled question bank has five multiple-choice questions each in **JavaScript Basics**, **Node.js Fundamentals**, and **General Programming**.

The game shows a progress bar, gives feedback and explanations after each answer, and finishes with a score, percentage, and review of any missed questions. You can play another round without restarting the program.

## Prerequisites

- Node.js 18 or newer, as declared in `package.json`.
- An interactive terminal. The display uses ANSI colors, Unicode characters, and emoji.
- npm is needed only for the npm scripts. There are no third-party dependencies to install and no environment variables to configure.

## Setup and run

Clone the repository using Git and enter the project directory:

```sh
 git clone https://github.com/asishRana14/test-app.git
 cd test-app
```

**The checked-in layout does not run as-is.** `index.js` imports three modules from `src/` and reads the question bank from `data/questions.json`, but `main` stores all four files at the root. To try the game without changing the source, make local copies at the expected paths. From the project root, in a POSIX-compatible shell:

```sh
mkdir -p src data
cp colors.js input.js quiz.js src/
cp questions.json data/
npm start
```

You can run `node index.js` instead of `npm start` after preparing the same layout. Both commands use `index.js` as the entry point. If startup reports `ERR_MODULE_NOT_FOUND`, check the three module copies under `src/`. If it reports `ENOENT` for `questions.json`, check the copy under `data/`.

## How to play

1. Enter the displayed number for a category, then choose **All questions**, **3 questions**, or **5 questions**. The shorter choices are shown only if the category has enough questions. A shorter round takes the first requested number of questions from the category and shuffles that subset; it does not randomly sample the whole category.
2. Press Enter to start. Enter the displayed number for each answer. The game tells you whether you were correct, shows the correct option if you missed it, and prints the explanation when present. Press Enter between questions when prompted.
3. Review the final score and any missed questions. Enter `y` to play again or `n` to exit.

## Project structure

The source and question bank are checked in at the root:

| File | Purpose |
| --- | --- |
| `index.js` | Loads the JSON question bank relative to the entry point, then runs the category, round length, and replay menus. |
| `input.js` | Wraps Node.js `readline` for numbered menus, confirmations, and Enter prompts. |
| `quiz.js` | Shuffles questions, tracks progress and score, and displays feedback and results. |
| `colors.js` | Styles terminal output with ANSI escape codes. |
| `questions.json` | Stores categories, questions, answer options, and explanations. |
| `package.json` | Declares the ES module format, Node.js requirement, and npm scripts. |

## Editing the question bank

In the root `questions.json`, each key under `categories` identifies a category with a display `name` and a `questions` array. Each question has a `question` string, an `options` array, an `answer` index, and an optional `explanation`. The stored index is zero-based: `"answer": 2` marks the third option, which a player selects by entering `3`. After editing the root file, copy it to `data/questions.json` again before restarting the game.

## Tests and build

`npm test` invokes `node --test`. The checked-in repository has no test files, so the command does not verify quiz behavior. There is no build script or build step.

## License

`package.json` declares the MIT license. The repository does not include a separate license file.
