# Chapter 090 - Use Version Control in an Android Project

Version control records project history and makes collaboration safer. A Git repository tracks source files and selected configuration so changes can be reviewed, shared, and restored.

## Start with a clean project history

```bash
git init
git status
git add app/src/main
git commit -m "Add initial Android app"
```

A commit is a snapshot with a message. Keep commits focused so another developer can understand what changed and why.

## Ignore generated and private files

Android projects generate build outputs and local machine configuration. Keep those out of version control. Use a project `.gitignore` for build directories, IDE-local files, and secrets. Do not ignore source code, Gradle wrapper files, or shared project settings required to build the app.

Never commit signing keys, passwords, access tokens, local databases containing personal data, or machine-specific absolute paths.

## Branch and review changes

Create a branch for a focused change, implement and test it, review the diff, then merge through the team's normal process.

```bash
git switch -c feature/task-filter
git status
git diff
git add app/src/main
git commit -m "Add task filtering"
```

Before committing, inspect the staged diff, not only the working tree. This catches accidental secrets and generated artifacts.

## Resolve conflicts carefully

A conflict means Git cannot choose between overlapping edits. Read both versions, understand intent, edit the file to the desired result, run tests, and mark it resolved. Do not blindly choose one side for source code or project configuration.

## Questions with answers

1. **What does a commit store?** A snapshot of selected project changes with metadata and a message.
2. **Should build outputs be committed?** Usually no; they are generated and reproducible.
3. **Why inspect the staged diff?** It shows exactly what the next commit will contain.
4. **Should API secrets be placed in a private-looking source file and committed?** No. A Git history can preserve the secret even after deleting the line.
5. **What should happen after resolving a merge conflict?** Review the result and run appropriate tests before committing.

## Solved exercises

1. **A keystore was committed.** Treat it as exposed, rotate or replace it through the supported process, and remove it from tracked history according to repository policy.
2. **A commit includes a large generated build directory.** Remove it from tracking, add an ignore rule, and recommit the intended source changes.
3. **A branch includes unrelated formatting and feature work.** Split changes into focused commits or branches where practical.
4. **A conflict appears in a Gradle file.** Compare both dependency/configuration changes and combine the intended valid result, then build and test.

## Solved coding challenge: safe commit checklist

```text
1. Run git status and review every changed file.
2. Run git diff and inspect the actual content.
3. Stage only the intended Android source and documentation.
4. Run the relevant tests or build checks.
5. Run git diff --cached and check for secrets or generated files.
6. Commit with a short, behavior-focused message.
```

This sequence creates a reviewable and safer commit. If a secret is found in history, deleting it in a later commit is not sufficient; revoke and rotate it.

## Chapter recap

Use focused commits, branches, `.gitignore`, and careful diff review. Keep generated artifacts and credentials out of Git, resolve conflicts based on intent, and test before merging.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
