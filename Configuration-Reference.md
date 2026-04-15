# Configuration Reference

---

## Design Principles

- **KISS** — No icon fonts, no Unicode glyphs, plain ASCII throughout
- **Pure VimScript LSP** — vim-lsp, no Node.js required
- **TTY-aware** — Automatic detection and optimization for console/SSH environments
- **Engineering-first** — Git workflow, session management, project-local config
- **Batteries included** — `install.sh` handles all dependencies automatically
- **Robust** — All autocmds in named augroups with `autocmd!`; no doubling on re-source

---

## Runtime Flags

Set automatically in `.vimrc` after `plug#end()` based on environment:

| Flag | Type | Meaning |
|------|------|---------|
| `g:is_tty` | 0/1 | 1 when running in a TTY (detected via `$TERM`: empty, `dumb`, `linux`, `screen`, or `builtin`) |

This flag gates conditional configuration — plugin settings, keybindings,
autocmds, and UI behavior.

---

## TTY Mode

When `g:is_tty = 1`:

- True color disabled
- cursorline disabled
- indentLine disabled
- FZF preview windows disabled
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
| `coc-settings.json` | Marksman Markdown LSP configuration |
| `QUICKSTART.md` | 5-minute getting-started guide |
| `README.md` | Key mapping documentation |
| `LICENSE` | MIT License |
| `get.sh` | Quick bootstrap script |

---

## Autocmd Augroups

All `autocmd` statements are in named augroups with `autocmd!` to prevent
doubling when `.vimrc` is re-sourced with `,sv`:

| Augroup | Trigger | Action |
|---------|---------|--------|
| `ChopstickTabHistory` | TabLeave | Track last tab |
| `ChopstickResize` | VimResized | Equalize splits |
| `ChopstickStartup` | VimEnter, StdinReadPre, User Startified | Layout on startup, detect stdin |
| `ChopstickCleanup` | BufWritePre | Strip trailing whitespace |
| `ChopstickFiletype` | BufReadPost, BufNewFile, FileType | Indent + filetype settings |
| `ChopstickFormatOptions` | FileType | Set format options per filetype |
| `ChopstickPaste` | InsertLeave | Auto-disable paste mode |
| `BWCCreateDir` | BufWritePre | Auto-create parent directories |
| `LargeFile` | BufReadPre | Disable features for files > 10 MB |
| `ChopstickTTYLargeFile` | BufReadPre | TTY: disable syntax for files > 512 KB |
| `TTYMessage` | VimEnter | Show TTY mode message once |
| `SLColors` | ColorScheme | Update custom statusline colors |
| `lsp_install` | User lsp_buffer_enabled | Configure vim-lsp per-buffer |
| `PlugBootstrap` | VimEnter | Auto-install vim-plug if missing |

---

## Plugin List

### Navigation
- **fzf + fzf.vim** — fuzzy finder (file, buffer, tag, ripgrep)

### Git
- **vim-fugitive** — Git commands inside Vim
- **vim-gitgutter** — diff signs in sign column (`+`, `~`, `-`)

### LSP and Completion
- **vim-lsp** — pure VimScript LSP client (no Node.js required)
- **vim-lsp-settings** — auto-configure language servers for vim-lsp
- **asyncomplete.vim** — async completion engine for vim-lsp
- **asyncomplete-lsp.vim** — LSP source for asyncomplete

### Linting
- **ALE** — asynchronous lint engine (always active)

### UI
- **vim-colors-solarized** — color scheme
- **vim-startify** — startup screen with sessions
- **indentLine** — indent guide lines (non-TTY only)
- **undotree** — undo history visualizer (`F5`)

### Editing
- **vim-surround** — change surrounding delimiters
- **vim-commentary** — `gc` to toggle comments
- **vim-repeat** — repeat plugin maps with `.`
- **auto-pairs** — auto-close brackets and quotes
- **vim-easymotion** — jump anywhere with `s`+2 chars
- **vim-unimpaired** — bracket shortcut pairs (`[q`/`]q`, etc.)
- **targets.vim** — extra text objects

### Markdown
- **vim-markdown** — Markdown syntax and features
- **previm** — Markdown preview in browser

### Language Syntax
- **vim-javascript** — JavaScript syntax
- **yats.vim** — TypeScript syntax
- **vim-go** — Go development (highlighting + formatting; LSP via gopls)

### Session
- **vim-obsession** — continuous session saving (`:Obsess`)
- **vim-tmux-navigator** — seamless Vim/tmux pane navigation

---

## Color Scheme

chopsticks uses **solarized** as its color scheme.

True color enabled when `$COLORTERM=truecolor`. Falls back to 256-color, then 16-color (TTY).

---

## Statusline

chopsticks uses a **custom native statusline** built with the `SLBuild` function.
No external statusline plugin is required. The statusline shows file path, modified
flag, filetype, encoding, line/column info, and git branch (via vim-fugitive).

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

<- [[Language-Support]] | [[Troubleshooting]] ->
