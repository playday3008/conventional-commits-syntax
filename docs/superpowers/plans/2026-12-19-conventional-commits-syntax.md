# Conventional Commits Syntax Highlighting Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A grammar-only VS Code extension that colours Conventional Commits messages in the Source Control input box (`scminput`) and in `COMMIT_EDITMSG` tabs (`git-commit`), shipped from a private GitHub repo with CI and tagged releases.

**Architecture:** One core TextMate grammar (`source.conventional-commit`) holds the header and footer rules. A sidebar grammar bound to `scminput` includes it for the whole buffer; an injection grammar into `text.git-commit` includes it for the message part only and rebuilds the built-in overlong-subject marking it displaces. No runtime code.

**Tech Stack:** TextMate JSON grammars, pnpm 10.33.0, `vscode-tmgrammar-test` 0.1.3, `@biomejs/biome` 2.6.11, `@vscode/vsce` 4.1.1, GitHub Actions.

**Spec:** `docs/superpowers/specs/2026-12-19-conventional-commits-syntax-design.md`

## Global Constraints

- Repo root: `~/Documents/GitHub/conventional-commits-syntax`, branch `main`, private GitHub repo `playday3008/conventional-commits-syntax`.
- Extension `name` `conventional-commits-syntax`, `publisher` `playday3008`, `version` `0.1.0`, no `main`, no `activationEvents`.
- `engines.vscode`: `^1.90.0` (must include the installed 1.149.0).
- `packageManager`: `pnpm@10.33.0`; `pnpm-lock.yaml` committed in the same commit that adds `package.json`.
- Never `npm install` in this repo.
- All files ASCII-only. Commits use Conventional Commits, no attribution trailers.
- No `invalid.*` scopes anywhere except the rebuilt overlong markers in the tab injection, which must match the built-in ones exactly.
- Scope names, verbatim from the spec:

  | Part | Scope |
  |---|---|
  | type | `keyword.other.type.conventional-commit` |
  | `(` / `)` | `punctuation.definition.scope.begin.conventional-commit` / `punctuation.definition.scope.end.conventional-commit` |
  | scope | `entity.name.type.scope.conventional-commit` |
  | `!` | `keyword.control.breaking.conventional-commit` |
  | `:` after header | `punctuation.separator.conventional-commit` |
  | description | `meta.description.conventional-commit` |
  | footer token | `variable.other.footer-token.conventional-commit` |
  | footer `:` / ` #` | `punctuation.separator.footer.conventional-commit` |
  | footer value | `meta.footer-value.conventional-commit` |
  | `BREAKING CHANGE` / `BREAKING-CHANGE` token | `keyword.control.breaking.conventional-commit` |

- GitHub Actions: look up every action version with `gh api`, never from memory; third-party actions pinned to full SHA with exact tag comment; `actions/*` may float on major; advisory check per third-party action; minimal `permissions` per workflow.
- `vsce package` always runs with `--skip-license` (repo has no LICENSE) and `--no-dependencies`.

## Review Focus

- A header that is almost conventional (`feat:no space`, `feat :x`, `Feat: x`, `feat(): x`) must not half-colour in a misleading way: either the whole header matches the shape or it gets no scopes. `feat:no space` and `feat :x` stay plain; `Feat: x` colours (casing not enforced); `feat(): x` stays plain (empty scope). Pinned in Task 2.
- Body prose that starts a line with a word and a colon (`Note: this is prose`) after the first blank line is trailer-shaped and will colour; prose with a space before the colon (`See the docs: here`) must stay plain. Pinned in Task 3.
- An empty sidebar box, or a box with only a header and no body, must not leave a dangling region that colours the next line typed. Pinned in Task 3 (header-only and header-plus-blank-line cases).
- A `COMMIT_EDITMSG` with a 60- and an 80-character conventional subject must still show the built-in overlong markers at columns 50 and 72. Pinned in Task 4.
- A `COMMIT_EDITMSG` comment line that looks like a trailer (`# Refs: 123`) and diff lines under the scissors must keep only the built-in scopes. Pinned in Task 4.

