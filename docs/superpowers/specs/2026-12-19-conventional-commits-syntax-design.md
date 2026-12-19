# Conventional Commits syntax highlighting for VS Code: design

## Intent

Colour the parts of a Conventional Commits message while it is being written in VS Code. The user writes commits mostly in the Source Control sidebar input box (language id `scminput`) and sometimes in a full `COMMIT_EDITMSG` editor tab (language id `git-commit`). Today neither shows any Conventional Commits structure. The two extensions already installed (`vivaxy.vscode-conventional-commits`, a commit composer, and `joshbolduc.commitlint`, a linter) do not colour anything.

The result lives in its own private GitHub repository with CI, a README, and the usual project hygiene, so it can be installed on any machine from a release `.vsix`.

## Goals

- Highlight in both the sidebar box and the `COMMIT_EDITMSG` tab:
  - header: `type`, `(scope)`, `!`, `:`, description
  - footers (git trailers): `Token: value` and `Token #value`
  - `BREAKING CHANGE:` / `BREAKING-CHANGE:` footers, stressed the same way as `!`
- Colours come from the user's theme through standard TextMate scopes, so it looks right in any theme without configuration.
- The `COMMIT_EDITMSG` tab keeps everything the built-in `text.git-commit` grammar already does (comments, diff, overlong subject marking).
- Grammar behaviour is covered by automated tests that run in CI.
- CI produces an installable `.vsix`. A tagged release attaches the `.vsix` to a GitHub release.

## Non-goals

- Validation. Wrong types, overlong lines and missing blank lines are commitlint's job, which the user already has. A header that does not match the Conventional Commits shape is simply left uncoloured, which is signal enough.
- Restricting `type` to a known list (`feat`, `fix`, ...). Any word is a valid type per the spec; the type list belongs to the commitlint config.
- Publishing to the VS Code Marketplace or Open VSX.
- Changing the user's git config (`core.editor`) or editor settings.
- Runtime extension code. No `main`, no activation events.

## Anti-goals

- Breaking or visibly degrading the built-in `git-commit` highlighting in the tab.
- Colouring plain prose in the body, so a body full of ordinary text looks like code.
- Ugly defaults, such as using `invalid.*` scopes that most themes render as a red background.

## Constraints

