# Indexter Documentation

This repository contains **two separate mdBooks** with different audiences and purposes.

## 1. Engineering Decisions Book — `decisions-book/`

For maintainers and contributors. It records why Indexter is designed the way it is:
- accepted and superseded decisions
- rejected alternatives
- architecture choices
- debugging investigations
- performance experiments
- unresolved engineering questions

## 2. Beginner's Feature Guide — `user-guide/`

For people who are new to Indexter. It explains what Indexter features do and how to use them:
- plain-language feature explanations
- command usage and examples
- setup and first steps
- common workflows
- troubleshooting

The beginner's guide must describe only features that are actually available. Planned or unfinished features must be clearly labelled.

## Build either book

Install mdBook, then run the following from the relevant directory:

```sh
mdbook serve --open
```

Or build a static site:

```sh
mdbook build
```
