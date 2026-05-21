# Architecture

## Layout

```text
~/.vim/
├── .vimrc              thin loader
├── modules/
│   ├── env.vim         profiles, feature flags, TTY detection
│   ├── plugins.vim     vim-plug declarations
│   ├── core.vim        settings, leader, base keymaps
│   ├── ui.vim          colorscheme, statusline, startify
│   ├── editing.vim     easymotion, undo tree, yank highlight
│   ├── navigation.vim  FZF, netrw, windows, terminals
│   ├── lsp.vim         vim-lsp and asyncomplete
│   ├── lint.vim        ALE linting and formatting
│   ├── git.vim         fugitive, gitgutter, conflict navigation
│   ├── languages.vim   markdown and filetype defaults
│   ├── buffers.vim     buffer commands
│   ├── utilities.vim   reindent, trim, clipboard, vimrc helpers
│   ├── files.vim       auto mkdir, large-file protection
│   ├── runner.vim      run current file
│   ├── quickfix.vim    quickfix and location-list helpers
│   ├── status.vim      :ChopsticksStatus
│   ├── cheatsheet.vim  SPC ? and :ChopsticksCheatSheet
│   ├── tutor.vim       :ChopsticksTutor
│   └── tools.vim       compatibility placeholder
├── install.sh
├── get.sh
└── scripts/
    ├── test.sh
    ├── test-common.sh
    ├── test-quick.sh
    └── test-vim.sh
```

## Load order

`env` and `plugins` must load first. After that, modules are intentionally
small and mostly independent.

```vim
call s:load('env')
call s:load('plugins')
call s:load('core')
call s:load('ui')
call s:load('editing')
call s:load('navigation')
call s:load('lsp')
call s:load('lint')
call s:load('git')
call s:load('languages')
call s:load('buffers')
call s:load('utilities')
call s:load('files')
call s:load('runner')
call s:load('quickfix')
call s:load('status')
call s:load('cheatsheet')
call s:load('tutor')
call s:load('tools')
```

## Profiles and keymap gates

`modules/env.vim` normalizes:

```vim
g:chopsticks_profile       " minimal, engineer, full
g:chopsticks_keymap_style  " space, classic
g:chopsticks_space_keymaps " derived boolean
```

Modules branch on `g:chopsticks_space_keymaps` only where the public keymap
surface differs. Runtime behavior should stay shared wherever possible.

## Local extension

Project updates leave `${XDG_CONFIG_HOME:-~/.config}/chopsticks.vim` alone.
Put personal choices there instead of editing managed files.

For local experiments, add a new module and load it from `.vimrc`:

```vim
" modules/mine.vim
nnoremap <leader>xx :echo "hello"<CR>

" .vimrc
call s:load('mine')
```

## Test surface

Run:

```bash
scripts/test.sh quick
scripts/test.sh vim
git diff --check
```

`quick` covers shell syntax, shellcheck, markdownlint, installer profile modes,
and bootstrap dry-run safety. `vim` covers plugin registration, profile gates,
Space defaults, classic compatibility, cheat sheet, tutor, LSP maps, runner,
large-file protection, macOS system Vim compatibility, and startup budget.
