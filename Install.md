# Install

## Quick

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash
```

Choose a profile non-interactively:

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash -s -- --profile=minimal
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash -s -- --profile=engineer
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash -s -- --profile=full
```

Preview without changing files:

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash -s -- --dry-run --profile=full
```

## Manual

```bash
git clone https://github.com/m1ngsama/chopsticks.git ~/.vim
cd ~/.vim && ./install.sh --profile=engineer
```

Use `CHOPSTICKS_DEST=/absolute/path` before running `get.sh` to install
somewhere other than `~/.vim`.

## Profiles

Default profile: `engineer`.

| Profile | Use when |
|---------|----------|
| `minimal` | you want core navigation, editing, git, and Markdown with fewer plugins |
| `engineer` | default project-work setup: LSP, ALE, syntax extras |
| `full` | engineer plus heavier Markdown feedback |

Local choices live in `${XDG_CONFIG_HOME:-~/.config}/chopsticks.vim`:

```vim
let g:chopsticks_profile = 'engineer'
" let g:chopsticks_profile = 'minimal'
" let g:chopsticks_profile = 'full'
let g:chopsticks_keymap_style = 'space'
" let g:chopsticks_keymap_style = 'classic'
```

Switch profile later without reinstalling tools:

```bash
cd ~/.vim && ./install.sh --configure-only --profile=minimal
```

## What the installer does

1. Clones or updates the repo
2. Symlinks the managed `.vimrc`
3. Writes the local profile config
4. Installs vim-plug and Vim plugins
5. Offers common system tools: `ripgrep`, `fzf`, `ctags`, `shellcheck`,
   `marksman`, linters, and formatters

## Platforms

| OS | Package manager |
|----|-----------------|
| macOS | Homebrew |
| Debian / Ubuntu | apt |
| Arch | pacman |
| Fedora | dnf |

## Requirements

- Vim 8.1+
- git, curl
- No Node.js required for the core runtime or Vim LSP engine

Some language servers and formatters are npm packages, so JS/TS workflows still
need Node.js.

## First launch

Open Vim. Plugins install automatically on first launch. Wait 30-60 seconds,
then restart Vim.

Start with:

```vim
:ChopsticksTutor
SPC ?
:ChopsticksStatus
```
