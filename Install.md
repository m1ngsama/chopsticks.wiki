# Install

## Quick

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash
```

Non-interactive (CI, scripts):

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash -s -- --yes
```

## Manual

```bash
git clone https://github.com/m1ngsama/chopsticks.git ~/.vim
cd ~/.vim && ./install.sh
```

## What the installer does

1. Clones repo to `~/.vim`
2. Symlinks `~/.vim/.vimrc` → `~/.vimrc`
3. Installs vim-plug + all plugins
4. Offers to install system tools: `ripgrep`, `fzf`, `ctags`, `shellcheck`, `marksman`
5. Offers language formatters/linters: `black`, `isort`, `prettier`, `eslint`, `staticcheck`

## Platforms

| OS | Package manager |
|----|----------------|
| macOS | Homebrew |
| Debian / Ubuntu | apt |
| Arch | pacman |
| Fedora | dnf |

## Requirements

- Vim 8.0+ (8.2+ recommended for popup windows)
- git, curl
- No Node.js required for the core config or LSP engine

## First launch

Open vim. Plugins install automatically (30-60 seconds). Restart vim when done.

Run `:ChopsticksLearn` for the interactive tutorial, or `,?` for the cheat sheet.
