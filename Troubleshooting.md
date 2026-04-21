# Troubleshooting

## Plugins not loading

```vim
:PlugInstall
:PlugUpdate
```

If a plugin fails to clone, check your network and try again. For persistent failures:

```bash
cd ~/.vim/plugged
rm -rf <plugin-name>
vim +PlugInstall
```

## LSP not starting

```vim
:LspInstallServer    " install for current filetype
:LspStatus           " check what's running
```

If a server installs but doesn't start, check the server's own dependencies. JS/TS servers need Node.js. Python's pylsp needs `pip install python-lsp-server`.

## Colors look wrong

Your terminal needs true color support. Add to your shell rc:

```bash
export COLORTERM=truecolor
```

If you're in tmux, also add:

```bash
set -g default-terminal "tmux-256color"
set -ga terminal-overrides ",*256col*:Tc"
```

## Ctrl+s freezes the terminal

Classic terminal flow control. Add to `~/.bashrc` or `~/.zshrc`:

```bash
stty -ixon
```

fish users: this is already disabled by default.

## ALE linters not found

ALE needs the linters on your PATH. Check:

```bash
which flake8 black prettier eslint staticcheck shellcheck
```

Install what's missing. The `install.sh` script offers to install common ones.

## Markdown preview doesn't open

Needs `open` (macOS) or `xdg-open` (Linux) working. Test:

```bash
open https://example.com      # macOS
xdg-open https://example.com  # Linux
```

## Completion popup is slow or missing

Check that asyncomplete is loaded:

```vim
:echo g:asyncomplete_auto_popup    " should be 1
```

And that a language server is running:

```vim
:LspStatus
```

## Everything is slow

Large file? Files over 10MB auto-disable syntax and linting. For smaller files:

```vim
:syntax off    " nuclear option
:ALEDisable    " just ALE
```

Check `updatetime` (should be 300):

```vim
:echo &updatetime
```

## TTY mode kicks in when it shouldn't

Check what Vim sees:

```vim
:echo $TERM
:echo &term
:echo g:is_tty
```

If `g:is_tty` is 1 but you have a real terminal, your `$TERM` is probably set to `screen` or similar. Fix it in your shell rc or tmux config.

## Want to reset everything

```bash
rm -rf ~/.vim/plugged ~/.vim/.undo
vim +PlugInstall +qa
```

This reinstalls all plugins and clears undo history. Your config is untouched.
