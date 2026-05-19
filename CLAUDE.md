# CLAUDE.md

This file documents the repository structure, conventions, and workflows for AI assistants working in this codebase.

## Repository Overview

This is **awesome** — the meta-list maintained by [sindresorhus](https://github.com/sindresorhus) that curates all awesome lists on GitHub. It is not a code project; it is a community-maintained directory of high-quality curated resource lists, organized by topic.

The live list is browsable at `awesome.re`.

## Repository Structure

```
awesome/
├── readme.md                        # The main curated list (the deliverable)
├── awesome.md                       # The Awesome manifesto — what qualifies as "awesome"
├── contributing.md                  # How to contribute to this repo or any awesome list
├── create-list.md                   # Guide for creating your own awesome list
├── pull_request_template.md         # Full PR checklist (requirements for new list submissions)
├── code-of-conduct.md               # Contributor Covenant code of conduct
├── license                          # CC0 1.0 Universal public domain dedication
├── .editorconfig                    # Formatting: tabs, LF line endings, UTF-8, final newline
├── .gitattributes                   # text=auto eol=lf; readme.md uses union merge strategy
├── media/
│   ├── logo.svg / logo.png          # Awesome brand logo
│   ├── badge.svg / badge-flat.svg   # Badges for awesome lists
│   ├── mentioned-badge*.svg         # Badges for projects featured in an awesome list
│   └── readme.md                    # Media usage notes
└── .github/
    └── workflows/
        ├── main.yml                 # CI: runs on PRs to main that touch readme.md
        └── repo_linter.sh           # Extracts the newly added list URL and runs awesome-lint on it
```

## The Main File: `readme.md`

`readme.md` is the entire product. It is a hand-maintained Markdown file listing awesome lists grouped into categories:

- Platforms, Programming Languages, Front-End Development, Back-End Development
- Computer Science, Big Data, Theory, Books, Editors, Gaming
- Development Environment, Entertainment, Databases, Media, Learn
- Security, Content Management Systems, Hardware, Business, Work
- Networking, Decentralized Systems, Health and Social Science
- Events, Testing, Miscellaneous, Related

### Entry Format

Every entry must follow this exact format:

```md
- [Name of List](https://github.com/user/awesome-name#readme) - Short objective description ending in a period.
```

Rules:
- Name must be **title-cased** (e.g. `Node.js`, `Software Architecture`, not `nodejs`)
- URL must end in `#readme`
- Description must start with an **uppercase** character and end with a **period**
- Description must be **objective** — not a tagline or marketing blurb, and must not repeat the list's name
- New entries go at the **bottom of the appropriate category**

Sub-entries (nested lists) use one extra level of indentation with a tab:

```md
- [Linux](https://github.com/inputsh/awesome-linux#readme)
	- [Containers](https://github.com/Friz-zy/awesome-linux-containers#readme)
```

## PR Requirements

Pull requests add a new awesome list to `readme.md`. The PR title format is strictly:

```
Add Name of List
```

- Must not contain the word "Awesome"
- Must be title-cased
- Must not use verb forms like "Adding" or "Added"

The submitted list itself must meet all requirements in `pull_request_template.md` — key ones:
- At least 30 days old (from first real commit or open-source date)
- Not AI-generated
- Passes `awesome-lint` (CI runs this automatically)
- Has an Awesome badge, Table of Contents named `Contents`, CC0 or Creative Commons license
- Repo name in lowercase slug format: `awesome-name-of-list`
- Default branch named `main`
- No CI badge in the list's readme
- No blockchain-related lists accepted

Submitters must also review at least 4 other open PRs with substantive feedback (not just "looks good").

## CI / Linting

The GitHub Actions workflow (`.github/workflows/main.yml`) triggers on PRs to `main` that touch `readme.md`.

`repo_linter.sh` logic:
1. Diffs `readme.md` against `origin/main`
2. Finds any new line matching `https://...#readme`
3. Clones that repo and runs `npx awesome-lint` on it

This lints the **submitted list**, not the main readme. If no `#readme` URL is found in the diff, CI exits silently.

## Formatting Conventions (`.editorconfig`)

| Setting | Value |
|---|---|
| Indent style | Tabs |
| Line endings | LF |
| Charset | UTF-8 |
| Trailing whitespace | Trimmed |
| Final newline | Required |

The `.gitattributes` file enforces LF for all text files and marks `.ai` files as binary. `readme.md` uses the `merge=union` strategy to reduce conflicts from concurrent list additions.

## Key Content Rules

- **No blockchain-related lists** — explicitly excluded
- **No fully AI-generated lists** — both the PR and the list itself must be human-authored
- **No duplicate categories** — search existing entries before adding
- **Descriptions, not taglines** — `Mobile operating system for Apple phones and tablets.` not `Resources and tools for iOS development.`
- **No hard-wrapping** in list files
- **No `Inspired by awesome-foo`** links in list readmes; the Awesome badge suffices
- Extra/secondary content (copyright, hyperlinks to sources) goes in a `Footnotes` section at the bottom of a list, not in the Table of Contents

## Badges

Available badges live in `media/`:

| Badge | Use |
|---|---|
| `badge.svg` / `badge-flat.svg` / `badge-flat2.svg` | For awesome lists themselves |
| `mentioned-badge.svg` / `mentioned-badge-flat.svg` | For projects *featured in* an awesome list |

Badges must link back to `https://awesome.re` and must **not be modified**.

## What Not to Do

- Do not add CI badges to list readmes
- Do not use code licenses (MIT, Apache, GPL) for lists — use CC0 or Creative Commons
- Do not include a `Table of Contents` heading (name it `Contents`)
- Do not include `Contributing` or `Footnotes` in the Table of Contents
- Do not open draft/WIP pull requests
- Do not push to `master`; the default branch is `main`
