# Indexter Documentation

This repository contains two independent mdBooks:

- **Engineering Decisions Book** (`decisions-book/`): architecture decisions, engineering investigations, experiments, and unresolved questions for maintainers and contributors.
- **Beginner's Feature Guide** (`user-guide/`): beginner-friendly explanations of verified user-facing features, commands, tutorials, and troubleshooting.

## Read online

Once the GitHub Pages deployment has completed:

- [Engineering Decisions Book](https://ProgramerXYZ.github.io/indexter-doc-decisions-/engineering-decisions/)
- [Beginner's Feature Guide](https://ProgramerXYZ.github.io/indexter-doc-decisions-/beginners-guide/)

The [documentation homepage](https://ProgramerXYZ.github.io/indexter-doc-decisions-/) links to both books.

## Build locally

Install [mdBook](https://rust-lang.github.io/mdBook/), then run from either book directory:

```sh
mdbook serve --open
```

Use `mdbook build` to generate static HTML.

## Publishing

The GitHub Actions workflow at `.github/workflows/publish-docs.yml` builds both books and deploys them together to GitHub Pages whenever changes to either book or the workflow are pushed to `main`. It also supports manual runs through the Actions tab.

## Documentation standard

Do not describe a discussed or planned feature as implemented. Verify behavior against the current Indexter source and label unverified or planned functionality clearly.
