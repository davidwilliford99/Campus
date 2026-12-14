---
name: write-tests
description: Write focused JavaScript unit tests for a user-provided source file, using Vitest and placing tests under the repository's test directory.
---

# Write unit tests

## Purpose

Write focused unit tests for a source code file provided by the user. This repo primarily uses JavaScript and ES modules, so use the project's existing JavaScript conventions.

Use **Vitest** as the test library. It supports this repo's ES module setup and provides test, assertion, and mocking utilities in one package.

## Input

The user provides a source code file to test.

- If no source file is specified, ask the user which file to use.
- If the input is not a JavaScript source file, check for existing test tooling before proceeding. Ask the user how to proceed if the file's language or test setup is unsupported.

## Test location

Put all tests under the repository-root `test/` directory. Mirror the source file's path relative to the repository root, and insert `.test` before its extension.

For example:

- `src/player.js` → `test/src/player.test.js`
- `tools/build.mjs` → `test/tools/build.test.mjs`

Create `test/` and any required parent directories if they do not exist. If a matching test file already exists, read it first and extend it without duplicating tests or overwriting unrelated work.

## Workflow

1. Read the source file and the directly relevant code it imports. Identify its observable behavior, dependencies, and existing conventions before writing tests.
2. Check `package.json` for Vitest and an existing test script.
   - If Vitest is already installed, use it.
   - If it is not installed, add it as a development dependency with `npm install --save-dev vitest`.
   - If there is no test script, add one that runs `vitest run`. Preserve all existing scripts.
3. Create or extend the corresponding test file under `test/`.
4. Write a small set of tests for meaningful behavior and edge cases. Prefer observable results over implementation details. Use Vitest mocks for external dependencies when needed.
5. Run the new or updated test file with Vitest. Report the command and whether it passed.

## Testing guidance

- Test the behavior of the provided source file; do not broaden the task to unrelated modules.
- Keep each test focused and use descriptive test names.
- Cover important normal cases and relevant edge cases, including invalid or boundary inputs where applicable.
- Add a clear comment for niche cases, explaining why the case matters or why its expected behavior may not be obvious.
- Do not add tests that merely restate the implementation or test trivial language behavior.
- Do not change production code just to make it easier to test. If behavior cannot be tested without changing production code, explain the blocker and ask the user before making that change.
- Do not hide failures with broad catches, skipped tests, or success-shaped fallbacks.
- Keep tests deterministic. Avoid network calls, real timers, random values, and dependence on test order; mock these when needed.
- Prefer Node's default environment. Do not add a DOM environment or another testing dependency unless the source file requires it; if it does, explain the need and ask the user before adding it.

## Output

- If tests are added, respond with **"Tests written."**, summarize what they cover, and report the test command and result.
- If no tests can be written safely or meaningfully, explain why and identify what input or decision is needed.