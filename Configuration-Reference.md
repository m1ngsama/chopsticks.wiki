# Configuration Reference

## Design Principles

| Principle | Details |
|-----------|---------|
| **KISS** | No icon fonts, no unicode glyphs, plain ASCII throughout. `indentLine` uses `|`. Signs use `X`, `!`, `+`, `~`, `-`. |
| **Tiered LSP** | CoC when Node.js is available; vim-lsp as fallback. Both expose identical mappings. |
| **TTY-aware** | `g:is_tty` disables visually heavy features in console/SSH environments. |
| **Engineering-first** | Git workflow, session management, per-project config, persistent undo. |

---

## Runtime Flags

These are set early in `.vimrc` and control which features activate:

| Variable | Type | Description |
|----------|------|-------------|
| `g:is_tty` | bool | `1` when `$TERM` is `linux`, `screen`, or `builtin_gui` |
| `g:has_true_color` | bool | `1` when `$COLORTERM` is `truecolor` or `24bit` |
| `g:use_coc` | bool | `1` when Vim 8.0.1453+, Node.js present, and coc.nvim is installed |
| `g:use_vimlsp` | bool | `1` when CoC is not active and vim-lsp is installed |

Detection code:

```vim
let g:is_tty = ($TERM =~ 'linux' || $TERM =~ 'screen' || &term =~ 'builtin')
let g:has_true_color = ($COLORTERM == 'truecolor' || $COLORTERM == '24bit')

" (after plug#end())
let g:use_coc    = (has('nvim') || has('patch-8.0.1453')) && executable('node') && exists('g:plugs["coc.nvim"]')
let g:use_vimlsp = !g:use_coc && has('patch-8.0.0') && exists('g:plugs["vim-lsp"]')
```

---

## Core Vim Settings

| Setting | Value | Purpose |
|---------|-------|---------|
| `nocompatible` | — | Disable Vi compatibility |
| `number` + `relativenumber` | — | Line numbers (absolute + relative) |
| `cursorline` | disabled in TTY | Current line highlight |
| `scrolloff` | 10 | Scroll margin |
| `nowrap` | — | No line wrapping |
| `incsearch` | — | Incremental search |
| `ignorecase` + `smartcase` | — | Case-insensitive search, smart override |
| `hlsearch` | — | Highlight search results |
| `history` | 1000 | Command history entries |
| `wildmenu` + `wildmode` | `list:longest` | Bash-style tab completion |
| `mouse` | `a` | Mouse support in all modes |
| `encoding` | `utf-8` | File encoding |
| `foldmethod` | `indent` | Fold by indentation |
| `foldlevel` | 99 | Start with all folds open |
| `splitbelow` + `splitright` | — | New splits open below and right |
| `autoread` | — | Auto-reload externally changed files |
| `expandtab` | — | Spaces instead of tabs |
| `shiftwidth` / `tabstop` | 4 | Default indent width |
| `updatetime` | 300 | Faster CursorHold events (LSP) |
| `pumheight` | 15 | Completion popup max height |
| `lazyredraw` | — | Do not redraw during macros |
| `showmatch` + `mat` | 2 | Show matching brackets, 0.2s blink |
| `noerrorbells` + `novisualbell` | — | Silence all error bells |
| `nobackup` + `noswapfile` + `nowb` | — | No backup files |

---

## Persistent Undo

```vim
if has('persistent_undo')
    set undofile
    let &undodir = expand('~/.vim/.undo')
    silent! call mkdir(&undodir, 'p', 0700)
endif
```

Undo history survives Vim restarts. The `.undo/` directory is created automatically.

---

## Color Scheme

```vim
" Selection logic:
" true color + non-TTY  →  gruvbox (dark) with termguicolors
" 256-color + non-TTY   →  gruvbox (dark) with t_Co=256
" TTY/console            →  default colorscheme

colorscheme gruvbox     " change this line to switch schemes
```

Available schemes (installed): `gruvbox`, `dracula`, `solarized`, `onedark`.

Change scheme:

```vim
colorscheme dracula     " or: solarized, onedark, gruvbox
```

---

## TTY Mode Behavior

When `g:is_tty = 1`:

| Feature | Normal | TTY |
|---------|--------|-----|
| Color scheme | gruvbox (truecolor) | default (16-color) |
| `cursorline` | enabled | disabled |
| Airline separators | powerline symbols | plain ASCII ` `, `\|` |
| FZF preview window | `right:50%` | disabled |
| NERDTree auto-open | on directory launch | disabled |
| `indentLine` | enabled | disabled (not installed) |
| `synmaxcol` | 200 | 120 |
| Startup message | — | "Running in TTY mode — some features disabled" |

---

## Plugin List

