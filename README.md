# Code Review Bot

[![AI Code Review](https://github.com/kunjexe/code-review-bot/actions/workflows/review.yml/badge.svg)](https://github.com/kunjexe/code-review-bot/actions/workflows/review.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A GitHub Actions bot that automatically reviews pull requests using AI. When a PR is opened or updated, it fetches the diff, sends it to an LLM for analysis, and posts the review as a PR comment.

## How it works

```
PR opened / updated
        │
        ▼
GitHub Actions workflow triggers
        │
        ▼
Fetches PR diff via GitHub API
        │
        ▼
Sends diff to OpenAI GPT-3.5
        │
        ▼
Posts review as PR comment
```

The review covers:
- Summary of what changed
- Bugs or logic errors
- Security concerns
- Suggestions for improvement
- What was done well

## Setup

1. Add your OpenAI API key as a repository secret: `Settings → Secrets → OPENAI_API_KEY`
2. Copy `.github/workflows/review.yml` and `.github/review.py` into your repo
3. Open a PR — the bot runs automatically

## Project structure

```
├── .github/
│   ├── review.py              # Fetches diff, calls OpenAI, posts comment
│   └── workflows/
│       └── review.yml         # GitHub Actions trigger config
```

## Tech stack

Python · OpenAI API · GitHub Actions · GitHub API
