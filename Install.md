# Install

## Quick install

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash
```

Minimal profile:

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash -s -- --profile=minimal
```

Dry run:

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash -s -- --dry-run --profile=full
```

Manual install:

```bash
git clone https://github.com/m1ngsama/chopsticks.git ~/.vim
cd ~/.vim
./install.sh --profile=engineer
```

## Profiles

| Profile | Use |
| ------- | --- |
| `minimal` | Core navigation, editing, git, Markdown, no LSP/ALE/completion extras |
| `engineer` | Default: LSP, ALE, completion, syntax extras |
| `full` | Engineer plus heavier Markdown lint, spell, conceal, and feedback |

Switch profile without reinstalling plugins:

```bash
cd ~/.vim
./install.sh --configure-only --profile=minimal
```

## Local config

User preferences live in `${XDG_CONFIG_HOME:-~/.config}/chopsticks.vim`.
Project updates do not overwrite this file.

```vim
let g:chopsticks_profile = 'engineer'
let g:chopsticks_keymap_style = 'space'
let g:chopsticks_keymap_style = 'classic'
let g:chopsticks_enable_jk_escape = 1
let g:chopsticks_enable_ctrl_s_save = 1
let g:chopsticks_enable_auto_pairs = 1
let g:chopsticks_enable_terminal_keymaps = 1
let g:chopsticks_enable_exrc = 1
let g:chopsticks_enable_reindent_file = 1
```

## What the installer does

1. Detects OS, package manager, Vim, git, curl, Node, Python, and Go.
2. Symlinks the managed `.vimrc`.
3. Writes the selected local profile config.
4. Downloads vim-plug if needed.
5. Installs profile-appropriate Vim plugins.
6. Offers optional system tools and formatter/linter suites.
7. Prints the first in-Vim steps for the active layout.

## Platforms

| OS | Package manager path |
| -- | -------------------- |
| macOS | Homebrew |
| Debian / Ubuntu | apt |
| Arch | pacman |
| Fedora | dnf |

Vim 8.1+ is required. Vim 9.x is recommended. Node.js is not required for the
core runtime, but some language servers are npm packages.

## First launch

Open Vim and wait for plugins to finish installing if this is the first run.
Then restart Vim.

Inside Vim:

```vim
SPC ?              " active cheat sheet
:ChopsticksTutor   " guided practice
:ChopsticksStatus  " health check
```
