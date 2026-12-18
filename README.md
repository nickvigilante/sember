# sember

Semantic line breaks for cleaner text and smaller, more manageable diffs.

sember rewrites Markdown so that each sentence sits on its own source line.
Hard-wrapped paragraphs are unwrapped, and long lines holding several sentences are split.
The rendered page doesn't change, because Markdown joins the lines of a paragraph back together, but a diff now shows exactly which sentence changed.

## Example

A hard-wrapped paragraph:

```markdown
Docs live in the repo, so every change goes through review. When a sentence changes
in a hard-wrapped paragraph, the diff shows the whole paragraph, because the
wrapping moved. With one sentence per line, it shows only that sentence.
```

After `sember`:

```markdown
Docs live in the repo, so every change goes through review.
When a sentence changes in a hard-wrapped paragraph, the diff shows the whole paragraph, because the wrapping moved.
With one sentence per line, it shows only that sentence.
```

After `sember --style sembr`, which also breaks after independent clauses (`, so`) and introductory ones (`When …,`), the latter only where they help keep lines under 80 characters:

```markdown
Docs live in the repo,
so every change goes through review.
When a sentence changes in a hard-wrapped paragraph,
the diff shows the whole paragraph, because the wrapping moved.
With one sentence per line, it shows only that sentence.
```

## Install

