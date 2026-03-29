# LSP Setup

chopsticks uses a tiered LSP backend system. The correct backend is selected
automatically at startup — no manual configuration needed.

---

## Backend Selection

```
Condition                               Backend
-------------------------------------------------------
Vim 8.0.1453+ AND Node.js 14.14+    →  CoC (coc.nvim)
Vim 8.0+ (no Node.js)               →  vim-lsp
Any configuration                    →  ALE (always active)
```

Runtime flags (set in `.vimrc` after `plug#end()`):

```vim
let g:use_coc    = (has('patch-8.0.1453')) && executable('node') && exists('g:plugs["coc.nvim"]')
let g:use_vimlsp = !g:use_coc && has('patch-8.0.0') && exists('g:plugs["vim-lsp"]')
```

Both backends expose **identical key mappings**: `gd`, `gy`, `gi`, `gr`, `K`,
`[g`, `]g`, `,rn`, `,ca`, `,f`, `,ws`, `,o`, `,cD`.

---

## Backend 1: CoC (coc.nvim)

Requires **Vim 8.0.1453+** and **Node.js 14.14+**.

### Install CoC Extensions

From inside Vim (or let `install.sh` handle it):

```vim
:CocInstall coc-pyright          " Python (Pyright)
:CocInstall coc-tsserver         " JavaScript / TypeScript
:CocInstall coc-go               " Go
:CocInstall coc-rust-analyzer    " Rust
:CocInstall coc-json             " JSON
:CocInstall coc-yaml             " YAML
:CocInstall coc-html coc-css     " HTML, CSS
:CocInstall coc-sh               " Shell / Bash
:CocInstall coc-sql              " SQL
```

Or all at once:

```vim
:CocInstall coc-json coc-tsserver coc-pyright coc-sh coc-html coc-css coc-yaml coc-go coc-rust-analyzer coc-sql
```

### Markdown LSP (marksman)

Markdown LSP is handled differently — `coc-marksman` does not exist on npm.
Instead, `marksman` is configured as a native language server in `coc-settings.json`:

```json
{
  "languageserver": {
    "marksman": {
      "command": "marksman",
      "args": ["server"],
      "filetypes": ["markdown"],
      "rootPatterns": [".git", ".marksman.toml"]
    }
  }
}
```

This file is at `~/.vim/coc-settings.json` (symlinked from the repo by `install.sh`).

Install the `marksman` binary:

```bash
brew install marksman                 # macOS
sudo pacman -S marksman               # Arch
./install.sh                          # auto-installs on all platforms
```

### CoC-Specific Keys

| Key | Action |
|-----|--------|
| `,ad` | Show diagnostics in floating window |
| `,cA` | Code action on whole file |
| `,qf` | Quick-fix current line |
| `,cl` | Run code lens |
| `,cc` | CoC command list |
| `,cr` | Resume last CoC list |
| `Ctrl+Space` | Trigger completion manually |

---

## Backend 2: vim-lsp

Used automatically when Node.js is not available. Pure VimScript, no external
runtime required.

### Install Language Servers

Open a source file of the target language, then:

```vim
:LspInstallServer
```

`vim-lsp-settings` detects the filetype and downloads the correct server binary.

Check status:

```vim
:LspStatus
```

### Configured Servers

| Filetype | Server |
|----------|--------|
| Python | pylsp, pyright-langserver |
| Go | gopls |
| Rust | rust-analyzer |
| TypeScript/JavaScript | typescript-language-server |
| Shell | bash-language-server |
| HTML | vscode-html-language-server |
| CSS/SCSS | vscode-css-language-server |
| JSON | vscode-json-language-server |
| YAML | yaml-language-server |
| Markdown | marksman |
| SQL | sqls |

### vim-lsp Notes

- Tab/Enter/Shift+Tab completion mirrors CoC behavior
- Format-on-save active for: Python, Go, Rust, TypeScript, JavaScript, Shell
- ALE fix-on-save disabled in vim-lsp mode (avoids double-format)

---

## ALE (always active)

ALE provides async linting regardless of which LSP backend is active.

- Lints on file open and on leaving insert mode
- Signs: `X` = error, `!` = warning
- Navigate: `[e` / `]e`, detail: `,aD`
- Fix-on-save: enabled when using CoC, disabled when using vim-lsp

---

← [[Key-Mappings]] | [[Language-Support]] →
