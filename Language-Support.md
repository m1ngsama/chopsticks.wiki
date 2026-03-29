# Language Support

chopsticks supports 14 languages with per-filetype indent settings, ALE
linters/fixers, and LSP servers.

---

## Summary Table

| Language | Indent | Formatter | Linter | LSP (CoC) | LSP (vim-lsp) |
|----------|--------|-----------|--------|-----------|---------------|
| Python | 4sp | black, isort | flake8, pylint | coc-pyright | pylsp |
| JavaScript | 2sp | prettier, eslint | eslint | coc-tsserver | typescript-language-server |
| TypeScript | 2sp | prettier, eslint | eslint, tsserver | coc-tsserver | typescript-language-server |
| Go | tab | gofmt, goimports | staticcheck | coc-go | gopls |
| Rust | 4sp | rustfmt | cargo | coc-rust-analyzer | rust-analyzer |
| Shell | 2sp | — | shellcheck | coc-sh | bash-language-server |
| YAML | 2sp | prettier | yamllint | coc-yaml | yaml-language-server |
| HTML | 2sp | prettier | — | coc-html | vscode-html-language-server |
| CSS / SCSS | 2sp | prettier | stylelint | coc-css | vscode-css-language-server |
| Less | 2sp | prettier | — | — | — |
| JSON | 2sp | prettier | — | coc-json | vscode-json-language-server |
| Markdown | 2sp | prettier | markdownlint | marksman (coc-settings.json) | marksman |
| SQL | 4sp | sqlfluff | sqlfluff | — | sqls |
| Dockerfile | 2sp | — | hadolint | — | — |

---

## Python

**Indent:** 4 spaces. **Color column:** 88 (black default line length).

```bash
pip install black isort flake8 pylint
```

```vim
:CocInstall coc-pyright
```

- `black` + `isort` run on save (CoC mode)
- `flake8` + `pylint` show diagnostics in sign column
- Color column at column 88

---

## JavaScript / TypeScript

**Indent:** 2 spaces.

```bash
npm install -g prettier eslint typescript
```

```vim
:CocInstall coc-tsserver
```

- `prettier` + `eslint` run on save
- `tsserver` provides IntelliSense (types, completions, go-to-def)

---

## Go

**Indent:** tabs (4-wide). `colorcolumn` not set.

```bash
go install golang.org/x/tools/gopls@latest
go install golang.org/x/tools/cmd/goimports@latest
go install honnef.co/go/tools/cmd/staticcheck@latest
```

```vim
:CocInstall coc-go
```

- `gofmt` + `goimports` run on save
- `staticcheck` replaces archived `golint`
- vim-go provides syntax highlighting; LSP handled by `coc-go` / `gopls`

---

## Rust

**Indent:** 4 spaces.

```bash
rustup component add rustfmt rust-analyzer
```

```vim
:CocInstall coc-rust-analyzer
```

- `rustfmt` runs on save
- `cargo` provides lint diagnostics

---

## Shell

**Indent:** 2 spaces.

```bash
brew install shellcheck    # macOS
sudo apt install shellcheck
```

```vim
:CocInstall coc-sh
```

---

## YAML

**Indent:** 2 spaces.

```bash
pip install yamllint
```

```vim
:CocInstall coc-yaml
```

---

## HTML

**Indent:** 2 spaces.

```bash
npm install -g prettier
```

```vim
:CocInstall coc-html
```

---

## CSS / SCSS

**Indent:** 2 spaces.

```bash
npm install -g prettier stylelint stylelint-config-standard
```

```vim
:CocInstall coc-css
```

---

## JSON

**Indent:** 2 spaces. indentLine disabled for JSON (avoids conceal issues).

```bash
npm install -g prettier
```

```vim
:CocInstall coc-json
```

---

## Markdown

**Indent:** 2 spaces. Word wrap, spell check, `tw=0` (no hard wrap).

```bash
npm install -g prettier markdownlint-cli
brew install marksman    # macOS — or: ./install.sh
```

Markdown LSP via `marksman` configured in `~/.vim/coc-settings.json` (not a
CoC extension — configured as a native `languageserver` entry). See [[LSP-Setup]].

---

## SQL

**Indent:** 4 spaces.

```bash
pip install sqlfluff
```

- `sqlfluff` handles both linting and formatting

---

## Dockerfile

**Indent:** 2 spaces.

```bash
brew install hadolint           # macOS
sudo pacman -S hadolint         # Arch
# apt: download binary from https://github.com/hadolint/hadolint/releases
# or: ./install.sh (handles automatically)
```

---

← [[LSP-Setup]] | [[Configuration-Reference]] →