Prebuilt binaries for macOS, Linux and Windows are attached to each [GitHub release](https://github.com/nickvigilante/sember/releases).

Homebrew:

```sh
brew install nickvigilante/tap/sember
```

macOS and Linux shell installer:

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/nickvigilante/sember/releases/latest/download/sember-installer.sh | sh
```

Windows PowerShell installer:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/nickvigilante/sember/releases/latest/download/sember-installer.ps1 | iex"
```

npm:

```sh
npm install -g @nickvigilante/sember
```

Or build it with Cargo, which needs Rust 1.88 or newer:

```sh
cargo install sember
```

The pre-commit hooks and the GitHub Action below build it for you.

## Usage

```sh
# Rewrite files in place; directories are searched for .md and .markdown files.
sember README.md docs/

# Exit with status 1 if anything would change, without writing (for CI).
sember --check docs/

# Read stdin, write stdout.
sember < draft.md > draft.sembr.md

# Semantic line breaks, with the SemBr rules from .sember.toml.
sember --style sembr docs/

# Only the paragraphs changed since main.
sember --changed main
```

Exit status is 0 on success, 1 when `--check` finds files to reformat, and 2 on errors such as an unreadable file.

### Options

| Option                   | What it does                                                                                                   |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| `--check`                | Write nothing; exit with status 1 if any file would change.                                                    |
| `--style STYLE`          | `sentence` (default), `sembr` or `paragraph`; see [Styles](#styles).                                           |
| `--width CHARS`          | In the `sembr` style, the line length that rules set to `width` stay within; 0 means no limit (default 80).    |
| `--existing-breaks MODE` | In the `sembr` style, `auto` (default), `keep` or `reflow`; see [Existing line breaks](#existing-line-breaks). |
| `--lead-in PLACE`        | `own-line` (default) or `same-line`; see [Bold lead-ins](#bold-lead-ins).                                      |
| `--changed REF`          | Format only the paragraphs changed since a git ref; see [Adopting it gradually](#adopting-it-gradually).       |
| `--config PATH`          | Use this config file for every input instead of searching for `.sember.toml`.                                  |
| `--no-config`            | Ignore `.sember.toml` files.                                                                                   |

Flags override `.sember.toml`.
`sember --help` lists them with their accepted values.

## Styles

- **`sentence`** (the default) puts one sentence per line and never splits a sentence.
- **`sembr`** follows the [Semantic Line Breaks specification](https://sembr.org): a break after every sentence, plus the optional rules below.
- **`paragraph`** puts each paragraph on one line, joining every soft line break.

Choose one with `--style` or `style` in `.sember.toml`.

### SemBr rules

Each optional rule of the specification has a level: `always` breaks wherever the rule applies, `width` breaks only where a line would otherwise be longer than `width` characters, and `never` turns the rule off.
The defaults follow the specification's wording: SHOULD and RECOMMENDED rules break `always`, and MAY rules break for `width` or `never`.

```toml
style = "sembr"
width = 80                        # rule 12 recommends 80; 0 means no limit

[sembr]
independent-clauses = "always"    # rule 5: after an independent clause
clause-punctuation = [",", ";", ":", "—", "–"]   # which marks count for rule 5
dependent-clauses = "width"       # rule 6: "If the build fails, / the logs…"
before-lists = "always"           # rule 7: before an inline (1) … (2) … list
list-items = "never"              # rule 8: between items of "A, B, or C"
links = "never"                   # rule 10: before or after a link
inline-markup = "never"           # rule 11: before **bold**, `code` and so on
```

The other rules always hold and have no setting.
A break never changes the rendered document (rule 2), every sentence ends a line (rule 4), sember only breaks at spaces, so never inside a hyphenated word (rule 9), and a line runs past the width when nothing allows a break (rule 13).
A break also never leaves a single word on a line, and never splits an abbreviation such as "e.g.," or a parenthetical aside.

### Existing line breaks

In the `sembr` style, `existing-breaks` decides what happens to line breaks already in a paragraph.
`auto` (the default) keeps breaks that follow punctuation, so a person's deliberate breaks survive, but reflows any paragraph that breaks mid-phrase, since it was hard-wrapped to a width.
`keep` always keeps breaks that follow punctuation, and `reflow` ignores existing breaks.

### Bold lead-ins

A paragraph or list item can open with a bold label that ends in `.`, `:`, `!` or `?`, such as `**Note:**` or `**No logs from one node.**`.
`lead-in` decides where the text after it goes.
`own-line` (the default) starts that text on the next line, and `same-line` keeps it next to the label.

```markdown
- **No logs from one node.**
  Check that node's log.
```

The `paragraph` style ignores this setting and keeps each paragraph on one line.

## Configuration

Put a `.sember.toml` in your repository so every run, pre-commit hook and CI job uses the same standard.
The layout follows Vale's `.vale.ini`: project settings at the top, then sections named by glob.

```toml
# Top level: project settings, and formatting defaults for every file.
style = "sentence"                       # "sentence" (default), "sembr" or "paragraph"
lead-in = "own-line"                     # or "same-line"
exclude = ["CHANGELOG.md", "vendor/**"]  # never formatted, even when named

# Treat other extensions as a format sember knows.
[formats]
qmd = "md"
mdx = "md"

# Sections named by glob. Every matching section applies, in file order,
# so later sections win.
["docs/**"]
style = "sembr"

["docs/legacy/**"]
existing-breaks = "reflow"

["docs/api/**".sembr]      # SemBr rules can differ per section too
links = "width"
```

- **Globs** work like `.gitignore` patterns.
  One containing `/` matches the path relative to the config file, where `*` stays within a directory and `**` crosses directories.
  One without `/` matches the file name at any depth, so `["*.mdx"]` covers every MDX file.
- **Formats:**
  directory runs pick up `.md` and `.markdown` files plus every extension listed under `[formats]`.
  Naming a file with an unmapped extension is an error that suggests the mapping.
  Lines next to a `:::` fence (Quarto and Pandoc divs, Docusaurus admonitions) are never joined or split.
- **Which file applies:**
  for each file, sember uses the nearest `.sember.toml` in its directory or a parent, stopping at the repository root (the directory with `.git`).
- **Precedence:**
  the defaults, then the top-level settings, then each matching section, then command-line flags.
  `--config PATH` uses one file for every input instead, and `--no-config` ignores config files.
- **Mistakes are errors:**
  unknown keys, values and sections, and invalid globs, stop sember with exit status 2 before it writes anything.

## Use in CI

`sember --check` exits with status 1 if any file would change, and prints `would reformat FILE` for each one.
It writes nothing, so it's safe to run anywhere.
Pin the version you install, so a new release can't change your formatting under you.

| Install | Pinned |
| --- | --- |
| Homebrew | `brew install nickvigilante/tap/sember` (use `brew pin sember` to hold it) |
| cargo-binstall | `cargo binstall --no-confirm sember@0.1.3` |
| Shell installer | `https://github.com/nickvigilante/sember/releases/download/v0.1.3/sember-installer.sh` (a release's own URL, not `latest`) |
| npm | `npm install --save-exact @nickvigilante/sember@0.1.3` |

To run it from a Makefile:

```make
.PHONY: fmt/markdown lint/markdown

fmt/markdown:
	sember docs/ *.md

lint/markdown:
	sember --check docs/ *.md
```

With pnpm, add sember as a dev dependency and call it with `pnpm exec sember` in the targets above.
The npm package downloads sember's binary in an install script, and pnpm doesn't run dependency scripts until you allow them.
In pnpm 10, add the package to `package.json`:

```json
{
  "pnpm": {
    "onlyBuiltDependencies": ["@nickvigilante/sember"]
  }
}
```

In pnpm 12, `package.json` isn't read for this, so use `pnpm-workspace.yaml` instead:

```yaml
allowBuilds:
  "@nickvigilante/sember": true
```

Without the allowance, `pnpm install` stops with `ERR_PNPM_IGNORED_BUILDS`.
For GitHub Actions, use the [action](#github-actions) below.

## Adopting it gradually

`--changed REF` formats only the paragraphs that changed since a git ref (a branch, tag or commit), so a repository can adopt sember one edit at a time instead of in one huge diff.
Uncommitted and untracked changes count, and an untracked file is formatted whole.
With no paths, it formats every changed file under the current directory; with paths, it skips the files among them that didn't change.

```sh
# In CI: fail if any paragraph this branch touched isn't formatted.
sember --check --changed origin/main

# Before committing: format what you've changed since the last commit.
sember --changed HEAD
```

In CI, fetch the ref before running sember, since `actions/checkout` fetches only the commit it checks out.
The GitHub Action below does this for you.

### pre-commit

```yaml
repos:
  - repo: https://github.com/nickvigilante/sember
    rev: main  # or a commit SHA
    hooks:
      - id: sember-changed  # or `sember` to format whole files
```

`sember` formats every Markdown file in the commit, and `sember-changed` formats only the paragraphs the commit changes.
These hooks need Rust installed, since pre-commit builds sember with cargo.
If you'd rather not install Rust, [install sember](#install) and use `sember-system` and `sember-system-changed` instead.
They behave the same, but run the `sember` on your `PATH`, so everyone who runs the hook needs it installed.
All four hooks pick up `.sember.toml`; to include other extensions mapped under `[formats]`, set the hook's `types_or` or `files`.

### GitHub Actions

```yaml
on: pull_request

jobs:
  sember:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: nickvigilante/sember@main  # or a commit SHA
```

On a pull request, the action checks only the paragraphs changed since the base branch, and marks each file that needs formatting.
Its inputs are all optional:

- `changed`: the git ref to compare against, or `false` to check whole files.
  On other events it defaults to checking whole files.
- `paths`: files or directories to check, separated by spaces.
- `args`: extra arguments, such as `--style sembr`.
- `working-directory`: where to run sember.

Its `files` output lists the files that need formatting, one per line.

The action downloads the prebuilt sember release that matches the version you pin and checks its checksum, so a run takes seconds.
It has prebuilt binaries for Linux and macOS.
On other platforms, or when the pinned commit isn't a release, it builds sember from source and caches the binary.

## What it guarantees

- **Only whitespace inside paragraphs and list items changes.**
  Front matter, headings, tables, code blocks, HTML, link reference definitions and every other byte pass through untouched.
- **The rendering stays the same.**
  After rewriting, sember parses the result again and compares it with the original.
  A paragraph whose rewrite would change the rendered document is left as it was and reported with its line number.
- **No escapes are added.**
  A break that would start a line with something Markdown reads as a list item, heading, quote or fence (`1.`, `-`, `#`, `>`) is skipped instead of escaped.
- **Containers keep their prefixes.**
  New lines inside blockquotes, list items and footnotes get the right `>` markers and indentation.
- **Running it twice changes nothing.**

When a sentence boundary is ambiguous, sember keeps the text on one line.
"Dr. Smith", "e.g. Rust", "U.S. Army" and "Fig. 3" are never split.

## Limitations

- **Sentence detection is built for English.**
  A sentence ends at `.`, `!` or `?` when the next word starts with a capital letter, a digit or inline code, after any opening quote, bracket or emphasis marker.
  So a sentence can start with a link or image whose text starts that way, as in ``[`docs/`](docs/) explains it`` or `[Docs](docs/) explain it`, or with emphasis around a capital, as in `**Note:**`.
- **A sentence that starts in lowercase stays joined to the one before it**, as in `It ends. pre-commit builds it` or `It ends. [docs](docs/) explain it`.
  That looks the same as an abbreviation, so sember keeps the text on one line.
- **An abbreviation sember doesn't know looks like the end of a sentence** when a capitalized word follows it.
  `Yesterday Rep. Jones voted no.` gets a line break after `Rep.`, which changes only the source, not the rendered page.
  The built-in list covers common abbreviations such as "e.g.", "Dr.", "Fig." and the month names, and it isn't configurable yet.
- **"et al." before a capitalized word is ambiguous.**
  "Jones et al. Smith agreed." might be one sentence or two, so sember keeps it on one line and warns with the line number.
  To silence the warning and leave the paragraph exactly as it is, end any line of it with `<!-- sember ignore -->`.
  The comment must come after some text on its line, because a comment that starts a line is an HTML block and splits the paragraph.
- **MDX and Quarto files are formatted as Markdown** when you map them under `[formats]`.
  Lines next to `:::` fences are left alone, and a paragraph whose rewrite would change the rendering is reported and kept, but JSX and other syntax beyond CommonMark and GitHub's extensions aren't understood.

## Status

Early, at version 0.1.0 with no tagged release yet.
The settings and the command-line flags may still change before 1.0.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <https://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <https://opensource.org/licenses/MIT>)

at your option.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
