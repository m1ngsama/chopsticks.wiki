# Troubleshooting

---

## Plugins not installed

```vim
:PlugInstall
:PlugUpdate
:PlugStatus
```

---

## CoC not working

```bash
node --version   # must be >= 14.14
```

Check CoC log inside Vim:

```vim
:CocInfo
:CocOpenLog
```

---

## Markdown LSP not starting

`coc-marksman` does not exist on npm. Markdown LSP requires the `marksman` binary:

```bash
marksman --version    # check if installed

# Install:
brew install marksman                 # macOS
sudo pacman -S marksman               # Arch
./install.sh                          # all platforms (automatic)
```

Also verify `~/.vim/coc-settings.json` exists and is symlinked:

```bash
ls -la ~/.vim/coc-settings.json
```

If missing, run `install.sh` again or manually:

```bash
ln -sf ~/.vim/coc-settings.json ~/.vim/coc-settings.json
```

---

## vim-lsp server not starting

```vim
:LspInstallServer    " install server for current filetype
:LspStatus           " check server connection
```

---

## pip3 not found (Ubuntu)

`install.sh` bootstraps pip3 automatically if python3 is present. If it failed:

```bash
sudo apt install python3-pip
# or:
python3 -m ensurepip --upgrade
```

---

## staticcheck not found

```bash
go install honnef.co/go/tools/cmd/staticcheck@latest
# Ensure GOPATH/bin is in PATH:
export PATH="$PATH:$(go env GOPATH)/bin"
```

---

## golint errors

`golint` was archived in 2023. chopsticks uses `staticcheck` instead. Remove
any manual `golint` references from your `ale_linters` overrides.

---

## Vim hangs on startup (Arch / vim-go)

This was fixed in v1.0.0. Ensure you are on the latest version:

```bash
cd ~/.vim && git pull && vim +PlugUpdate +qall </dev/null
```

The fix: `g:go_gopls_enabled = 0` prevents vim-go from launching its own gopls
(which conflicted with coc-go). `:GoUpdateBinaries` post-install hook removed.

---

## Colors look wrong

```bash
export TERM=xterm-256color    # add to ~/.bashrc or ~/.zshrc
```

For true color:

```bash
export COLORTERM=truecolor
```

---

## ALE not finding linters

```bash
which flake8 black prettier eslint staticcheck   # confirm on PATH
```

If using a virtualenv, activate it before launching Vim, or set:

```vim
let g:ale_python_flake8_executable = '/path/to/venv/bin/flake8'
```

---

## Autocmds doubling after :source $MYVIMRC

All autocmds in chopsticks are wrapped in named augroups with `autocmd!`. If you
have custom autocmds outside augroups in a project `.vimrc`, wrap them:

```vim
augroup MyProjectConfig
    autocmd!
    autocmd FileType python setlocal textwidth=100
augroup END
```

---

## FZF not finding files in git repo

`Ctrl+p` uses `:GFiles` inside git repos (respects `.gitignore`). If files are
missing, check:

```bash
git ls-files    # see what git tracks
```

Use `:Files` (`,` then type `Files`) to search all files including untracked.

---

## Which-key popup not appearing

Ensure `vim-which-key` is installed:

```vim
:PlugStatus    " check if vim-which-key is listed
:PlugInstall   " install if missing
```

The popup appears after pressing `,` and waiting 500ms (`timeoutlen=500`).

---

← [[Configuration-Reference]] | [[Home]] →