- VS Code 1.149.0 is installed (`/usr/share/code`). Workspace `.vscode/` settings cannot contribute grammars, so this must be an extension.
- No installed extension contributes a grammar to `scminput` today. The built-in `git-base` extension contributes `text.git-commit` for `git-commit` (files `COMMIT_EDITMSG`, `MERGE_MSG`).
- **Unverified assumption:** that the sidebar input box renders TextMate tokens once a grammar targets `scminput`, and whether `scminput` must also be declared under `contributes.languages` for the grammar to attach. The first implementation step verifies this with a minimal grammar loaded through `code --extensionDevelopmentPath=<repo>` (an Extension Development Host, so the user's real profile is untouched). No automated test can see the sidebar box, so this step is a blocking stop: the user opens Source Control in that window, types a header, and reports whether it is coloured. If the box ignores TextMate grammars, stop and report back: the sidebar would then need decoration-based colouring from extension code (approach C below), which is a different project.
- Tooling follows the user's global JS rules: `pnpm`, biome for formatting and linting, lockfile committed from the first commit. There is no TS or JS source, so no `tsconfig.json`.
- GitHub Actions rules: every third-party action pinned to a full commit SHA with the exact tag in a trailing comment, versions looked up rather than remembered, the advisory database checked for each third-party action, and Dependabot set up for `github-actions` (and `npm`). Prefer a `run:` block over a third-party action where a few lines of shell will do (for example `gh release create` instead of a release action).
- Code, comments, commit messages and docs are ASCII-only. Commits use Conventional Commits.
- The repository is private. It has no LICENSE file, so `vsce package` must run non-interactively (`--skip-license` or equivalent) or CI will hang on the missing-license prompt.

## Approaches

| | Approach | Trade-off |
|---|---|---|
| **A (picked)** | Grammar-only local extension: TextMate grammar for `scminput`, plus an injection grammar into `text.git-commit` | Small, fully under the user's control, no outside dependency. Distribution is a `.vsix` from GitHub releases rather than the marketplace. |
| B | An existing marketplace extension | Less to write, but none was verified to handle the sidebar box, most target only `COMMIT_EDITMSG`, and quality and upkeep are unknown. |
| C | Extension code applying decorations by regex at runtime | Overkill: the syntax is regular, so a grammar handles it with no running code. Kept only as the fallback if the sidebar box ignores TextMate grammars. |

The user picked A.

## Design

### Repository

- Name `conventional-commits-syntax`, private, under the user's GitHub account `playday3008`, cloned at `~/Documents/GitHub/conventional-commits-syntax`.
- Extension id `playday3008.conventional-commits-syntax`. `publisher` is set to `playday3008` only because `vsce` requires one; nothing is published.
- Committed straight to `main` (solo repository, initial scaffolding).
- The user explicitly allowed, for this repository, an exception to their global "never push" rule: create the private repo with `gh repo create --private`, push `main`, confirm `ci.yml` passes, and push a `v0.1.0` tag to confirm `release.yml` attaches the `.vsix`. "Done" includes both workflows having run green.

### Grammars

Three grammar files, all JSON:

1. **Core** (`source.conventional-commit`): the header, footer and breaking-change rules. Not bound to any language on its own.
2. **Sidebar** (`text.scminput.conventional-commit`, `language: scminput`): includes the core grammar for the whole buffer.
3. **Tab injection** (`injectTo: ["text.git-commit"]`): includes the core rules into the commit message part of the built-in grammar only, never into comment lines or the diff below the scissors line. How to target that region (the injection selector against the built-in grammar's scopes) is the builder's to work out by reading `git-base`'s `syntaxes/git-commit.tmLanguage.json`.

   The built-in subject rule is a single `match` (`\G.{0,50}(.{0,22}(.*))$`) that takes the whole first line and puts the overlong markers in its captures. Injections do not run inside a `match` rule, so an injection that colours the header replaces that rule. The injection therefore has to rebuild the overlong marking itself, applying the same `invalid.deprecated` / `invalid.illegal` scopes past columns 50 and 72 (for example with lookbehinds), so the tab looks the same as before plus the Conventional Commits colours. (Builder's call, recorded here because it makes the injection bigger than it first looks.)

### What gets matched

- **Header**: only the first line of the message. Shape `type(scope)!: description` with `(scope)` and `!` optional. `type` is a single word of letters (spec says a noun; casing is not enforced). `scope` is any text without `)` or a newline. A line that does not match this shape gets no scopes.
- **Body**: everything between the header and the footers. No scopes.
- **Footers**: lines in the final paragraph of the form `Token: value` or `Token #value`, where `Token` is a word with `-` in place of spaces, plus the two literal exceptions `BREAKING CHANGE` and `BREAKING-CHANGE`. Detecting "final paragraph" exactly is not possible in a line-based grammar; matching a trailer-shaped line anywhere after the first blank line is acceptable, as long as an ordinary prose line in the body is not coloured (a line must start with the token and have no spaces in it before `:` or ` #`).

### Scope names (theme-driven colours)

| Part | Scope |
|---|---|
| type | `keyword.other.type.conventional-commit` |
| `(` `)` | `punctuation.definition.scope.begin/end.conventional-commit` |
| scope | `entity.name.type.scope.conventional-commit` |
| `!` | `keyword.control.breaking.conventional-commit` |
| `:` after header | `punctuation.separator.conventional-commit` |
| description | `meta.description.conventional-commit` (no colour) |
| footer token | `variable.other.footer-token.conventional-commit` |
| footer separator `:` / ` #` | `punctuation.separator.footer.conventional-commit` |
| footer value | `meta.footer-value.conventional-commit` (no colour) |
| `BREAKING CHANGE` token | `keyword.control.breaking.conventional-commit` |

These are a proposal: the builder may swap a scope if a common theme (Dark Modern, Light Modern) renders it badly, and should note the change. The README shows an `editor.tokenColorCustomizations` snippet for anyone who wants specific colours.

### Tests

- `vscode-tmgrammar-test` assertion files under `test/`, one set for the sidebar grammar and one for the tab (built-in `git-commit` grammar plus the injection). The built-in grammar file is needed at test time; vendor a copy from VS Code into `test/fixtures/` with a note saying where it came from, rather than reading it from the local VS Code install, so CI works.
- Written test-first. Cases to cover at minimum: plain header; header with scope; `!` with and without scope; non-conventional header left plain; colon-in-description; `Refs: #123` and `Reviewed-by: Name` footers; `Fixes #42` footer; both `BREAKING CHANGE` spellings; body prose containing `word: text` mid-line (must stay plain); in the tab, comment lines and the diff below the scissors stay as the built-in grammar scoped them.

### Tooling and scripts

- `pnpm` with `package.json` scripts: `lint` (`biome ci`), `format` (`biome format --write`), `test` (grammar tests), `package` (`vsce package` to a `.vsix`, non-interactive).
- Dev dependencies: `@biomejs/biome`, `vscode-tmgrammar-test`, `@vscode/vsce`. Versions looked up at build time.
- `.gitignore` for `node_modules/` and `*.vsix`. `.vscodeignore` so the `.vsix` ships only `package.json`, the grammars and the README.

### CI

- `ci.yml` on push and pull request to `main`: checkout, pnpm setup, Node setup with pnpm cache, `pnpm install --frozen-lockfile`, `pnpm lint`, `pnpm test`, `pnpm package`, upload the `.vsix` as a workflow artifact.
- `release.yml` on tags `v*`: same build, then `gh release create` with the `.vsix` attached, using `GITHUB_TOKEN` with `contents: write` scoped to that job only. Every workflow sets minimal `permissions`.
- `.github/dependabot.yml` for `github-actions` and `npm`.

### README

Short: what it colours (a text example of a header and footers with what gets coloured), install from a release (`code --install-extension conventional-commits-syntax-x.y.z.vsix`), building from source, the `tokenColorCustomizations` snippet with the scope names, and the dev commands. No screenshot unless one is easy to produce.

## Left to the builder

- Exact regexes, and how to anchor the header to the first line in each grammar (the sidebar buffer and the tab differ).
- The injection selector for the tab.
- Whether `scminput` needs a `contributes.languages` entry.
- Version numbers for dev dependencies and actions, and the `engines.vscode` floor (anything that includes 1.149 is fine).
- Biome configuration details.
