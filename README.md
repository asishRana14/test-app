# Quiz CLI

`quiz-cli` is an interactive terminal quiz for practicing JavaScript, Node.js, and general programming concepts. The bundled question bank has 15 multiple-choice questions: five each in JavaScript Basics, Node.js Fundamentals, and General Programming.

The quiz gives immediate feedback, shows an explanation when one is available, and lets you review missed answers after each round. The source also demonstrates JavaScript ES modules, asynchronous file loading, and terminal input with Node.js `readline`.

## Setup and run

- Use Node.js 18 or later, as declared in `package.json`.
- Use Git to clone the repository, and an interactive terminal to play. The display uses ANSI colors and Unicode characters.
- No dependency installation, environment variables, or build step are required. npm is optional if you run `node index.js` directly.

**The `main` checkout needs a local layout adjustment before it can run.** `index.js` imports its helpers from `src/` and loads the question bank from `data/`, but the tracked files are at the repository root. Without that adjustment, both start commands fail at module loading before the quiz can prompt you.

From a POSIX-compatible shell, such as Bash or Git Bash:

```sh
git clone https://github.com/asishRana14/test-app.git
cd test-app
mkdir -p src data
cp colors.js input.js quiz.js src/
cp questions.json data/
node index.js
```

After copying the files, `npm start` is equivalent to `node index.js`. If you edit the root copies later, repeat the relevant copy command before running the quiz again.

## How to play

1. Enter the number next to a category. For example, enter `1` for **JavaScript Basics**.
2. Choose **All questions**, **3 questions**, or **5 questions**. The shorter options appear only if the category has enough questions. The app takes the first requested questions from the category and then shuffles that selection; it does not shuffle the answer choices.
3. Press Enter when prompted, then enter the number next to your answer. The quiz shows your progress, marks your answer as correct or incorrect, and gives the correct answer if you missed it. Press Enter between questions when prompted.
4. Review your score, rounded percentage, and any missed answers. Enter `y` to play again or `n` to quit.

## Customize the question bank

Edit the tracked `questions.json`, then copy it to `data/questions.json` using the setup command above. The app loads the file when it starts, so restart after editing it.

The top-level `categories` object maps category IDs to objects with a display `name` and a `questions` array. Each question has a `question` string, an `options` array of strings, and an integer `answer` that indexes the correct option. An `explanation` string is optional. The terminal menu starts at 1, but `answer` is zero-based: `answer: 2` means the third option.
