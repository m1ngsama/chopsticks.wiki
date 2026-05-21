# Architecture

## Layout

```text
~/.vim/
├── .vimrc              thin loader
├── modules/
│   ├── env.vim         TTY detection, truecolor, built-in plugin skips
│   ├── plugins.vim     vim-plug and plugin declarations
│   ├── core.vim        settings, leader, keymaps, performance
│   ├── ui.vim          colorscheme, statusline, startify
│   ├── editing.vim     EasyMotion, yank highlight, blank lines
│   ├── navigation.vim  fzf, netrw sidebar, windows, terminal
│   ├── lsp.vim         vim-lsp and asyncomplete
│   ├── lint.vim        ALE and format-on-save
│   ├── git.vim         fugitive, gitgutter, conflict navigation
│   ├── languages.vim   vim-go, markdown, filetype settings
│   ├── buffers.vim     buffer commands
│   ├── utilities.vim   reindent, trim, clipboard, vimrc helpers
│   ├── files.vim       auto mkdir and large-file protection
│   ├── runner.vim      run current file
│   ├── quickfix.vim    quickfix and location-list helpers
│   ├── status.vim      :ChopsticksStatus
│   ├── cheatsheet.vim  SPC ? and :ChopsticksCheatSheet
│   ├── tutor.vim       :ChopsticksTutor
│   └── tools.vim       compatibility placeholder
├── install.sh
└── get.sh
```

## Load order

`.vimrc` loads modules in a fixed order:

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

`env` and `plugins` must load first. The remaining modules are split by
ownership so keymaps, diagnostics, onboarding, and tests can evolve safely.

## Local config

User choices live outside the managed repo:

```text
${XDG_CONFIG_HOME:-~/.config}/chopsticks.vim
```

That file is sourced before modules load, so it can set profile, keymap style,
and feature flags:

```vim
let g:chopsticks_profile = 'engineer'
let g:chopsticks_keymap_style = 'space'
let g:chopsticks_enable_auto_pairs = 1
```

## Project-local config

Project-local `.vimrc` / `.exrc` is opt-in:

```vim
let g:chopsticks_enable_exrc = 1
```

When enabled, Vim uses `set exrc` and `set secure`.

## TTY behavior

When Vim is running in a console, slow SSH session, or limited terminal,
chopsticks degrades instead of breaking:

- no FZF preview window
- simpler statusline
- smaller syntax column limit
- more conservative key timeout for terminal escape sequences
- large-file protection activates earlier

## Test split

`scripts/test.sh` dispatches to:

```bash
scripts/test.sh quick   # shell, docs, installer, bootstrap
scripts/test.sh vim     # Vim smoke tests with plugins installed
scripts/test.sh all
```
