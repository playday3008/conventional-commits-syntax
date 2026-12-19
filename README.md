# Conventional Commits Syntax

Syntax highlighting for [Conventional Commits](https://www.conventionalcommits.org/) messages in VS Code, in both places a commit message gets written:

- the Source Control input box in the sidebar
- a `COMMIT_EDITMSG` tab, when git uses `code --wait` as its editor

It is grammar-only: no extension code runs, and nothing is validated. Pair it with a linter such as commitlint if you want rules enforced.

## What gets coloured

```text
feat(parser)!: support nested scopes

Long body text stays plain, even with a colon: like this.

Refs: #123
Reviewed-by: Jane Doe
BREAKING CHANGE: the old scope syntax is gone
```

- Header, first line only: the type (`feat`), the scope (`parser`) and its parentheses, the breaking `!`, and the `:` separator. A first line that does not match `type(scope)!: description` is left uncoloured.
- Footers, after the first blank line: the token (`Refs`, `Reviewed-by`) and its `:` or ` #` separator.
- The breaking `!` uses a `constant.character` scope, which the Dark 2026 and Light 2026 themes show in red. `BREAKING CHANGE` and `BREAKING-CHANGE` footer tokens are coloured like keywords.

The description, the body and footer values stay plain. Colours come from your theme. In a `COMMIT_EDITMSG` tab, VS Code's own highlighting (comments, the diff from `git commit -v`, and the markers past 50 and 72 characters on the subject line) still works. The one exception: when the type and scope alone run past column 50, the characters of the type and scope beyond it are not marked; the description still is.

## Install

Download the `.vsix` from the latest release, then:

```sh
code --install-extension conventional-commits-syntax-0.1.1.vsix
```

To build it yourself:

```sh
pnpm install
pnpm package
code --install-extension conventional-commits-syntax-0.1.1.vsix
```

## Custom colours

Every part has its own scope, so you can colour it in `settings.json`:

```jsonc
"editor.tokenColorCustomizations": {
  "textMateRules": [
    { "scope": "keyword.other.type.conventional-commit", "settings": { "foreground": "#569cd6" } },
    { "scope": "entity.name.type.scope.conventional-commit", "settings": { "foreground": "#4ec9b0" } },
    { "scope": "keyword.control.breaking.conventional-commit", "settings": { "foreground": "#f44747", "fontStyle": "bold" } },
    { "scope": "entity.name.tag.footer-token.conventional-commit", "settings": { "foreground": "#c586c0" } }
  ]
}
```

| Part                    | Scope                                                                                                             |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- |
| type                    | `keyword.other.type.conventional-commit`                                                                          |
| `(` / `)`               | `punctuation.definition.scope.begin.conventional-commit` / `punctuation.definition.scope.end.conventional-commit` |
| scope                   | `entity.name.type.scope.conventional-commit`                                                                      |
| `!`                     | `constant.character.breaking.conventional-commit`                                                                 |
| `:` after the header    | `punctuation.separator.conventional-commit`                                                                       |
| description             | `meta.description.conventional-commit`                                                                            |
| footer token            | `entity.name.tag.footer-token.conventional-commit`                                                                |
| footer `:` / ` #`       | `punctuation.separator.footer.conventional-commit`                                                                |
| footer value            | `meta.footer-value.conventional-commit`                                                                           |
| `BREAKING CHANGE` token | `keyword.control.breaking.conventional-commit`                                                                    |

## Development

```sh
pnpm test     # grammar tests (vscode-tmgrammar-test)
pnpm lint     # biome formatting and lint check
pnpm format   # apply biome formatting
pnpm package  # build the .vsix
```

To try changes live, run `code --extensionDevelopmentPath="$PWD"` and type a message in the new window's Source Control box.

Tests live in `test/scminput` (the sidebar box) and `test/git-commit` (the tab). `test/fixtures/git-commit.tmLanguage.json` and `test/fixtures/diff.tmLanguage.json` are copies of the grammars that ship with VS Code (MIT licensed), used only so the tab tests can run without a VS Code install.

Footers are matched on any line after the first blank line that looks like a trailer (`Token: value` or `Token #value`, with no spaces in the token), not only in the final paragraph. A body line such as `Note: this is prose` is therefore coloured as a footer.
