# Language Support

chopsticks supports 14 languages with per-filetype indent settings, ALE
linters/fixers, and LSP servers.

---

## Summary Table

| Language | Indent | Formatter | Linter | LSP (vim-lsp) |
|----------|--------|-----------|--------|---------------|
| Python | 4sp | black, isort | flake8, pylint | pylsp |
| JavaScript | 2sp | prettier, eslint | eslint | typescript-language-server |
| TypeScript | 2sp | prettier, eslint | eslint, tsserver | typescript-language-server |
| Go | tab | gofmt, goimports | staticcheck | gopls |
| Rust | 4sp | rustfmt | cargo | rust-analyzer |
| Shell | 2sp | -- | shellcheck | bash-language-server |
| YAML | 2sp | prettier | yamllint | yaml-language-server |
| HTML | 2sp | prettier | -- | vscode-html-language-server |
| CSS / SCSS | 2sp | prettier | stylelint | vscode-css-language-server |
| Less | 2sp | prettier | -- | -- |
| JSON | 2sp | prettier | -- | vscode-json-language-server |
| Markdown | 2sp | prettier | markdownlint | marksman |
| SQL | 4sp | sqlfluff | sqlfluff | sqls |
| Dockerfile | 2sp | -- | hadolint | -- |

---

## Python

**Indent:** 4 spaces. **Color column:** 88 (black default line length).

```bash
pip install black isort flake8 pylint
```

```vim
:LspInstallServer    " open a .py file first
```

- `black` + `isort` run on save
- `flake8` + `pylint` show diagnostics in sign column
- Color column at column 88

---

## JavaScript / TypeScript

**Indent:** 2 spaces.

```bash
npm install -g prettier eslint typescript
```

```vim
:LspInstallServer    " open a .js or .ts file first
```

- `prettier` + `eslint` run on save
- `typescript-language-server` provides IntelliSense (types, completions, go-to-def)

---

## Go

**Indent:** tabs (4-wide). `colorcolumn` not set.

```bash
go install golang.org/x/tools/gopls@latest
go install golang.org/x/tools/cmd/goimports@latest
go install honnef.co/go/tools/cmd/staticcheck@latest
```

```vim
:LspInstallServer    " open a .go file first
```

- `gofmt` + `goimports` run on save
- `staticcheck` replaces archived `golint`
- vim-go provides syntax highlighting; LSP handled by `gopls` via vim-lsp

---

## Rust

**Indent:** 4 spaces.

```bash
rustup component add rustfmt rust-analyzer
```

```vim
:LspInstallServer    " open a .rs file first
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
:LspInstallServer    " open a .sh file first
```

---

## YAML

**Indent:** 2 spaces.

```bash
pip install yamllint
```

```vim
:LspInstallServer    " open a .yaml file first
```

---

## HTML

**Indent:** 2 spaces.

```bash
npm install -g prettier
```

```vim
:LspInstallServer    " open a .html file first
```

---

## CSS / SCSS

**Indent:** 2 spaces.

```bash
npm install -g prettier stylelint stylelint-config-standard
```

```vim
:LspInstallServer    " open a .css file first
```

---

## JSON

**Indent:** 2 spaces. indentLine disabled for JSON (avoids conceal issues).

```bash
npm install -g prettier
```

```vim
:LspInstallServer    " open a .json file first
```

---

## Markdown

**Indent:** 2 spaces. Word wrap, spell check, `tw=0` (no hard wrap).

```bash
npm install -g prettier markdownlint-cli
brew install marksman    # macOS — or: ./install.sh
```

Markdown LSP via `marksman` — see [[LSP-Setup]] for installation details.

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

<- [[LSP-Setup]] | [[Configuration-Reference]] ->
