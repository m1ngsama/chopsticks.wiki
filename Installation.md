# Installation

## Prerequisites

| Tool | Version | Required | Purpose |
|------|---------|----------|---------|
| Vim | 8.0+ | **Yes** | Core editor |
| git | any | **Yes** | Clone repo, vim-fugitive |
| curl | any | **Yes** | vim-plug auto-install |
| Node.js | 14.14+ | Optional | Enables CoC LSP (full-featured) |
| Python 3 | any | Optional | pip tools (black, flake8, etc.) |
| Go | any | Optional | Go tools (gopls, goimports, staticcheck) |
| ripgrep (rg) | any | Optional | `:Rg` project-wide search |
| fzf | any | Optional | `Ctrl+p` fuzzy file search |
| ctags | any | Optional | `F8` tag browser |
| marksman | any | Optional | Markdown LSP |

---

## Automatic Install (recommended)

```bash
git clone https://github.com/m1ngsama/chopsticks.git ~/.vim
cd ~/.vim && ./install.sh
```

The installer performs these steps:

1. Preflight — verifies `vim` is on `$PATH`, detects OS and package managers
2. Version check — warns if Vim < 8.0
3. Backup — moves any existing `~/.vimrc` to `~/.vimrc.backup.<timestamp>`
4. Symlinks — creates `~/.vimrc -> ~/.vim/.vimrc` and `~/.vim/coc-settings.json`
5. vim-plug — downloads `~/.vim/autoload/plug.vim` if not present
6. Plugins — runs `:PlugInstall` (stdin-safe: uses `</dev/null`)
7. System tools — ripgrep, fzf, ctags, shellcheck, hadolint, marksman
8. npm tools — prettier, markdownlint-cli, stylelint, eslint, typescript
9. Python tools — black, isort, flake8, pylint, yamllint, sqlfluff
   (pip3 bootstrapped automatically if python3 present but pip3 absent)
10. Go tools — gopls, goimports, staticcheck
11. CoC extensions — coc-json, coc-tsserver, coc-pyright, coc-sh, coc-html,
    coc-css, coc-yaml, coc-go, coc-rust-analyzer, coc-sql

No root access required for most steps (package manager steps use sudo).

### Supported platforms

| Platform | Package manager |
|----------|----------------|
| macOS | Homebrew (brew) |
| Debian / Ubuntu | apt |
| Arch Linux | pacman |
| Fedora | dnf |

### Non-interactive mode

```bash
./install.sh --yes
```

Answers "yes" to all prompts. Useful for CI or server provisioning.

---

## Manual Install

```bash
# 1. Clone
git clone https://github.com/m1ngsama/chopsticks.git ~/.vim

# 2. Symlink vimrc
ln -sf ~/.vim/.vimrc ~/.vimrc

# 3. Symlink CoC settings (Markdown LSP config)
mkdir -p ~/.vim
ln -sf ~/.vim/coc-settings.json ~/.vim/coc-settings.json

# 4. Install vim-plug
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim

# 5. Install plugins
vim +PlugInstall +qall </dev/null
```

---

## LSP Backend Selection

The configuration detects which backend to activate at startup:

```
Vim 8.0.1453+ AND Node.js 14.14+  →  CoC    (full LSP + snippets)
Vim 8.0+ without Node.js           →  vim-lsp (pure VimScript LSP)
All configurations                  →  ALE    (async lint, always on)
```

See [[LSP-Setup]] for detailed configuration.

---

## Optional Tools

`install.sh` installs these automatically. To install manually:

```bash
# System tools
brew install ripgrep fzf universal-ctags shellcheck hadolint marksman  # macOS
sudo apt install ripgrep fzf universal-ctags shellcheck                # Debian/Ubuntu
sudo pacman -S ripgrep fzf ctags shellcheck hadolint marksman          # Arch

# Python linters/formatters
pip3 install black isort flake8 pylint yamllint sqlfluff

# JavaScript/TypeScript
npm install -g prettier eslint typescript markdownlint-cli stylelint

# Go tools
go install golang.org/x/tools/gopls@latest
go install golang.org/x/tools/cmd/goimports@latest
go install honnef.co/go/tools/cmd/staticcheck@latest
```

---

## Verify Installation

```bash
vim
```

The startup screen (vim-startify) should appear. Press `,` and wait 500ms to see
the keybinding guide. Run `:PlugStatus` to confirm all plugins are installed.

---

## Updating

```bash
cd ~/.vim && git pull       # pull config changes
vim +PlugUpdate +qall       # update plugins
```

---

## Uninstall

```bash
rm -rf ~/.vim ~/.vim/plugged
# Restore backup if you had one:
mv ~/.vimrc.backup.<timestamp> ~/.vimrc
```

---

← [[Home]] | [[Key-Mappings]] →
