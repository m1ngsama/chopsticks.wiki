# Troubleshooting

---

## Plugins not installed / out of date

```vim
:PlugInstall    " install missing plugins
:PlugUpdate     " update all plugins
:PlugStatus     " show install status
:PlugClean      " remove unused plugin directories
```

---

## CoC not working

**Check Node.js version:**

```bash
node --version    # must be >= 14.14
```

**Check CoC status inside Vim:**

```vim
:CocInfo          " show CoC version and diagnostics
:CocStart         " manually start CoC if it failed to load
```

**Common causes:**
- Node.js older than 14.14 → CoC silently falls back to vim-lsp
- Missing language server: run `:CocInstall coc-<language>`
- Incompatible Vim version (needs patch 8.0.1453+): run `:ver` and check

---

## vim-lsp server not starting

```vim
:LspInstallServer          " install server for current filetype
:LspStatus                 " show running server status and errors
```

**Check that the binary is accessible:**

```bash
which pylsp gopls rust-analyzer typescript-language-server
```

Servers are installed to `~/.local/share/vim-lsp-settings/servers/` by default.

---

## Colors look wrong / no colors

**Terminal does not support 256 colors:**

```bash
# Add to ~/.bashrc or ~/.zshrc
export TERM=xterm-256color
```

**No true color:**

```bash
# For terminals that support it (iTerm2, kitty, alacritty, etc.)
export COLORTERM=truecolor
```

**Verify the active color mode in Vim:**

```vim
:set termguicolors?   " should be 'termguicolors' when true color is on
:echo g:is_tty         " 0 = non-TTY (full color), 1 = TTY (limited color)
```

---

## ALE not finding linters

```bash
# Confirm tools are on $PATH
which flake8 pylint black isort    # Python
which eslint prettier typescript   # JavaScript/TypeScript
which gopls golint                 # Go
which shellcheck                   # Shell
which hadolint                     # Dockerfile
```

If a tool is installed but not on `$PATH` inside Vim, set the path explicitly:

```vim
" In ~/.vimrc or project .vimrc
let g:ale_python_black_executable = '/path/to/black'
```

ALE linting behavior (configured):
- Lints on file open: **disabled** (`ale_lint_on_enter = 0`)
- Lints on text change: **disabled** (`ale_lint_on_text_changed = 'never'`)
- Lints on insert leave: **disabled** (`ale_lint_on_insert_leave = 0`)
- Lints on save: **enabled** (default ALE behavior)

---

## FZF not working

```bash
# Install fzf
# Ubuntu/Debian
sudo apt install fzf
# macOS
brew install fzf
```

Verify:

```bash
which fzf && fzf --version
```

If FZF is installed but `Ctrl+p` does nothing, check `:scriptnames` for fzf loading.

---

## ripgrep (,rg) not working

```bash
# Ubuntu/Debian
sudo apt install ripgrep
# macOS
brew install ripgrep

which rg && rg --version
```

---

## NERDTree auto-opens in TTY mode

This is intentional — NERDTree auto-open is disabled in TTY mode for performance:

```vim
if !g:is_tty
    " auto-open NERDTree on directory launch
    ...
endif
```

Toggle manually: `Ctrl+n`

---

## Undo not persisting across sessions

The persistent undo directory `~/.vim/.undo/` is created automatically. Check that it exists and is writable:

```bash
ls -la ~/.vim/.undo/
```

If the directory is missing:

```bash
mkdir -p ~/.vim/.undo
```

---

## Which-key popup not appearing

Press `,` and **wait 500ms** without pressing another key. The timeout is controlled by:

```vim
set timeoutlen=500
```

If which-key is not installed, confirm it appears in `:PlugStatus`. If it shows as not installed, run `:PlugInstall`.

---

## Session not loading automatically

`vim-prosession` loads a session when Vim is launched in a directory that has a tracked session. Sessions are saved on quit (`startify_session_persistence = 1`).

- Start tracking: `:Obsess`
- Stop tracking: `:Obsess!`
- Check session file: `ls Session.vim` in your project directory

---

## indentLine hides quotes in JSON / Markdown

This is a known issue with `indentLine`'s `conceal` feature. The config already sets:

```vim
let g:indentLine_setConceal = 2
let g:indentLine_concealcursor = ''
```

And excludes `markdown` from `indentLine_fileTypeExclude`. If you still have issues, disable indentLine for a specific filetype:

```vim
autocmd FileType json IndentLinesDisable
```

---

## Large file causes Vim to freeze

For files over 10 MB, syntax and undo are disabled automatically. If you hit this on a smaller file, you can raise the threshold:

```vim
let g:LargeFile = 1024 * 1024 * 50   " 50MB threshold
```

Or disable syntax manually for the current buffer:

```vim
:set syntax=OFF
```

---

## Debug: What syntax group is under cursor?

```vim
,sh    " shows syntax highlight group stack for word under cursor
```

---

## Getting More Help

- `:help <topic>` — Vim built-in help
- `:PlugStatus` — plugin installation status
- `:CocInfo` — CoC diagnostics (CoC mode)
- `:LspStatus` — vim-lsp server status (vim-lsp mode)
- `:ALEInfo` — ALE linter configuration for current file
- `:messages` — recent Vim messages (errors, warnings)
- `:scriptnames` — all loaded scripts (check if a plugin loaded)

---

← [[Configuration-Reference]] | [[Home]] →