---

### Task 1: Scaffold, tooling, and sidebar feasibility check (blocking)

**Files:**
- Create: `package.json`, `pnpm-lock.yaml`, `biome.json`, `.gitignore`, `.vscodeignore`
- Create: `syntaxes/conventional-commit.tmLanguage.json`, `syntaxes/scminput.tmLanguage.json`

**Interfaces:**
- Produces: `package.json` `contributes.grammars` with two entries: `{ "scopeName": "source.conventional-commit", "path": "./syntaxes/conventional-commit.tmLanguage.json" }` and `{ "language": "scminput", "scopeName": "text.scminput.conventional-commit", "path": "./syntaxes/scminput.tmLanguage.json" }`. Scripts `lint` = `biome ci .`, `format` = `biome format --write .`, `test` (filled in Task 2), `package` = `vsce package --skip-license --no-dependencies`.
- Produces: core grammar repository keys `header` and `footer`; later tasks extend these, never rename them.

- [ ] **Step 1: Write `package.json`** with the Global Constraints fields, `"private": true`, `"repository": {"type": "git", "url": "https://github.com/playday3008/conventional-commits-syntax.git"}`, `"categories": ["Programming Languages"]`, a one-line `description`, and the two grammar entries above.

- [ ] **Step 2: Install dev dependencies**

Run: `pnpm add -D vscode-tmgrammar-test@0.1.3 @biomejs/biome@2.6.11 @vscode/vsce@4.1.1`
Expected: `pnpm-lock.yaml` created, exit 0.

- [ ] **Step 3: Write `biome.json`** (`biome init` then trim): formatter on for JSON with 2-space indent, linter recommended rules, ignore `node_modules`, `*.vsix`, and `test/fixtures/**` (vendored file stays byte-identical).

- [ ] **Step 4: Write `.gitignore`** (`node_modules/`, `*.vsix`) and **`.vscodeignore`** excluding everything except `package.json`, `syntaxes/**`, `README.md`.

- [ ] **Step 5: Write a throwaway header rule** in the core grammar: `header` matches `\A(\w+)(:)` with captures `keyword.other.type.conventional-commit` and `punctuation.separator.conventional-commit`. Sidebar grammar `patterns: [{ "include": "source.conventional-commit" }]`; core top-level `patterns: [{ "include": "#header" }]`.

- [ ] **Step 6: Verify formatting and lint**

Run: `pnpm lint`
Expected: exit 0.

- [ ] **Step 7: Launch an Extension Development Host for the user**

Run (background): `code --new-window --extensionDevelopmentPath="$PWD" "$PWD"`
Then STOP and ask the user: open Source Control in the new window, type `feat: test`, and say whether `feat` is coloured like a keyword.

- If coloured: continue.
- If not coloured: add `"languages": [{ "id": "scminput" }]` to `contributes`, relaunch, ask again.
- If still not coloured: STOP the plan and report to the user that the sidebar ignores TextMate grammars and approach C is needed.

- [ ] **Step 8: Commit**

```bash
git add package.json pnpm-lock.yaml biome.json .gitignore .vscodeignore syntaxes/
git commit -m "chore: scaffold the grammar extension"
```

### Task 2: Header grammar

