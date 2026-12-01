<!-- region TEMPLATE MANAGED -->
<!-- endregion -->

# Vale Conventions

A Vale style that checks technical and academic English in documents and in the comments of code.

Vale Conventions rests on two ideas:

- It prefers ASCII punctuation, which suits code and plain-text source and which [`pandoc`'s `smart` extension](https://pandoc.org/MANUAL.html#extension-smart) turns into typographic quotes, dashes, and ellipses, so it flags pasted curly quotes, en-dashes, em-dashes, and ellipses, and curly quotes beside Chinese characters, which take corner brackets (`「」` and `『』`) instead.
- It prefers an academic style, more rigorous than everyday technical writing, through rules on contractions, Latin abbreviations, serial commas, numerals with `%`, AP title case on headings, captions, and table headers, and sentence spacing, which avoid false alerts on code-like text such as dotted identifiers.

It needs [Vale](https://vale.sh) 3 and no other Vale package, and checks the comments of TOML and YAML through a tree-sitter view that it bundles.

## Table of Contents

- [Vale Conventions](#vale-conventions)
  - [Table of Contents](#table-of-contents)
  - [Background](#background)
    - [How It Works](#how-it-works)
  - [Install](#install)
  - [Usage](#usage)
    - [Adjust Rules and Handle False Alerts](#adjust-rules-and-handle-false-alerts)
    - [Check Comments in Configuration Files and Code](#check-comments-in-configuration-files-and-code)
    - [Pin, Upgrade, or Remove the Package](#pin-upgrade-or-remove-the-package)
  - [Thanks](#thanks)
  - [Contributing](#contributing)
  - [License](#license)

## Background

Without automated checks, prose and comments accumulate small mechanical slips, such as inconsistent heading capitalization, missing serial commas, stray contractions, malformed Latin abbreviations, or pasted typographic punctuation. Reviewers catch them late, and repositories drift into conflicting habits. Vale Conventions is a small, self-contained package that catches them for writers and developers who maintain technical documents, academic prose, and code comments.

Choose [Vale's Standard Library](https://github.com/vale-cli/Std) (`Std`), [Google](https://github.com/errata-ai/Google), or [Microsoft](https://github.com/errata-ai/Microsoft) instead for broad guidance on wordiness, tone, or corporate style, and a grammar checker such as [LanguageTool](https://languagetool.org) for grammatical analysis rather than deterministic style rules.

### How It Works

The package bundles two parts under the name `conventions`: a *style*, the rule files in [`conventions/styles/conventions/`](conventions/styles/conventions/), and a tree-sitter *view* named `comments`. `vale sync` downloads the release archive `conventions.zip` into the styles directory of your project (`StylesPath`), which makes both available.

The package enables no style by itself, and none of its rules sets an alert level of its own. The `.vale.ini` of your project decides which files the `conventions` style checks, what level its alerts carry (such as `error`, so that CI fails, or `warning`), and which structured formats use the `comments` view, so that Vale checks only their comments. Once `.vale.ini` enables `conventions` at `error`, for example, a heading in sentence case or a pasted curly quote fails the check, while a tree-sitter grammar with `View = comments` applies the same rules to the `#` comments of TOML and YAML files and ignores their keys and values.

## Install

Install [Vale](https://vale.sh/docs/install/), then create a `.vale.ini` at the root of your project that downloads the package, skips the synced directory when linting (`IgnoredPaths`), and turns on both Vale's built-in `Vale` spelling style and `conventions` at the `error` level:

```ini
StylesPath = .vale
Packages = https://github.com/ciuzhienki/vale-conventions/releases/latest/download/conventions.zip
IgnoredPaths = .vale/**

[*]
BasedOnStyles = Vale, conventions
conventions = error
```

Download the package, add `.vale/` (or the subdirectories that `vale sync` creates inside it) to `.gitignore`, and run Vale on a one-line sample:

```sh
vale sync
printf "We don't use 45 percent.\n" | vale --ext=.md
```

Vale prints two errors, `conventions.contraction` on `don't` and `conventions.percent` on `45 percent`, and exits with a non-zero status.

## Usage

### Adjust Rules and Handle False Alerts

When a project needs advisory alerts instead of build failures, or needs to disable one rule, set the level for the style or for individual rules in `.vale.ini`:

```ini
[*]
BasedOnStyles = Vale, conventions
conventions = warning
conventions.contraction = NO
```

Browse [`conventions/styles/conventions/`](conventions/styles/conventions/) for every rule name and the test cases that show what each rule catches.

When a single term triggers a false alert, wrap it in backticks so Vale treats it as code. When a passage breaks a rule on purpose, such as a verbatim quotation, switch the rule off around that passage:

```md
<!-- vale conventions.contraction = NO -->
A passage that quotes "don't" as it was said.
<!-- vale conventions.contraction = YES -->
```

In Markdown, you can also skip double-quoted spans across the project by adding a regular expression to `TokenIgnores` under `[*.md]`, as in the [`.vale.ini`](.vale.ini) of this repository.

### Check Comments in Configuration Files and Code

Vale already extracts the comments of programming languages that it knows by their delimiters, but structured configuration formats such as TOML and YAML need a tree-sitter grammar and the bundled `comments` view, so that Vale ignores keys and values. Declare the `Grammars` and assign `View = comments` in `.vale.ini`:

```ini
Grammars = toml, yaml

[*.{toml,yaml,yml}]
View = comments
```

Run `vale sync` after changing `Grammars`, so that Vale downloads the grammars into `StylesPath`. Any other tree-sitter grammar whose comment nodes are named `comment` works with `View = comments` in the same way.

The view reads the comments as Markdown, so a code span such as `` `ffmpeg` `` is skipped, as in a document. Vale reads the comments of a programming language as plain text instead, where a code span counts as prose; to skip it there too, assign Markdown to the extension under `[formats]`, but only to one that Vale knows as code, since it would otherwise read the whole file as Markdown:

```ini
[formats]
py = md
rs = md
```

### Pin, Upgrade, or Remove the Package

Using `releases/latest/download/conventions.zip` pulls new rules whenever `vale sync` runs after a release, which can break CI unexpectedly. To pin a release instead, point `Packages` at a tag from the [releases](https://github.com/ciuzhienki/vale-conventions/releases):

```ini
Packages = https://github.com/ciuzhienki/vale-conventions/releases/download/v<version>/conventions.zip
```

Run `vale sync` again after changing `<version>`, or whenever you want to pull a newer release while tracking `latest`. To remove the package, delete the package URL, `conventions` entries, and any `View = comments` lines from `.vale.ini`, then delete `.vale/conventions/`, `.vale/config/views/comments.yml`, and `.vale/.vale-config/0-conventions.ini` (or remove `StylesPath` if no other styles live there). For the rest of Vale's configuration options, scopes, and package commands, see the [Vale documentation](https://vale.sh/docs/).

## Thanks

Two rules, `oxford-comma` and `spacing`, adapt those of [Vale's Standard Library](https://github.com/vale-cli/Std), under the license in [`conventions/NOTICE.txt`](conventions/NOTICE.txt).

## Contributing

This is a personal project maintained during spare time. Please submit questions or feedback through the issue tracker of the repository, where available. See [CONTRIBUTING.md](CONTRIBUTING.md) for how the package is structured, tested, and released.

## License

[MIT](LICENSE.txt) © 2026 Zoo
