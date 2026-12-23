# Contributing to Hello-World

First off, thank you for taking the time to contribute! 🎉

This document explains how to report issues, propose changes, and get your work
merged. It applies to everyone — first-time contributors and long-time
maintainers alike. Following these guidelines keeps the project healthy and
makes the review process fast and friendly.

By participating in this project you agree to abide by our
[Code of Conduct](#code-of-conduct).

## Table of Contents

- [Ways to Contribute](#ways-to-contribute)
- [Code of Conduct](#code-of-conduct)
- [Before You Start](#before-you-start)
- [Development Setup](#development-setup)
- [Reporting Issues](#reporting-issues)
- [Suggesting Features](#suggesting-features)
- [Pull Request Procedure](#pull-request-procedure)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Coding Standards](#coding-standards)
- [Review Process](#review-process)
- [Getting Help](#getting-help)

## Ways to Contribute

There is no contribution too small. You can help by:

- Reporting bugs and unclear documentation.
- Suggesting new features or improvements.
- Improving documentation, examples, and comments.
- Writing tests that cover existing behaviour.
- Reviewing other people's pull requests.
- Answering questions from other users.

If you are unsure where to begin, look for issues labelled
`good first issue` or `help wanted`.

## Code of Conduct

We are committed to providing a welcoming, inclusive, and harassment-free
experience for everyone, regardless of age, body size, disability, ethnicity,
gender identity and expression, level of experience, nationality, personal
appearance, race, religion, or sexual identity and orientation.

Expected behaviour includes:

- Using welcoming and inclusive language.
- Being respectful of differing viewpoints and experiences.
- Gracefully accepting constructive criticism.
- Focusing on what is best for the community.

Unacceptable behaviour includes personal attacks, trolling, insulting or
derogatory comments, public or private harassment, and publishing others'
private information without explicit permission.

Instances of abusive, harassing, or otherwise unacceptable behaviour may be
reported to the project maintainers. All complaints will be reviewed and
investigated promptly and fairly, and the privacy and security of the reporter
will be respected.

## Before You Start

To avoid duplicated effort, please:

1. Search the existing [issues](../../issues) and [pull requests](../../pulls)
   to see whether your problem or idea has already been raised.
2. For anything larger than a small fix, open an issue first so we can agree on
   the approach before you invest time in code.
3. Keep each contribution focused. One bug fix or one feature per pull request
   is much easier to review than a large mixed change.

## Development Setup

This repository is intentionally small and has no build step or runtime
dependencies. To get started:

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally:

   ```bash
   git clone https://github.com/<your-username>/Hello-World.git
   cd Hello-World
   ```

3. **Create a branch** with a descriptive name:

   ```bash
   git checkout -b fix/typo-in-readme
   ```

4. **Make your changes**, then commit and push them to your fork:

   ```bash
   git add .
   git commit -m "docs: fix typo in README"
   git push -u origin fix/typo-in-readme
   ```

5. **Open a pull request** against the `master` branch of this repository.

If the project later gains a build step or dependencies, this section will be
updated with the exact commands to install, run, and test it.

## Reporting Issues

Good bug reports are one of the most valuable contributions you can make.
Before opening an issue, please search the tracker to make sure it has not
already been reported.

When you open a bug report, include:

- **A clear, descriptive title.**
- **What you expected to happen** and **what actually happened.**
- **Steps to reproduce** the problem, ideally as a minimal example.
- **Your environment**: operating system, version of the project, and any
  relevant tool or runtime versions.
- **Any evidence**: screenshots, logs, or error output (paste text rather than
  screenshots of text where possible).

A useful template:

```text
### Description
A short summary of the bug.

### Steps to reproduce
1. Go to '...'
2. Run '...'
3. Observe '...'

### Expected behaviour
What you expected to happen.

### Actual behaviour
What actually happened, including the full error message.

### Environment
- Project version:
- Operating system:
- Runtime / tool versions:
```

Please do **not** use the issue tracker for security vulnerabilities. Instead,
report them privately to the maintainers so a fix can be prepared before the
details are made public.

## Suggesting Features

Feature requests are welcome. When suggesting a feature, please describe:

- **The problem** you are trying to solve, and who it affects.
- **Your proposed solution**, and any alternatives you considered.
- **Why it belongs in this project** rather than in a downstream tool.

Describing the underlying problem rather than only a preferred implementation
helps us find the best solution together.

## Pull Request Procedure

Follow these steps to submit a change:

1. **Fork** the repository and create a branch off `master`. Use a name that
   describes the work, for example `fix/login-timeout` or `docs/contributing`.
2. **Make your changes.** Keep the diff focused, and update documentation and
   tests alongside the code they describe.
3. **Test your changes.** Run whatever checks the project provides and make
   sure they pass before opening the pull request.
4. **Commit** your work using the
   [commit message guidelines](#commit-message-guidelines) below.
5. **Push** your branch to your fork and open a pull request against `master`.
6. **Fill in the pull request template** (if one is provided), describing what
   changed, why, and how you verified it.
7. **Respond to review feedback.** Push follow-up commits to the same branch;
   the pull request updates automatically.

A well-formed pull request:

- Has a title that summarises the change.
- Links to the issue it resolves, for example `Closes #123`.
- Explains the *why*, not just the *what*.
- Includes tests or a clear explanation of how the change was verified.
- Keeps unrelated changes out of the diff.

### Draft Pull Requests

If you would like early feedback before your change is finished, open the pull
request as a **draft**. This signals that it is not ready to merge while still
allowing maintainers and other contributors to comment.

## Commit Message Guidelines

Write commit messages that explain the change to a future reader. We follow a
lightweight version of the [Conventional Commits](https://www.conventionalcommits.org/)
style:

```text
<type>: <short summary>

<optional body explaining what and why>

<optional footer, e.g. Closes #123>
```

Common types:

| Type       | Use for                                              |
| ---------- | ---------------------------------------------------- |
| `feat`     | A new feature                                        |
| `fix`      | A bug fix                                            |
| `docs`     | Documentation only                                   |
| `test`     | Adding or correcting tests                           |
| `refactor` | A change that neither fixes a bug nor adds a feature |
| `chore`    | Maintenance, tooling, or dependency updates          |

Guidelines:

- Use the imperative mood in the summary ("add", not "added" or "adds").
- Keep the summary under about 72 characters.
- Do not end the summary with a period.
- Separate the summary from the body with a blank line.

## Coding Standards

- Match the style, structure, and conventions of the surrounding code.
- Keep changes small and focused; large pull requests are hard to review.
- Prefer clarity over cleverness, and comment the *why*, not the *what*.
- Remove debugging output and commented-out code before submitting.
- Update the documentation whenever behaviour changes.

If the project adds automated formatters or linters, run them before you push
so that style discussions do not slow down the review.

## Review Process

- A maintainer will review your pull request, usually within a few days.
- Reviews are a conversation: questions and suggestions are about the code, not
  about you.
- At least one maintainer approval is required before a pull request is merged.
- Maintainers may ask for changes, suggest an alternative approach, or close a
  pull request that is out of scope. If a pull request is closed, you are always
  welcome to open a new one.
- Once approved, a maintainer will merge the change. Please do not merge your
  own pull request unless you have been asked to.

## Getting Help

If anything in this guide is unclear, or you are stuck on a contribution:

- Open an issue and ask your question — no question is too basic.
- Mention the maintainers in a comment on your pull request.

Thank you again for contributing. Every issue, comment, and pull request makes
this project better. 💙
