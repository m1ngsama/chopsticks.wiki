# LSP Setup

chopsticks uses a tiered LSP backend system. The correct backend is selected automatically at startup based on your environment — no manual configuration is needed.

---

## Backend Selection Logic

```
Condition                               Backend
──────────────────────────────────────────────────────────
Vim 8.0.1453+ AND Node.js 14.14+    →  CoC (coc.nvim)
Vim 8.0+ (no Node.js)               →  vim-lsp
Any configuration                    →  ALE (always active)
```

Runtime flags set in `.vimrc` after `plug#end()`:

```vim
let g:use_coc    = (has('nvim') || has('patch-8.0.1453')) && executable('node') && exists('g:plugs["coc.nvim"]')
let g:use_vimlsp = !g:use_coc && has('patch-8.0.0') && exists('g:plugs["vim-lsp"]')
```

Both backends provide **identical key mappings**: `gd`, `gy`, `gi`, `gr`, `K`, `[g`, `]g`, `,rn`, `,ca`, `,f`, `,ws`, `,o`, `,cD`.

---

## Backend 1: CoC (coc.nvim)

Requires **Vim 8.0.1453+** and **Node.js 14.14+**.

### Install CoC Language Servers

From inside Vim:

```vim
:CocInstall coc-pyright          " Python (Pyright)
:CocInstall coc-tsserver         " JavaScript / TypeScript
:CocInstall coc-go               " Go
:CocInstall coc-rust-analyzer    " Rust
:CocInstall coc-json             " JSON
:CocInstall coc-yaml             " YAML
:CocInstall coc-html coc-css     " HTML, CSS
:CocInstall coc-sh               " Shell / Bash
```

### CoC-Specific Key Mappings

| Key | Action |
|-----|--------|
| `,ad` | Show diagnostics in floating window |
| `,cA` | Code action on whole file |
| `,qf` | Quick-fix current line |
| `,cl` | Run code lens |
| `,cc` | CoC command list |
| `,cr` | Resume last CoC list |
| `Ctrl+Space` | Trigger completion manually |
| `Ctrl+f` / `Ctrl+b` | Scroll floating window (Vim 8.2.0750+) |

### CoC Configuration File

CoC reads `~/.vim/coc-settings.json`. Create or edit it with:

```vim
:CocConfig
```

Example:

```json
{
  "suggest.maxCompleteItemCount": 20,
  "diagnostic.errorSign": "X",
  "diagnostic.warningSign": "!",
  "python.pythonPath": "/usr/bin/python3"
}
```

### CoC Status Line

CoC integrates with vim-airline automatically. Current function name and error count are shown in the status line via:

```vim
set statusline^=%{coc#status()}%{get(b:,'coc_current_function','')}
```

### Symbol Highlighting

Under CoC, the symbol under the cursor and all its references are highlighted after `updatetime` (300ms) via `CocActionAsync('highlight')`.

---

## Backend 2: vim-lsp

Used when Node.js is unavailable. Pure VimScript implementation — no external runtime required beyond the language server binaries themselves.

### Install Language Servers

Open a file of your target language and run:

```vim
:LspInstallServer
```

`vim-lsp-settings` auto-detects the filetype and downloads the correct binary. Servers are installed to `~/.local/share/vim-lsp-settings/servers/` by default.

Configured language server mappings:

| Filetype | Server |
|----------|--------|
| Python | `pylsp`, `pyright-langserver` |
| Go | `gopls` |
| Rust | `rust-analyzer` |
| TypeScript | `typescript-language-server` |
| JavaScript | `typescript-language-server` |
| Shell | `bash-language-server` |

### Check Server Status

```vim
:LspStatus      " show running servers and their state
```

### vim-lsp Sign Column

```
X   error
!   warning
i   information
>   hint
```

### Auto-Format on Save (vim-lsp)

When vim-lsp is active, auto-format on save runs `LspDocumentFormatSync` via `BufWritePre` for: `python`, `go`, `rust`, `typescript`, `javascript`, `sh`.

**Note:** When vim-lsp is active, ALE's `fix_on_save` is automatically disabled (`g:ale_fix_on_save = !g:use_vimlsp`) to prevent double-formatting.

### asyncomplete Settings

```vim
set completeopt=menuone,noinsert,noselect
let g:asyncomplete_auto_popup = 1
let g:asyncomplete_popup_delay = 200   " ms before popup appears
```

---

## ALE (Always Active)

ALE handles linting regardless of which LSP backend is selected.

### Configured Linters

| Language | Linters |
|----------|---------|
| Python | `flake8`, `pylint` |
| JavaScript | `eslint` |
| TypeScript | `eslint`, `tsserver` |
| Go | `gopls`, `golint` |
| Rust | `cargo` |
| Shell | `shellcheck` |
| YAML | `yamllint` |
| Dockerfile | `hadolint` |

### Configured Fixers (auto-format)

| Language | Fixers |
|----------|--------|
| All | `remove_trailing_lines`, `trim_whitespace` |
| Python | `black`, `isort` |
| JavaScript | `prettier`, `eslint` |
| TypeScript | `prettier`, `eslint` |
| Go | `gofmt`, `goimports` |
| Rust | `rustfmt` |
| JSON | `prettier` |
| YAML | `prettier` |
| HTML | `prettier` |
| CSS | `prettier` |
| Markdown | `prettier` |

### ALE Behavior

- Linting runs on file **save** and **open** (not on every keystroke)
- Signs use ASCII: `X` error, `!` warning
- `fix_on_save` is enabled unless vim-lsp is active

---

## Completion Popup

Both backends use `pumheight=15` to cap the popup menu at 15 entries.

Navigation:

| Key | Action |
|-----|--------|
| `Tab` | Next item |
| `Shift+Tab` | Previous item |
| `Enter` | Confirm selection |

---

← [[Key-Mappings]] | [[Language-Support]] →
