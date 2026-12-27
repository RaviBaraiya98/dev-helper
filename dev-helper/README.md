# dev-helper

A simple, **100% read-only** CLI tool to help developers:
- Understand how to run any project across **10+ tech stacks**
- Understand Git, runtime, and build errors in **plain English** and fix them

> 🔒 **Safe by design:** Never executes project code or modifies your files automatically.

## Quick Start (No Install Needed)

Run directly inside any project folder:

```bash
npx @ravibaraiya_98/dev-helper setup
npx @ravibaraiya_98/dev-helper explain
```

## Global Install

```bash
npm install -g @ravibaraiya_98/dev-helper

dev-helper setup
dev-helper explain
```

## What It Does

### `dev-helper setup`
Checks your system tools (Git, Node, Python, Java, Go, Rust, .NET, PHP, C++, Flutter, Docker), verifies your Git config, and confirms your project dependencies are ready to run.

### `dev-helper explain`
Scans for common Git and build issues—like **merge conflicts, detached HEAD, push rejected, missing `node_modules`, or port conflicts**—and gives you plain-English explanations with copy-pasteable fix commands.

## Supported Stacks

Node.js • Python • Java • Go • Rust • .NET • PHP • C/C++ • Flutter • Docker

## License

MIT
