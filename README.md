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
