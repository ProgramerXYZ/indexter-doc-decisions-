# Indexter Documentation

This repository contains two independent mdBooks:

- **Engineering Decisions Book** (`decisions-book/`): architecture decisions, engineering investigations, experiments, and unresolved questions for maintainers and contributors.
- **Beginner's Feature Guide** (`user-guide/`): beginner-friendly explanations of verified user-facing features, commands, tutorials, and troubleshooting.

## Build either book

Install [mdBook](https://rust-lang.github.io/mdBook/), then run from the desired book directory:

```sh
mdbook serve --open
```

Use `mdbook build` to generate static HTML.

## Documentation standard

Do not describe a discussed or planned feature as implemented. Verify behavior against the current Indexter source and label unverified or planned functionality clearly.
