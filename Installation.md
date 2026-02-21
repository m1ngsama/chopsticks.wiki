# Installation

## Prerequisites

| Tool | Version | Required | Purpose |
|------|---------|----------|---------|
| Vim | 8.0+ | **Yes** | Core editor |
| git | any | **Yes** | Clone repo, vim-fugitive |
| curl | any | **Yes** | vim-plug auto-install |
| Node.js | 14.14+ | Optional | Enables CoC LSP (full-featured) |
| ripgrep (rg) | any | Optional | `:Rg` project-wide search |
| fzf | any | Optional | `Ctrl+p` fuzzy file search |
| ctags | any | Optional | `F8` tag browser |

---

## Automatic Install (recommended)

```bash
git clone https://github.com/m1ngsama/chopsticks.git ~/.vim
cd ~/.vim && ./install.sh
```

The installer performs these steps in order:

1. **Preflight checks** — verifies `vim` is on `$PATH` and `.vimrc` exists in the cloned directory
2. **Version check** — warns if Vim < 8.0 (some features require 8.0+)
3. **Node.js detection** — decides whether CoC or vim-lsp will be used
4. **Backup** — moves any existing `~/.vimrc` to `~/.vimrc.backup.<timestamp>`
5. **Symlink** — creates `~/.vimrc -> ~/.vim/.vimrc`
6. **vim-plug** — downloads `~/.vim/autoload/plug.vim` if not present
7. **Plugins** — runs `:PlugInstall` headlessly
8. **CoC servers** (interactive) — if Node.js is available, asks whether to install common language server extensions

No root access is required.

---

## Manual Install

```bash
# 1. Clone
git clone https://github.com/m1ngsama/chopsticks.git ~/.vim

# 2. Symlink
ln -sf ~/.vim/.vimrc ~/.vimrc

# 3. Install vim-plug
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim

# 4. Install plugins
vim +PlugInstall +qall
```

---

## LSP Selection

The configuration detects which backend to activate at startup:

```
Vim 8.0.1453+ AND Node.js 14.14+  →  CoC    (full LSP + snippets)
Vim 8.0+ without Node.js           →  vim-lsp (pure VimScript LSP)
All configurations                  →  ALE    (async lint, always on)
```

### With Node.js — CoC

After installation, open Vim and install language server extensions for your languages:

```vim
:CocInstall coc-pyright       " Python
:CocInstall coc-tsserver      " JavaScript / TypeScript
:CocInstall coc-go            " Go
:CocInstall coc-rust-analyzer " Rust
:CocInstall coc-json coc-yaml " JSON, YAML
:CocInstall coc-html coc-css  " HTML, CSS
:CocInstall coc-sh            " Shell
```

Or install common ones all at once (the installer can do this for you):

```vim
:CocInstall coc-json coc-tsserver coc-pyright coc-sh coc-html coc-css coc-yaml
```

### Without Node.js — vim-lsp

Open a source file and run:

```vim
:LspInstallServer
```

`vim-lsp-settings` detects the filetype and installs the correct language server binary automatically. Supported: `pylsp`, `pyright-langserver`, `gopls`, `rust-analyzer`, `typescript-language-server`, `bash-language-server`, and all others in the vim-lsp-settings registry.

Check status:

```vim
:LspStatus
```

---

## Optional Tools

Install these separately for the best experience:

```bash
# ripgrep — project-wide search (,rg)
# Ubuntu/Debian
sudo apt install ripgrep
# macOS
brew install ripgrep

# fzf — fuzzy file finder (Ctrl+p)
# Ubuntu/Debian
sudo apt install fzf
# macOS
brew install fzf

# ctags — tag browser (F8)
# Ubuntu/Debian
sudo apt install universal-ctags
# macOS
brew install universal-ctags

# Language linters / formatters
pip install black flake8 pylint isort        # Python
npm install -g prettier eslint typescript    # JavaScript/TypeScript
go install golang.org/x/tools/gopls@latest  # Go
sudo apt install shellcheck                  # Shell
```

---

## Verify Installation

```bash
vim
```

The startup screen (vim-startify) should appear. Press `,` and wait 500ms to see the keybinding guide.

Run `:PlugStatus` to confirm all plugins are installed.

---

## Updating

```bash
# Update plugin list
vim +PlugUpdate +qall

# Pull config changes
cd ~/.vim && git pull
```

---

## Uninstall

```bash
# Remove plugins and config directory
rm -rf ~/.vim ~/.vim/plugged

# Restore backup if you had one
mv ~/.vimrc.backup.<timestamp> ~/.vimrc
```

---

← [[Home]] | [[Key-Mappings]] →
