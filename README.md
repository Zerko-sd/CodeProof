<img src="art.svg" width="160" alt="CodeProof icon: a pixel-drawn checked box.">

# CodeProof

**Proves things about ordinary Python.**

Tests check the inputs you thought of. CodeProof checks all of them. You write down what a function promises, and CodeProof tells you whether that promise holds for **every** valid input. If it doesn't, you get the exact input that breaks it, already confirmed against your real code.

## The problem

Most bugs live at the edges: the empty list, the zero, the value exactly on a threshold, the `None` nobody expected. Unit tests only cover the cases someone remembered to write. A refactor that "should behave the same" usually ships on hope.

## What you can ask it

| Question | What you get |
|---|---|
| **Does this function keep its promise?** | A proof that it holds for every valid input, or the one input that breaks it. |
| **Can this function crash?** | Every way it can fail: division by zero, a missing key, an index out of range, `None` used as a number, a failed assert, a database constraint violated. Each one comes with the input that triggers it. |
| **Are these two versions the same?** | A yes for every input, or the input where the old and new versions disagree. Made for refactors and rewrites. |
| **Where are the edges?** | The inputs sitting exactly on, and just beside, every decision the code makes, written out as a pytest file you can keep. |

## What using it is like

1. Add a short promise above a function: what it needs going in, and what it guarantees coming out. A promise can also say *when* the function is supposed to raise.
2. Save the file. In VS Code, crashes and broken promises are underlined where they happen, and each function gets a verdict above it.
3. Open the verdict for the full picture:
   - **Paths:** every route through the function. Hover one to light up the lines it runs.
   - **Input map:** every input coloured by the route it takes, with crashes marked. The borders between colours are the function's decision boundaries.
   - **Proof:** what's proved, what fails, and why.
   - **Boundaries:** the edge inputs, each run on the real code.
   - **Compare:** this function against another, input by input.

It also runs from the command line.

## Built for real backends

Plain functions are the easy case. CodeProof also understands what backend code touches every day: web status codes, request validation, and database rules, including how NULL behaves and when a constraint gets violated.

## Honest limits

It understands a well-defined subset of Python, and it tells you when something is outside that subset instead of guessing. Loops and collections are checked up to a size you choose.

## Status

Built solo, 2026. Works today as a command-line tool, a language server, a visual interface, and a packaged VS Code extension.

The source is private. This page explains what it does, not how. For a demo, message me on [LinkedIn](https://www.linkedin.com/in/nitishworks/).

---

[Nitish Kumar](https://github.com/Zerko-sd) · designer and research engineer, Chennai
