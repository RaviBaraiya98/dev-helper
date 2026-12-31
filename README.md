# dev-helper

**A safe, read-only CLI that helps you figure out how to run a project and understand common developer errors.**

When you open an unfamiliar repository, two questions often slow you down:

- **“Is this project ready to run on my machine?”**
- **“What does this Git, runtime, or build error mean—and how do I fix it?”**

dev-helper aims to make those first debugging steps clearer, especially for beginners.

[![npm version](https://img.shields.io/npm/v/@ravibaraiya_98/dev-helper)](https://www.npmjs.com/package/@ravibaraiya_98/dev-helper)
[![npm downloads](https://img.shields.io/npm/dm/@ravibaraiya_98/dev-helper)](https://www.npmjs.com/package/@ravibaraiya_98/dev-helper)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./dev-helper/LICENSE)

## Try it without installing

Open a terminal in the project directory you want to inspect and run:

```bash
npx @ravibaraiya_98/dev-helper setup
npx @ravibaraiya_98/dev-helper explain
```

## Install globally

```bash
npm install -g @ravibaraiya_98/dev-helper
```

Then run these commands from your project folder:

```bash
dev-helper setup
dev-helper explain
```

## Commands

### `dev-helper setup`

Checks available development tools, detects the project type, checks Git configuration, and validates whether dependencies and the environment appear ready.

Use verbose mode to see more detail:

```bash
dev-helper setup --verbose
```

### `dev-helper explain`

Helps explain common Git, runtime, build, and system errors in plain English and suggests fixes. Examples of issues it aims to help with include merge conflicts, detached HEAD, rejected pushes, missing `node_modules`, and port conflicts.

```bash
dev-helper explain --verbose
```

## Supported ecosystems

Node.js • Python • Java • Go • Rust • .NET • PHP • C/C++ • Flutter • Docker

It can also recognize common frameworks and package managers within supported project ecosystems. Detection depends on the files and tools available in the project.

## Safety by design

dev-helper is designed as a **read-only helper**: it checks and explains, but does not execute your project code or automatically modify project files. Review any suggested command before running it.

## Who is it for?

- Beginners learning to work with existing repositories
- Developers setting up a project on a new machine
- Students working across different languages and stacks
- Anyone who wants a clearer explanation of common Git or build problems

## Feedback and contributions

This project is still evolving, and practical feedback is welcome.

- **Report a bug or suggest an improvement:** [GitHub Issues](https://github.com/RaviBaraiya98/dev-helper/issues)
- **Source code:** [GitHub repository](https://github.com/RaviBaraiya98/dev-helper)
- **Package:** [npm](https://www.npmjs.com/package/@ravibaraiya_98/dev-helper)

If you try it, please tell me what worked, what was confusing, and which project or error you tested it on. Specific feedback helps improve it for other developers too.

## License

MIT
