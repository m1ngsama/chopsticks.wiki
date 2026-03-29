# Configuration Reference

---

## Design Principles

- **KISS** — No icon fonts, no Unicode glyphs, plain ASCII throughout
- **Tiered LSP** — CoC (full) with vim-lsp fallback; works with or without Node.js
- **TTY-aware** — Automatic detection and optimization for console/SSH environments
- **Engineering-first** — Git workflow, session management, project-local config
- **Batteries included** — `install.sh` handles all dependencies automatically
- **Robust** — All autocmds in named augroups with `autocmd!`; no doubling on re-source

---

## Runtime Flags

Set automatically in `.vimrc` after `plug#end()` based on environment:

| Flag | Type | Meaning |
|------|------|---------|
| `g:use_coc` | 0/1 | 1 when Vim 8.0.1453+ AND Node.js 14.14+ AND coc.nvim loaded |
| `g:use_vimlsp` | 0/1 | 1 when no CoC, Vim 8.0+ AND vim-lsp loaded |
| `g:is_tty` | 0/1 | 1 when running in a TTY (`$TERM=linux` or `screen`) |

These flags gate all conditional configuration — plugin settings, keybindings,
autocmds, and UI behavior.

---

## TTY Mode

When `g:is_tty = 1`:

- True color disabled
- cursorline disabled
- indentLine disabled
- FZF preview windows disabled
- NERDTree auto-open on `vim .` skipped
- Powerline separators replaced with plain ASCII in airline
- `synmaxcol` reduced from 200 to 120
- `lazyredraw` enabled
- Files > 512 KB have syntax disabled
- Startup message shown once

---

## Files

| File | Purpose |
|------|---------|
| `.vimrc` | Main configuration (~1300 lines) |
| `install.sh` | Cross-platform installer |
| `coc-settings.json` | CoC configuration (marksman Markdown LSP, format-on-save) |
| `QUICKSTART.md` | 5-minute getting-started guide |
| `CHANGELOG.md` | Version history |

---

## Autocmd Augroups

All `autocmd` statements are in named augroups with `autocmd!` to prevent
doubling when `.vimrc` is re-sourced with `,sv`:

| Augroup | Trigger | Action |
|---------|---------|--------|
| `ChopstickTabHistory` | TabLeave | Track last tab |
| `ChopstickResize` | VimResized | Equalize splits |
| `ChopstickStdin` | StdinReadPre | Track stdin reads |
| `ChopstickStartup` | VimEnter, User Startified | Layout on startup |
| `NERDTreeAutoClose` | BufEnter | Close vim if only NERDTree left |
| `CocHighlight` | CursorHold | Highlight symbol references |
| `ChopstickCleanup` | BufWritePre | Strip trailing whitespace |
| `ChopstickFiletype` | BufReadPost, BufNewFile, FileType | Indent + filetype settings |
| `BWCCreateDir` | BufWritePre | Auto-create parent directories |
| `LargeFile` | BufReadPre | Disable features for files > 10 MB |
| `ChopstickTTYLargeFile` | BufReadPre | TTY: disable syntax for files > 512 KB |
| `TTYMessage` | VimEnter | Show TTY mode message once |
| `ChopstickWhichKey` | VimEnter | Register which-key bindings |
| `ChopstickStartify` | User Startified | Fix buftype for NERDTree compat |
| `lsp_install` | User lsp_buffer_enabled | Configure vim-lsp per-buffer |

---

## Plugin List

### Navigation
- **NERDTree** — file tree explorer
- **fzf + fzf.vim** — fuzzy finder (file, buffer, tag, ripgrep)

### Git
- **vim-fugitive** — Git commands inside Vim
- **vim-gitgutter** — diff signs in sign column (`+`, `~`, `-`)

### LSP and Completion
- **coc.nvim** — full LSP + completion + snippets (requires Node.js 14.14+)
- **vim-lsp** — pure VimScript LSP client (no Node.js fallback)
- **vim-lsp-settings** — auto-configure language servers for vim-lsp
- **asyncomplete.vim** — async completion engine for vim-lsp

### Linting
- **ALE** — asynchronous lint engine (always active)

### UI
- **vim-airline** — status and tabline
- **vim-startify** — startup screen with sessions
- **vim-which-key** — keybinding hint popup (`,` + 500ms)
- **indentLine** — indent guide lines (non-TTY only)
- **undotree** — undo history visualizer (`F5`)
- **tagbar** — code structure sidebar (`F8`)

### Editing
- **vim-surround** — change surrounding delimiters
- **vim-commentary** — `gc` to toggle comments
- **auto-pairs** — auto-close brackets and quotes
- **vim-easymotion** — jump anywhere with `s`+2 chars
- **vim-unimpaired** — bracket shortcut pairs (`[q`/`]q`, etc.)
- **targets.vim** — extra text objects
- **vim-snippets** — snippet library

### Language Packs
- **vim-polyglot** — syntax for 100+ languages
- **vim-go** — Go development (highlighting + formatting; LSP via coc-go)

### Session
- **vim-obsession** — continuous session saving (`:Obsess`)
- **vim-prosession** — project-level session management

### Color Schemes
- **gruvbox** (default), **dracula**, **solarized**, **onedark**

---

## Color Scheme

Change in `~/.vimrc`:

```vim
colorscheme dracula    " or: gruvbox, solarized, onedark
```

True color enabled when `$COLORTERM=truecolor`. Falls back to 256-color, then 16-color (TTY).

---

## Project-Local Config

Place `.vimrc` in any project root:

```vim
" project/.vimrc
set shiftwidth=2
let g:ale_python_black_options = '--line-length=100'
```

Loaded automatically via `set exrc`. Security-restricted via `set secure`.

---

← [[Language-Support]] | [[Troubleshooting]] →
