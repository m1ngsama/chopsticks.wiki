# Key Mappings

Leader key: `,` (comma)
Press `,` and wait **500ms** → interactive popup (vim-which-key) lists all bindings.

---

## Files and Buffers

| Key | Action |
|-----|--------|
| `Ctrl+n` | Toggle NERDTree file explorer |
| `,n` | Reveal current file in NERDTree |
| `Ctrl+p` | Fuzzy file search (FZF `:Files`) |
| `,b` | Search open buffers (FZF `:Buffers`) |
| `,rg` | Project-wide content search (ripgrep + FZF) |
| `,rt` | Search tags (FZF `:Tags`) |
| `,gF` | Search git-tracked files (FZF `:GFiles`) |
| `,l` | Next buffer |
| `,h` | Previous buffer |
| `,bd` | Close current buffer (keeps window open) |
| `,ba` | Close all buffers |
| `,,` | Switch to last file (`Ctrl+^`) |
| `,m` | Open `~/buffer.md` scratch file |

---

## Save and Quit

| Key | Action |
|-----|--------|
| `,w` | Save current file (`:w!`) |
| `,q` | Quit (`:q`) |
| `,x` | Save and quit (`:x`) |
| `,wa` | Save all open buffers (`:wa`) |
| `<leader><CR>` | Clear search highlight |

---

## Windows and Splits

| Key | Action |
|-----|--------|
| `Ctrl+h` | Move to left window |
| `Ctrl+j` | Move to window below |
| `Ctrl+k` | Move to window above |
| `Ctrl+l` | Move to right window |
| `,=` | Increase window height (×1.5) |
| `,-` | Decrease window height (×0.67) |
| `,+` | Increase window width (×1.5) |
| `,_` | Decrease window width (×0.67) |

---

## Tabs

| Key | Action |
|-----|--------|
| `,tn` | New tab |
| `,tc` | Close tab |
| `,to` | Close all other tabs |
| `,tm` | Move tab |
| `,tl` | Toggle to last accessed tab |
| `,te` | Edit in new tab (current buffer's directory) |

---

## Code Intelligence (CoC / vim-lsp)

Both CoC and vim-lsp expose identical mappings. The active backend is selected automatically.

| Key | Action |
|-----|--------|
| `gd` | Go to definition |
| `gy` | Go to type definition |
| `gi` | Go to implementation |
| `gr` | Show all references |
| `K` | Hover documentation |
| `[g` | Previous diagnostic |
| `]g` | Next diagnostic |
| `,rn` | Rename symbol |
| `,f` | Format selected code (visual mode too) |
| `,ca` | Code action (cursor position) |
| `,cA` | Code action (whole file) — CoC only |
| `,qf` | Quick-fix current line — CoC only |
| `,cl` | Run code lens action — CoC only |
| `,o` | File outline (symbol list) |
| `,ws` | Workspace symbol search |
| `,cD` | Show all diagnostics |
| `,cr` | Resume last CoC list — CoC only |
| `,cc` | CoC command list — CoC only |
| `,ad` | Show CoC diagnostics floating window |
| `Tab` | Next completion item |
| `Shift+Tab` | Previous completion item |
| `Enter` | Confirm completion |
| `Ctrl+Space` | Trigger completion manually |

**Text objects** (CoC only, requires LSP support):

| Object | Inner | Outer |
|--------|-------|-------|
| Function | `if` | `af` |
| Class | `ic` | `ac` |

---

## Linting (ALE — always active)

| Key | Action |
|-----|--------|
| `[e` | Next error/warning |
| `]e` | Previous error/warning |
| `,aD` | Show error detail |

Sign column indicators: `X` = error, `!` = warning.

ALE lints asynchronously. Auto-fix on save is enabled for all formatters except when vim-lsp is active (to prevent double-formatting).

---

## Git (vim-fugitive + vim-gitgutter)

| Key | Action |
|-----|--------|
| `,gs` | Git status (`:Git status`) |
| `,gc` | Git commit (`:Git commit`) |
| `,gp` | Git push (`:Git push`) |
| `,gl` | Git pull (`:Git pull`) |
| `,gd` | Git diff (`:Gdiff`) |
| `,gb` | Git blame (`:Git blame`) |
| `,gF` | Git-tracked file search (FZF) |

In the Git status window: `s` to stage, `cc` to commit, `=` to toggle diff inline.

**Sign column** (vim-gitgutter): `+` added, `~` modified, `-` removed, `^` removed-first-line.

---

## Editing

| Key | Action |
|-----|--------|
| `s` + 2 chars | EasyMotion: jump to any visible position |
| `,j` | EasyMotion: jump to line below |
| `,k` | EasyMotion: jump to line above |
| `Space` | Toggle fold |
| `Y` | Yank to end of line (consistent with `D`, `C`) |
| `0` | Jump to first non-blank character |
| `n` / `N` | Search next/prev (cursor stays centered) |
| `Ctrl+d` | Half-page down (cursor stays centered) |
| `Ctrl+u` | Half-page up (cursor stays centered) |
| `>` | Indent (keeps visual selection) |
| `<` | Dedent (keeps visual selection) |
| `Alt+j` | Move line(s) down |
| `Alt+k` | Move line(s) up |
| `Q` | Disabled (prevents accidental Ex mode) |
| `gc` | Toggle comment (vim-commentary) |

**vim-surround** examples:

```
cs"'      change surrounding " to '
ds(       delete surrounding (
ysiw[     surround word with [
```

---

## Utilities

| Key | Action |
|-----|--------|
| `,ev` | Edit `~/.vimrc` |
| `,sv` | Reload `~/.vimrc` |
| `,so` | Source current file |
| `,F` | Format entire file (`gg=G`) |
| `,W` | Strip trailing whitespace |
| `,wd` | Change CWD to current buffer's directory |
| `,cp` | Copy full file path to system clipboard |
| `,cf` | Copy filename to system clipboard |
| `,y` | Yank to system clipboard |
| `,Y` | Yank line to system clipboard |
| `,*` | Search and replace word under cursor |
| `,qo` | Open quickfix list |
| `,qc` | Close quickfix list |
| `,ss` | Toggle spell checking |
| `,sn` | Next misspelling |
| `,sp` | Previous misspelling |
| `,sa` | Add word to dictionary |
| `,s?` | Suggest spelling corrections |
| `,sh` | Show syntax highlight stack (debug) |

---

## Function Keys

| Key | Action |
|-----|--------|
| `F2` | Toggle paste mode |
| `F3` | Toggle line numbers |
| `F4` | Toggle relative line numbers |
| `F5` | Toggle undo history (UndoTree) |
| `F8` | Toggle code tag browser (Tagbar) |

---

## Terminal

| Key | Action |
|-----|--------|
| `,tv` | Open terminal (vertical split) |
| `,th` | Open terminal (horizontal, 10 rows) |
| `Esc` | Exit terminal mode (back to normal mode) |
| `Ctrl+h/j/k/l` | Navigate windows from terminal mode |

---

## Navigation (vim-unimpaired style)

| Key | Action |
|-----|--------|
| `[q` / `]q` | Previous/next quickfix entry |
| `[e` / `]e` | Previous/next ALE error/warning |
| `[g` / `]g` | Previous/next LSP diagnostic |
| `Ctrl+o` | Jump back in jump list |
| `Ctrl+i` | Jump forward in jump list |

---

← [[Installation]] | [[LSP-Setup]] →
