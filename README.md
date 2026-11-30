<img src="art.svg" width="160" alt="CodeProof icon: a pixel-drawn checked box.">

# CodeProof

**Proves things about ordinary Python.**

You write down what a function promises: what it needs going in, and what it guarantees coming out. CodeProof either proves the promise holds for every input, or hands you the one input that breaks it. Then it runs that input on the real code, to make sure the proof isn't lying.

## What it does

- **Checks contracts.** A promise on a function is either proved or answered with a counterexample.
- **Compares two versions.** "Are these the same function?" is the question you actually have during a refactor.
- **Writes the boundary tests.** The edge cases it finds come out as ordinary pytest files you can keep.
- **Knows what backends touch.** Web status codes, request validation, and database rules, including how NULL behaves and when a constraint is violated.
- **Lives where you write code.** A command-line tool, a language server, and a VS Code extension.

## Honest limits

It understands a subset of Python, and it says so instead of guessing.

## Status

Built solo, 2026. The source is private; this page explains the idea. For a demo, message me on [LinkedIn](https://www.linkedin.com/in/nitishworks/).

---

[Nitish Kumar](https://github.com/Zerko-sd) · designer and research engineer, Chennai