**Files:**
- Modify: `syntaxes/conventional-commit.tmLanguage.json` (`header`)
- Modify: `package.json` (`test` script)
- Test: `test/scminput/header-*.test.txt` (one file per message, since the header is line 1 of each file's source)

**Interfaces:**
- Consumes: grammar entries and repository key `header` from Task 1.
- Produces: `test` script `vscode-tmgrammar-test 'test/**/*.test.txt'` (Task 4 adds `-g`).

Test file format (header line is stripped before tokenizing; lines starting with `#` followed by an assertion are not tokenized):

```
# SYNTAX TEST "text.scminput.conventional-commit" "header with scope and bang"
feat(parser)!: add a thing
# <---- keyword.other.type.conventional-commit
#   ^ punctuation.definition.scope.begin.conventional-commit
#    ^^^^^^ entity.name.type.scope.conventional-commit
#          ^ punctuation.definition.scope.end.conventional-commit
#           ^ keyword.control.breaking.conventional-commit
#            ^ punctuation.separator.conventional-commit
#              ^^^^^^^^^^^ meta.description.conventional-commit
```

- [ ] **Step 1: Write the failing tests**, one file each:
  - `header-plain`: `fix: correct a typo` -> type, separator, description scopes.
  - `header-scope`: `docs(readme): add install steps` -> type, both parens, scope, separator, description.
  - `header-bang`: `refactor!: drop node 18` -> `!` is `keyword.control.breaking.conventional-commit`.
  - `header-scope-bang`: the example above.
  - `header-colon-in-description`: `fix: handle a: b pairs` -> the second `:` is `meta.description` only, not `punctuation.separator`.
  - `header-casing`: `Feat: x` -> `Feat` is `keyword.other.type.conventional-commit`.
  - `header-not-conventional`: `Update stuff` -> `<----- - keyword.other.type.conventional-commit` (negative assertion).
  - `header-no-space`: `feat:no space` -> no `keyword.other.type` on `feat`.
  - `header-space-before-colon`: `feat :x` -> no `keyword.other.type`.
  - `header-empty-scope`: `feat(): x` -> no `keyword.other.type`.
  - `header-second-line`: line 1 `Update stuff`, line 2 `feat: x` -> line 2 has no `keyword.other.type`.

- [ ] **Step 2: Run to verify they fail**

Run: `pnpm test`
Expected: FAIL on every file except the negative-only ones.

- [ ] **Step 3: Implement `header`** as one `match` anchored to the start of the document: `type` = letters, optional `(` non-empty run without `)` `)`, optional `!`, `:`, one space, non-empty description to end of line. All-or-nothing: no partial-match fallback rules.

- [ ] **Step 4: Run to verify they pass**

Run: `pnpm test && pnpm lint`
Expected: all test files pass, lint exit 0.

- [ ] **Step 5: Commit**

```bash
git add syntaxes/ test/ package.json
git commit -m "feat: colour the commit header"
```

### Task 3: Footers and breaking changes

**Files:**
- Modify: `syntaxes/conventional-commit.tmLanguage.json` (`footer`, top-level patterns)
- Test: `test/scminput/footer-*.test.txt`

**Interfaces:**
- Consumes: `header` from Task 2.
- Produces: repository key `footer` that matches a single trailer line; the "only after the first blank line" region lives in the core top-level patterns so both consumers get it.

- [ ] **Step 1: Write the failing tests**, each starting with a valid header, a blank line, then:
  - `footer-colon`: `Reviewed-by: Jane Doe` -> token `variable.other.footer-token...`, `:` `punctuation.separator.footer...`, value `meta.footer-value...`.
  - `footer-hash`: `Fixes #42` -> token, ` #` separator, `42` value.
  - `footer-refs`: `Refs: #123` -> token `Refs`, separator `:`, value `#123`.
  - `footer-breaking-space`: `BREAKING CHANGE: drops x` -> both words `keyword.control.breaking.conventional-commit`.
  - `footer-breaking-dash`: `BREAKING-CHANGE: drops x` -> same.
  - `body-prose-midline`: body line `See the docs: here` -> no `variable.other.footer-token` anywhere on the line.
  - `body-prose-leading-word`: body line `Note: this is prose` -> coloured as a footer (documents the accepted limitation from the spec).
  - `footer-before-blank-line`: line 2 directly under the header is `Refs: 1` (no blank line between) -> not coloured.
  - `header-only`: header and nothing else -> header assertions pass (no region leak).
  - `header-blank-then-text`: header, blank line, `plain text` -> `plain text` has no scopes beyond the base grammar.

- [ ] **Step 2: Run to verify they fail**

Run: `pnpm test`
Expected: FAIL on the footer files.

- [ ] **Step 3: Implement**: a `begin`/`end` region starting at the first empty line and never ending (to end of document) that includes `#footer`; `footer` is a line-start `match` for `BREAKING[ -]CHANGE` or a token of `[\w-]+`, then `: ` or ` #`, then the value.

- [ ] **Step 4: Run to verify they pass**

Run: `pnpm test && pnpm lint`
Expected: all pass.

- [ ] **Step 5: Commit**

```bash
git add syntaxes/ test/
git commit -m "feat: colour footers and breaking changes"
```

### Task 4: COMMIT_EDITMSG injection

**Files:**
- Create: `syntaxes/git-commit.injection.tmLanguage.json`
- Create: `test/fixtures/git-commit.tmLanguage.json` (vendored)
- Modify: `package.json` (third grammar entry, `test` script)
- Test: `test/git-commit/*.test.txt`

**Interfaces:**
- Consumes: core repository keys `header`, `footer` and the region from Task 3.
- Produces: grammar entry `{ "scopeName": "text.git-commit.conventional-commit.injection", "path": "./syntaxes/git-commit.injection.tmLanguage.json", "injectTo": ["text.git-commit"] }`.

- [ ] **Step 1: Vendor the built-in grammar**: copy `/usr/share/code/resources/app/extensions/git-base/syntaxes/git-commit.tmLanguage.json` byte-for-byte to `test/fixtures/`. Its `information_for_contributors` field already names its upstream source; leave it.

- [ ] **Step 2: Change the test script** to `vscode-tmgrammar-test -g test/fixtures/git-commit.tmLanguage.json 'test/**/*.test.txt'`. If the tool does not merge `-g` with `package.json` grammars, create `test/grammars.json` in `package.json` format listing all four grammars (with `"language": "git-commit"` on the fixture) and use `--config test/grammars.json` instead.

- [ ] **Step 3: Write the failing tests** (header `# SYNTAX TEST "text.git-commit" "<desc>"`; comment token `#` collides with git comments only on lines that are assertions):
  - `tab-header`: `feat(ui)!: add x` -> same scopes as Task 2's scope-bang test.
  - `tab-footer`: header, blank, `Refs: #9` -> footer scopes.
  - `tab-overlong-60`: a conventional subject of exactly 60 chars -> columns 51-60 carry the same `invalid.deprecated...` scope the fixture applies to a plain 60-char subject (read the exact scope names from the fixture), plus the header scopes.
  - `tab-overlong-80`: 80 chars -> 51-72 `invalid.deprecated...`, 73-80 `invalid.illegal...`, as in the fixture.
  - `tab-comment`: `# Refs: 123` as a git comment line after the message -> `comment.line.number-sign.git-commit`, no `variable.other.footer-token`.
  - `tab-scissors`: a scissors line and a diff hunk below it -> fixture's diff scopes, no conventional-commit scopes.
  - `tab-plain-subject`: `Update stuff` -> no conventional-commit scopes; built-in scopes unchanged.

- [ ] **Step 4: Run to verify they fail**

Run: `pnpm test`
Expected: the `tab-*` files FAIL.

- [ ] **Step 5: Implement the injection**: `injectionSelector` targeting the built-in message scope only (read the fixture to pick it; must exclude comments and the diff). Include the core rules, and rebuild the overlong markers on the header line with lookbehind-anchored captures using the fixture's exact scope names. Add the grammar entry to `package.json`.

- [ ] **Step 6: Run to verify they pass**

Run: `pnpm test && pnpm lint`
Expected: all `scminput` and `git-commit` tests pass.

- [ ] **Step 7: Commit**

```bash
git add syntaxes/ test/ package.json
git commit -m "feat: colour conventional commits in COMMIT_EDITMSG"
```

### Task 5: README and packaging

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write `README.md`**: what it colours (a fenced plain-text example commit with a line underneath naming each coloured part), install from a release (`code --install-extension conventional-commits-syntax-0.1.0.vsix`), build from source (`pnpm install && pnpm package`), a `editor.tokenColorCustomizations` `textMateRules` snippet using the scope table, dev commands (`pnpm test`, `pnpm lint`, `pnpm format`), and a line that `test/fixtures/git-commit.tmLanguage.json` is a copy of VS Code's built-in grammar (MIT) used only by tests.

- [ ] **Step 2: Package and check contents**

Run: `pnpm package && unzip -l conventional-commits-syntax-0.1.0.vsix`
Expected: exit 0, no interactive prompt; listing contains `extension/package.json`, `extension/README.md`, the three `extension/syntaxes/*.json`, and nothing from `test/`, `docs/`, `node_modules/`.

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: add the README"
```

### Task 6: CI, release, Dependabot

**Files:**
- Create: `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `.github/dependabot.yml`

- [ ] **Step 1: Resolve action versions**: for `actions/checkout`, `actions/setup-node`, `actions/upload-artifact` get the latest major (`gh api repos/actions/<name>/releases/latest --jq .tag_name`). For `pnpm/action-setup` resolve tag and SHA, and run the advisory query (`gh api "/advisories?ecosystem=actions&affects=pnpm/action-setup"`). Record results for the final report.

- [ ] **Step 2: Write `ci.yml`**: on `push` and `pull_request` to `main`; `permissions: contents: read`; steps: checkout, `pnpm/action-setup` (version from `packageManager`), `setup-node` with `node-version: lts/*` and `cache: pnpm`, `pnpm install --frozen-lockfile`, `pnpm lint`, `pnpm test`, `pnpm package`, upload `*.vsix` as artifact `vsix`.

- [ ] **Step 3: Write `release.yml`**: on `push` tags `v*`; job-level `permissions: contents: write`; same build steps through `pnpm package`; then `gh release create "$GITHUB_REF_NAME" *.vsix --generate-notes` with `GH_TOKEN: ${{ github.token }}`. Fail if the tag without `v` differs from `package.json` `version` (`node -p "require('./package.json').version"`).

- [ ] **Step 4: Write `dependabot.yml`**: `github-actions` at `/` and `npm` at `/`, weekly.

- [ ] **Step 5: Lint YAML locally**

Run: `pnpm dlx @action-validator/cli .github/workflows/ci.yml .github/workflows/release.yml` (or `actionlint` if installed)
Expected: no errors.

- [ ] **Step 6: Commit**

```bash
git add .github/
git commit -m "ci: lint, test and package on push; release on tags"
```

### Task 7: Publish, release, install

- [ ] **Step 1: Create the private repo and push** (user-authorized for this repo)

Run: `gh repo create playday3008/conventional-commits-syntax --private --source . --remote origin --push`
Expected: repo created, `main` pushed.

- [ ] **Step 2: Watch CI**

Run: `gh run watch --exit-status $(gh run list --workflow ci.yml --limit 1 --json databaseId --jq '.[0].databaseId')`
Expected: success. On failure, fix, commit with `fix:`/`ci:`, push, repeat.

- [ ] **Step 3: Tag and release**

Run: `git tag -a v0.1.0 -m "v0.1.0" && git push origin v0.1.0`, then watch `release.yml` the same way.
Expected: success; `gh release view v0.1.0 --json assets --jq '.assets[].name'` prints `conventional-commits-syntax-0.1.0.vsix`.

- [ ] **Step 4: Install into the real profile and confirm with the user**

Run: `gh release download v0.1.0 -p '*.vsix' -D "$TMPDIR" && code --install-extension "$TMPDIR/conventional-commits-syntax-0.1.0.vsix"`
Then ask the user to reload VS Code and confirm colours in the sidebar box and a `COMMIT_EDITMSG` tab.
