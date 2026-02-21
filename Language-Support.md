# Language Support

chopsticks provides out-of-the-box configuration for common languages via filetype-specific settings in `.vimrc` combined with ALE fixers/linters and LSP backends.

---

## Summary Table

| Language | Indent | Formatter | Linter | LSP Server |
|----------|--------|-----------|--------|------------|
| Python | 4 spaces | black + isort | flake8, pylint | coc-pyright / pylsp |
| JavaScript | 2 spaces | prettier, eslint | eslint | coc-tsserver / typescript-language-server |
| TypeScript | 2 spaces | prettier, eslint | eslint, tsserver | coc-tsserver / typescript-language-server |
| Go | tabs (4) | gofmt, goimports | gopls, golint | coc-go / gopls |
| Rust | 4 spaces | rustfmt | cargo | coc-rust-analyzer / rust-analyzer |
| Shell | 2 spaces | — | shellcheck | coc-sh / bash-language-server |
| YAML | 2 spaces | prettier | yamllint | coc-yaml |
| HTML | 2 spaces | prettier | — | coc-html |
| CSS | 2 spaces | prettier | — | coc-css |
| Markdown | 2 spaces | prettier | — | — |
| JSON | 2 spaces | prettier | — | coc-json |
| Dockerfile | 2 spaces | — | hadolint | — |
| Makefile | tabs (8) | — | — | — |
| Go | noexpandtab | gofmt, goimports | gopls | coc-go / gopls |

---

## Python

**Indent:** 4 spaces. **Color column:** 88 (black's default line length).

Install tools:

```bash
pip install black flake8 pylint isort
```

With Node.js (CoC):

```vim
:CocInstall coc-pyright
```

Without Node.js (vim-lsp):

```vim
:LspInstallServer    " opens a .py file first
```

On save: `black` formats, `isort` sorts imports, `flake8` and `pylint` show diagnostics in the sign column.

---

## JavaScript / TypeScript

**Indent:** 2 spaces.

Install tools:

```bash
npm install -g prettier eslint typescript
```

With Node.js:

```vim
:CocInstall coc-tsserver
```

Without Node.js:

```vim
:LspInstallServer    " opens a .ts or .js file first
```

`.jsx` and `.tsx` files are detected automatically as `javascript.jsx` and `typescript.tsx`.

---

## Go

**Indent:** tabs (4-wide). Uses `noexpandtab`.

Install gopls:

```bash
go install golang.org/x/tools/gopls@latest
go install golang.org/x/tools/cmd/goimports@latest
```

With Node.js:

```vim
:CocInstall coc-go
```

Without Node.js, vim-lsp uses `gopls` directly:

```vim
:LspInstallServer    " opens a .go file first
```

On save: `gofmt` and `goimports` run automatically.

The `vim-go` plugin provides additional Go tooling: `:GoTest`, `:GoBuild`, `:GoRun`, `:GoDoc`, struct tag editing, and more.

---

## Rust

**Indent:** 4 spaces.

Install:

```bash
# rust-analyzer — via rustup
rustup component add rust-analyzer
```

With Node.js:

```vim
:CocInstall coc-rust-analyzer
```

Without Node.js:

```vim
:LspInstallServer    " opens a .rs file first
```

On save: `rustfmt` formats automatically. `cargo` is used for linting.

---

## Shell / Bash

**Indent:** 2 spaces.

Install:

```bash
# Ubuntu/Debian
sudo apt install shellcheck
# macOS
brew install shellcheck
```

With Node.js:

```vim
:CocInstall coc-sh
```

Without Node.js, `bash-language-server` is installed via `:LspInstallServer`.

---

## YAML

**Indent:** 2 spaces.

Install:

```bash
pip install yamllint
npm install -g prettier
```

With Node.js:

```vim
:CocInstall coc-yaml
```

On save: `prettier` formats. `yamllint` reports diagnostics.

---

## JSON

**Indent:** 2 spaces.

With Node.js:

```vim
:CocInstall coc-json
```

On save: `prettier` formats. `indentLine` is disabled for JSON to prevent quote concealment.

---

## HTML / CSS

**Indent:** 2 spaces.

Install:

```bash
npm install -g prettier
```

With Node.js:

```vim
:CocInstall coc-html coc-css
```

On save: `prettier` formats.

---

## Markdown

**Indent:** 2 spaces. `wrap`, `linebreak`, and `spell` are enabled automatically.

Install:

```bash
npm install -g prettier
```

On save: `prettier` formats. `indentLine` is disabled for Markdown to avoid display issues.

---

## Dockerfile

**Indent:** 2 spaces. Files matching `Dockerfile*` are detected automatically.

Install:

```bash
# hadolint linter
# Ubuntu/Debian
sudo apt install hadolint
# macOS
brew install hadolint
```

---

## Makefile

**Indent:** real tabs (8-wide, `noexpandtab`). Makefiles require tabs — this is set correctly.

---

## Per-Project Overrides

Place a `.vimrc` in your project root to override any language settings:

```vim
" project/.vimrc
set shiftwidth=2          " use 2-space indent for this project
let g:ale_python_black_options = '--line-length=100'
```

Loaded automatically via `set exrc`. Restricted from dangerous commands via `set secure`.

---

← [[LSP-Setup]] | [[Configuration-Reference]] →