### Navigation
| Plugin | Purpose |
|--------|---------|
| `preservim/nerdtree` | File tree sidebar |
| `junegunn/fzf` + `junegunn/fzf.vim` | Fuzzy finder (`:Files`, `:Buffers`, `:Rg`, `:Tags`, `:GFiles`) |

### Git
| Plugin | Purpose |
|--------|---------|
| `tpope/vim-fugitive` | `:Git` commands inside Vim |
| `airblade/vim-gitgutter` | Diff signs in the sign column |

### LSP and Completion
| Plugin | Condition | Purpose |
|--------|-----------|---------|
| `neoclide/coc.nvim` | Vim 8.0.1453+ AND Node.js | Full LSP, snippets, extension ecosystem |
| `prabirshrestha/vim-lsp` | No CoC | Pure VimScript LSP client |
| `mattn/vim-lsp-settings` | No CoC | Auto-configure language servers |
| `prabirshrestha/asyncomplete.vim` | No CoC | Async completion |
| `prabirshrestha/asyncomplete-lsp.vim` | No CoC | LSP completion source |

### Linting
| Plugin | Purpose |
|--------|---------|
| `dense-analysis/ale` | Async lint engine (always installed) |

### UI
| Plugin | Condition | Purpose |
|--------|-----------|---------|
| `vim-airline/vim-airline` | always | Status and tabline |
| `vim-airline/vim-airline-themes` | always | Airline themes |
| `mhinz/vim-startify` | always | Startup screen |
| `liuchengxu/vim-which-key` | always | Keybinding hint popup |
| `Yggdroot/indentLine` | non-TTY | Indent guide lines |
| `mbbill/undotree` | always | Undo history visualizer |
| `preservim/tagbar` | always | Code structure sidebar |

### Editing
| Plugin | Purpose |
|--------|---------|
| `tpope/vim-surround` | Change surrounding delimiters |
| `tpope/vim-commentary` | `gc` to toggle comments |
| `tpope/vim-repeat` | Repeat plugin maps with `.` |
| `jiangmiao/auto-pairs` | Auto-close brackets, quotes |
| `easymotion/vim-easymotion` | Jump anywhere with 2 keystrokes |
| `tpope/vim-unimpaired` | Bracket shortcut pairs (`[q`/`]q`, etc.) |
| `wellle/targets.vim` | Extra text objects |
| `honza/vim-snippets` | Snippet library |

### Language Packs
| Plugin | Purpose |
|--------|---------|
| `sheerun/vim-polyglot` | Syntax for 100+ languages |
| `fatih/vim-go` | Go development tools |

### Session
| Plugin | Purpose |
|--------|---------|
| `tpope/vim-obsession` | Continuous session saving |
| `dhruvasagar/vim-prosession` | Project-level session management |

### Color Schemes
| Plugin | |
|--------|--|
| `morhetz/gruvbox` | Default scheme |
| `dracula/vim` | Dracula |
| `altercation/vim-colors-solarized` | Solarized |
| `joshdick/onedark.vim` | One Dark |

---

## Session Management

Sessions are managed by `vim-obsession` + `vim-prosession`.

```vim
:Obsess        " start tracking current session
:Obsess!       " stop tracking
```

- `startify_session_persistence = 1` — auto-saves on quit
- `startify_session_autoload = 1` — auto-loads `Session.vim` from CWD on launch
- `startify_change_to_vcs_root = 1` — changes CWD to git root on file open

---

## Large File Handling

Files over **10 MB** automatically:
- Disable syntax highlighting
- Disable undo (`undolevels=-1`)
- Suppress `FileType` events
- Disable swapfile for that buffer
- Print: `"Large file (>10MB): syntax and undo disabled for performance."`

In TTY mode, files over **512 KB** also have syntax disabled.

---

## Project-Local Config

```vim
set exrc    " load .vimrc from CWD
set secure  " restrict dangerous commands in local .vimrc
```

Example project `.vimrc`:

```vim
set shiftwidth=2
let g:ale_python_black_options = '--line-length=100'
```

---

## Auto Commands Summary

| Event | Trigger | Action |
|-------|---------|--------|
| `BufReadPost` | any file | Restore last cursor position |
| `BufWritePre` | `.txt .js .py .wiki .sh .coffee` | Strip trailing whitespace |
| `BufWritePre` | any file | Create parent directories if missing |
| `BufReadPre` | any file > 10MB | Enable large file mode |
| `VimResized` | terminal resize | Equalize split sizes |
| `CursorHold` | CoC mode | Highlight symbol under cursor |
| `BufWritePre` | vim-lsp, specific filetypes | `LspDocumentFormatSync` |
| `BufEnter` | NERDTree only window | Auto-quit Vim |

---

← [[Language-Support]] | [[Troubleshooting]] →
