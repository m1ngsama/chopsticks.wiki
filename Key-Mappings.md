# Key Mappings

Leader key: `,` (comma). Press `,` and wait 500ms for the interactive popup guide.

---

## Files and Buffers

| Key | Action |
|-----|--------|
| `Ctrl+n` | Toggle file tree (NERDTree) |
| `,n` | Reveal current file in NERDTree |
| `Ctrl+p` | Fuzzy file search (FZF — git-aware inside repos) |
| `,b` | Search open buffers (FZF) |
| `,rg` | Project-wide search (ripgrep + FZF) |
| `,rt` | Search tags (FZF) |
| `,gF` | Search git-tracked files (FZF) |
| `,l` | Next buffer |
| `,h` | Previous buffer |
| `,bd` | Close current buffer (preserves window layout) |
| `,,` | Switch to last file |

---

## Windows and Tabs

| Key | Action |
|-----|--------|
| `Ctrl+h/j/k/l` | Navigate between windows |
| `<Leader>=` | Increase window height |
| `<Leader>-` | Decrease window height |
| `<Leader>+` | Increase window width |
| `<Leader>_` | Decrease window width |
| `,tn` | New tab |
| `,tc` | Close tab |
| `,tl` | Toggle to last tab |
| `,te` | Open current buffer's path in new tab |

---

## Code Intelligence (CoC / vim-lsp)

These mappings are identical for both LSP backends.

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
| `,f` | Format selection (visual) or format (normal) |
| `,ca` | Code action at cursor |
| `,cA` | Code action on file (CoC) |
| `,o` | File outline |
| `,ws` | Workspace symbols |
| `,cD` | Diagnostics list |
| `,cr` | Resume last CoC list (CoC) |
| `,qf` | Quick-fix current line (CoC) |
| `,cl` | Run code lens (CoC) |
| `,cc` | CoC command list (CoC) |
| `,ad` | Show diagnostics floating window (CoC) |
| `Tab` | Next completion item |
| `Shift+Tab` | Previous completion item |
| `Enter` | Confirm completion |
| `Ctrl+Space` | Trigger completion manually (CoC) |

Text objects (CoC only): `if`/`af` — function, `ic`/`ac` — class

---

## Linting (ALE)

| Key | Action |
|-----|--------|
| `[e` | Previous error/warning |
| `]e` | Next error/warning |
| `,aD` | Show error details |

Signs in the gutter: `X` = error, `!` = warning

---

## Git Workflow (vim-fugitive)

| Key | Action |
|-----|--------|
| `,gs` | Git status |
| `,gc` | Git commit |
| `,gp` | Git push |
| `,gl` | Git pull |
| `,gd` | Git diff |
| `,gb` | Git blame |
| `,gF` | Search git-tracked files (FZF) |

---

## Engineering Utilities

| Key | Action |
|-----|--------|
| `,ev` | Edit `~/.vimrc` |
| `,sv` | Reload `~/.vimrc` |
| `,so` | Source current file |
| `,F` | Format entire file (= indent) |
| `,W` | Strip trailing whitespace |
| `,wa` | Save all open buffers |
| `,wd` | Change CWD to current buffer's directory |
| `,cp` | Copy file path to system clipboard |
| `,cf` | Copy filename to system clipboard |
| `,y` | Yank to system clipboard |
| `,Y` | Yank line to system clipboard |
| `,*` | Search + replace word under cursor (project) |
| `,qo` | Open quickfix list |
| `,qc` | Close quickfix list |
| `,m` | Open scratch markdown buffer |
| `,tv` | Open terminal (vertical split) |
| `,th` | Open terminal (horizontal, 10 rows) |
| `Esc` | Exit terminal mode |

---

## Navigation and Editing

| Key | Action |
|-----|--------|
| `s`+2ch | EasyMotion — jump anywhere with 2 keystrokes |
| `Space` | Toggle code fold |
| `Y` | Yank to end of line (consistent with `D`, `C`) |
| `n` / `N` | Search next/prev (cursor centered) |
| `Ctrl+d` / `Ctrl+u` | Half-page scroll (cursor centered) |
| `>` | Indent (keeps visual selection) |
| `<` | Dedent (keeps visual selection) |
| `[q` / `]q` | Previous/next quickfix (vim-unimpaired) |
| `[e` / `]e` | Previous/next ALE error/warning |
| `0` | Jump to first non-blank character |
| `Alt+j` / `Alt+k` | Move line down / up |
| `F2` | Toggle paste mode |
| `F3` | Toggle line numbers |
| `F4` | Toggle relative line numbers |
| `F5` | Toggle undo history (UndoTree) |
| `F8` | Toggle tag browser (Tagbar) |

---

## Spell Checking

| Key | Action |
|-----|--------|
| `,ss` | Toggle spell checking |
| `,sn` | Next misspelling |
| `,sp` | Previous misspelling |
| `,sa` | Add word to dictionary |
| `,s?` | Suggest corrections |

---

← [[Installation]] | [[LSP-Setup]] →
