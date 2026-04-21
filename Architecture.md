# Architecture

## Layout

```
~/.vim/
├── .vimrc              thin loader — sources modules in order
├── modules/
│   ├── env.vim         g:is_tty, g:has_true_color
│   ├── plugins.vim     vim-plug bootstrap + 30 declarations
│   ├── core.vim        settings, leader, keymaps, performance
│   ├── ui.vim          colorscheme, statusline, startify, indentline
│   ├── editing.vim     easymotion, yank highlight, search auto-clear
│   ├── navigation.vim  fzf, netrw, window management, terminal
│   ├── lsp.vim         vim-lsp, asyncomplete, buffer keymaps
│   ├── lint.vim        ale linters, fixers, format-on-save
│   ├── git.vim         fugitive, gitgutter, conflict markers
│   ├── writing.vim     markdown, previm, goyo + limelight
│   ├── languages.vim   vim-go, per-filetype autocmds
│   └── tools.vim       cheat sheet, run file, helpers, tutorial
├── tutor/
│   └── chopsticks.tutor
├── plugged/            plugin installations (git-ignored)
├── install.sh
└── get.sh
```

## Load order matters

```vim
call s:load('env')         " must be first — sets g:is_tty, g:has_true_color
call s:load('plugins')     " must be second — plug#begin/end
call s:load('core')        " settings before plugin config
call s:load('ui')          " colorscheme after plugins loaded
" ... remaining modules in any order
```

`env` and `plugins` must load first. After that, order is flexible.

## How the loader works

```vim
let g:chopsticks_dir = fnamemodify(resolve(expand('<sfile>')), ':h')

function! s:load(mod) abort
    execute 'source ' . g:chopsticks_dir . '/modules/' . a:mod . '.vim'
endfunction
```

`g:chopsticks_dir` resolves symlinks, so it works whether vim loads `~/.vimrc` directly or through a symlink chain.

## Disable a module

Comment one line in `.vimrc`:

```vim
" call s:load('git')      " I don't use fugitive
```

## Add your own module

```vim
" modules/mine.vim
nnoremap <leader>xx :echo "hello"<CR>
```

```vim
" .vimrc — add at the end
call s:load('mine')
```

## Key globals

| Variable | Set in | Used by |
|----------|--------|---------|
| `g:is_tty` | env.vim | everywhere — controls TTY degradation |
| `g:has_true_color` | env.vim | ui.vim — termguicolors |
| `g:chopsticks_dir` | .vimrc | tools.vim — tutorial path |

## TTY detection

```vim
let g:is_tty = empty($TERM) || $TERM ==# 'dumb' || $TERM =~# 'linux'
           \ || $TERM =~# 'screen' || &term =~# 'builtin'
```

When `g:is_tty` is true:
- No termguicolors, no cursorline
- FZF preview windows disabled
- IndentLine plugin not loaded
- Simpler statusline (no color functions)
- Syntax column limit reduced (120 vs 200)
- Large files get syntax disabled at 500KB instead of 10MB

## Per-project config

Vim's `exrc` is enabled. Drop a `.vimrc` in your project root:

```vim
set shiftwidth=2
let g:ale_fix_on_save = 0
let g:ale_python_black_options = '--line-length=100'
```

## Plugin list (30)

| # | Plugin | Category |
|---|--------|----------|
| 1 | fzf | navigation |
| 2 | fzf.vim | navigation |
| 3 | vim-fugitive | git |
| 4 | vim-gitgutter | git |
| 5 | vim-surround | editing |
| 6 | vim-commentary | editing |
| 7 | vim-repeat | editing |
| 8 | vim-unimpaired | editing |
| 9 | vim-sleuth | editing |
| 10 | targets.vim | editing |
| 11 | auto-pairs | editing |
| 12 | vim-easymotion | editing |
| 13 | ale | lint |
| 14 | vim-lsp | lsp |
| 15 | vim-lsp-settings | lsp |
| 16 | asyncomplete.vim | lsp |
| 17 | asyncomplete-lsp.vim | lsp |
| 18 | vim-javascript | language |
| 19 | yats.vim | language |
| 20 | vim-markdown | language |
| 21 | vim-go | language |
| 22 | previm | writing |
| 23 | goyo.vim | writing |
| 24 | limelight.vim | writing |
| 25 | undotree | ui |
| 26 | vim-startify | ui |
| 27 | vim-solarized8 | ui |
| 28 | indentLine | ui (non-TTY) |
| 29 | vim-obsession | session |
| 30 | vim-tmux-navigator | session |
