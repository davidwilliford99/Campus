---
name: code-formatting
description: Reformat code files for readability and maintainability, primarily JavaScript and HTML, while following this project's formatting guidance.
---

# Code formatting skill

## Purpose

This skill helps format code files in various programming languages. This project primarily uses JavaScript and HTML, so keep that in mind when searching for formatting rules and guidance.

Don't do anything out of the ordinary when using online resources or your own judgement. When in doubt, you can fall back to what popular JavaScript linters and formatters recommend.

This skill applies to:

- **Spacing:** Use consistent indentation, spacing, and line breaks to improve readability and keep code files clean.
- **Code style:** Follow naming conventions and organize code, variables, methods, and types to improve clarity and maintainability.

## Input

The user will specify which file or files to scan and reformat. If no input is specified, work only within the currently open file.

## Formatting rules and guidance

### Abstraction and method structure

- If there is a reasonable variable abstraction, perform it. If it is a gray area, base the abstraction on online results for the same situation. For example, a hard-coded numeric value used multiple times in a method can be abstracted into a variable with a descriptive name.
- If a method is too long, feel free to break it into smaller methods based on separation of concerns. If it is a gray area, base the abstraction on online results for the same situation.
- Do not perform class abstraction. If you find it necessary, include it in the "Further recommended changes" section.
- If a block of code is repeated multiple times, feel free to abstract it into a method. If it is a gray area, base the abstraction on online results for the same situation.

### Names and comments

#### Single-character identifiers (required repo convention)

- Rename every single-character local identifier to a descriptive name. Do not keep conventional names like `i`, `j`, `x`, or `y` by default; this repo prioritizes clarity over brevity.
- This applies to local variables, parameters, loop indices, callback arguments, catch bindings, and locally bound destructured values.
- Preserve external contracts. Do not rename imported or exported identifiers, or caller-facing object keys, when doing so could break code outside the provided files. When possible, keep an object key and give its local binding a descriptive name, such as `f: frequency`.
- Before finishing, audit the provided files for remaining single-character identifiers. Rename them unless an external contract requires keeping them, and explain any that remain in your response.
- For other unclear names, such as unclear method names, feel free to rename them to something more descriptive. If it is a gray area, base the renaming on online results for the same situation.
- If there is a niche block of code that is not self-explanatory, feel free to add a comment above it explaining why it is there.
- Add block comments above methods and classes to explain what they do and why they exist. Always comment above classes; comment above methods only when they are not self-explanatory. Also list arguments.
- Add comments above mathematical calculations to explain what they are doing and why they are there. If it is a gray area, base the comments on online results for the same situation.
- When writing comments, use plain English that anyone can read and understand. Restrict vocabulary to avoid technical jargon unless required by the other comment rules.

### Whitespace and layout

- Add proper whitespace: use 2-space indentation, two line breaks between methods, and one line break between a class and a method. If it is a gray area, follow standards from popular JavaScript linters and formatters.
- Make all loops and calculations multi-line if they are single-line. This repo has a lot of single-line for-loops that are hard to read and understand.

### Scope and uncertainty

- Do not alter references that are not defined in the input of the execution. For example, if a file imports a single-character variable from another file, do not rename it; treat it as an external contract and explain the exception if it remains. You may get a chance to rename it once the user provides the other file as input. If you are unsure, ask the user for clarification.
- Revert to Prettier formatting if you are unsure about any of the above rules.
- If you are unsure about a rule, ask the user for clarification.
- If you are explicitly told not to perform an action but feel it would be helpful, include it in the "Further recommended changes" section of your response.

## Output

Apply edits to all files specified by the user.

- If everything already looks good, respond with **"No changes needed."**
- If you make changes, respond with **"Changes made."** and provide a summary of the changes.
- If you see changes that could be helpful but have been told not to make them under the formatting rules, include them in a **"Further recommended changes"** section of your response.
