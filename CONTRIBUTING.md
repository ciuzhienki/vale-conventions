<!-- region TEMPLATE MANAGED -->
<!-- endregion -->

# Contributing

Follow the guides in [`docs/style/`](docs/style/).

## Ways to Contribute

A rule is welcome when it catches a mechanical slip of technical or academic English without false alerts on code-like text, and comes with test cases that show both. A rule that another Vale package already provides without false alerts stays out of scope, since adapting it here means maintaining it and porting the fixes of upstream by hand.

## Architecture

The repository builds and ships the [style and view](README.md#how-it-works) of the README as a single Vale package, modeled after [Vale's Standard Library](https://github.com/vale-cli/Std). To see how the parts divide the work, follow one change to a rule from editing it to landing in a consuming project.

All package files live inside the *package source* (`conventions/`), kept apart from the tooling of the repository so that packaging can archive that subtree alone. It holds a minimal package configuration (`conventions/.vale.ini`) that points `StylesPath` at `styles`, the rule definitions of the `conventions` style, the `comments` tree-sitter view, and third-party license notices (`conventions/NOTICE.txt`). Each rule YAML file is self-contained and holds both the Vale rule and its inline `tests:` cases.

The *test runner* runs through [mise](https://mise.jdx.dev) (`mise run test:rules`) and executes `vale --no-global test --coverage conventions`, where `--no-global` ignores any Vale configuration outside the repository. Vale loads the package source directly, checks every rule against its inline `fires` and `clean` inputs, and fails if any rule has no test case that triggers it.

The *release pipeline* separates versioning from packaging. Locally, `mise run release` runs `mise run ci` (all formatting, linting, template, secret, and test checks) and creates an annotated `v<version>` tag computed from Conventional Commits, with no release commit, because this repository has no versioned language manifest. Pushing that tag triggers the GitHub Actions release workflow, which builds `conventions.zip` with `git archive` from `HEAD:conventions`, adding the root `LICENSE.txt` inside `conventions/`, and publishes it as a GitHub Release asset. Consuming projects, this repository among them through its root `.vale.ini`, fetch that archive on their next `vale sync`.

The diagram shows how a rule edit moves from the package source through tests and release to a consuming project:

```mermaid
flowchart LR
  source["Package source"] -->|"mise run test:rules"| tests["Rule tests"]
  source -->|"mise run release (v* tag)"| workflow["Release workflow"]
  workflow -->|"git archive -> conventions.zip"| release["GitHub Release"]
  release -->|"vale sync"| project["Consuming project"]
```

### Decisions

Some rules, such as `oxford-comma` and `spacing`, already exist in `Std`. Depending on `Std`, or telling users to install both packages, would be simpler, but the versions of `Std` raise false alerts on technical prose and code-like tokens: `spacing` flags dotted identifiers such as `System.Text.Json`, and `oxford-comma` flags infinitive openings starting with `To` and modifier phrases starting with `with` or `including`. Pulling in `Std` would also force every consumer to manage another package. This package therefore adapts those rules directly and keeps no external Vale dependencies, at the cost of maintaining the adapted rules here, tracking their attribution in `conventions/NOTICE.txt`, and porting upstream fixes by hand.

No rule defines a `level:` of its own, and `conventions/.vale.ini` sets only `StylesPath = styles`. Hardcoding `level: error` and enabling `BasedOnStyles = conventions` inside the package would make `Packages` work without extra lines, but `vale sync` copies `conventions/.vale.ini` into `.vale-config/` inside the `StylesPath` of each consumer, where hardcoded settings would override how that project uses alerts. Leaving activation and severity to the `.vale.ini` of the consumer keeps the package composable, at the cost of two extra lines in every project that installs it.

Rule tests live inline inside the YAML file of each rule rather than in separate Markdown fixtures under `tests/`. The built-in `vale test --coverage` of Vale verifies the exact line, column, rule name, and message, and guarantees that every rule has at least one triggering case, without custom test scripts. Because inline inputs stay short, they do not exercise interactions across full Markdown documents or code files.

This repository lints its own files with its published release, which `.vale.ini` names as `releases/latest/download/conventions.zip`, instead of pointing `StylesPath` at the local `conventions/styles`. Pointing locally would check unpublished rule edits at once, but the root `.vale.ini` is managed by the template, which `check:template` verifies during `mise run ci`, and keeping it aligned with the template tests the real published package. `mise run test:rules` verifies local rule edits until a release is published.

The release workflow packs `conventions.zip` with `git archive --prefix=conventions/ --add-file=LICENSE.txt HEAD:conventions` instead of archiving the whole repository or committing built archives. Vale names a package after its archive and expects `.vale.ini` and `styles/` inside it, without repository tooling such as `scripts/` or `.github/`. Building the archive only when a tag is pushed keeps the history of Git clean, at the cost that `mise run ci` neither builds nor installs it.

### Invariants

- Keep every rule free of a `level:` field, and keep `conventions/.vale.ini` limited to `StylesPath = styles`. `vale test` passes either way, but setting levels or styles in the package forces them onto every consuming project after `vale sync`.
- Record upstream attribution and license text in `conventions/NOTICE.txt` whenever a rule adapts an external style, and keep `--add-file=LICENSE.txt` in `.github/workflows/release.yml`. No automated check verifies the license notices inside `conventions.zip`.
- Keep the `conventions/` prefix and `styles/` layout of `conventions.zip` compatible with `vale sync`. `mise run ci` runs `vale test` against the unpacked package source rather than the release archive, so a broken archive layout fails only when a consumer syncs the release.
- Inline tests cover only their own snippets, and `--coverage` only guarantees that at least one case triggers each rule, so every rule edit still needs checks on real documents when its pattern can interact with Markdown syntax, code comments, or mixed Chinese and English text.
- The `comments` view queries tree-sitter `(comment)+ @comment` nodes, so any grammar paired with `View = comments` must expose a `comment` node type, and the view parses what it finds as Markdown (`type: md`); `test:rules` does not run tree-sitter views against real files.

### Code Map

Start with the *package source* in [`conventions/`](conventions/): [`conventions/.vale.ini`](conventions/.vale.ini) is the entry point of the package, [`conventions/styles/conventions/`](conventions/styles/conventions/) holds the rules and their inline tests, [`conventions/styles/config/views/comments.yml`](conventions/styles/config/views/comments.yml) defines the `comments` view, and [`conventions/NOTICE.txt`](conventions/NOTICE.txt) records the attributions of adapted rules. The *test runner* task (`test:rules`) is in [`mise.toml`](mise.toml), while the shared tasks of the template (`fmt`, `lint`, `check`, `ci`, and `release`) live in [`.config/mise/conf.d/base.toml`](.config/mise/conf.d/base.toml). The *release pipeline* spans [`scripts/release`](scripts/release) for tagging and [`.github/workflows/release.yml`](.github/workflows/release.yml) for archiving and publishing.

## Development

### Setup

Install [mise](https://mise.jdx.dev), which manages the tools of the project, among them Vale, Copier for template checks, `rumdl` for Markdown, `git-cliff` for release versions, and `gitleaks` for secret scans, and activate it in your shell. In each clone, install the tools, enable the Git hooks, and download the Vale styles into the folder that every project on the machine shares:

```sh
mise trust && mise install
mise run init
```

`mise trust` allows running the tasks configured in this repository, so review changes to `mise.toml` and `.config/mise/` before trusting an untrusted clone. Releases run in GitHub Actions with `GITHUB_TOKEN`, so local development needs no release credentials.

### Workflow

When you add or edit a rule in `conventions/styles/conventions/`, add `fires` and `clean` cases in its `tests:` block and run the rule tests:

```sh
mise run test:rules
```

To try unpublished rule or `comments` view changes against real files, write a temporary `.vale.ini` with `StylesPath = conventions/styles` (and `BasedOnStyles = conventions` plus `conventions = error`), then run `vale --no-global --config=<tmp.ini> <file>`.

If your change touches `.github/workflows/release.yml`, `conventions/.vale.ini`, or the directory layout under `conventions/`, build the archive locally and verify its contents and its installation by `vale sync` in a temporary directory, because `mise run ci` does not test the archive:

```sh
git archive --format=zip --prefix=conventions/ --add-file=LICENSE.txt -o /tmp/conventions.zip HEAD:conventions
```

Before committing, format and run every check on the repository:

```sh
mise run fmt
mise run ci
```

Commit following [`docs/style/general.md`](docs/style/general.md). To publish a release on a clean `main`, run `mise run release` to run `ci` and create the next `v<version>` tag, then push the commit and the tag so that GitHub Actions publishes `conventions.zip`:

```sh
mise run release
git push --follow-tags
```

Once the GitHub Release is published, the next `mise run init` of each project, this repository included, downloads the new archive.
