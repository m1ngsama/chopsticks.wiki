# Troubleshooting

## Start inside Vim

```vim
SPC ?
:ChopsticksTutor
:ChopsticksStatus
```

`SPC ?` shows the active keymap. `:ChopsticksStatus` shows missing tools, LSP
servers, linters, and formatters.

## Plugins not loading

```vim
:PlugInstall
:PlugUpdate
```

If a plugin fails to clone, check the network and retry. For a persistent bad
clone:

```bash
cd ~/.vim/plugged
rm -rf <plugin-name>
vim +PlugInstall
```

## LSP not starting

```vim
:LspInstallServer
:LspStatus
:ChopsticksStatus
```

Open a file of that language before running `:LspInstallServer`.

## Colors look wrong

Your terminal needs true color support:

```bash
export COLORTERM=truecolor
```

In tmux:

```bash
set -g default-terminal "tmux-256color"
set -ga terminal-overrides ",*256col*:Tc"
```

## Optional Ctrl-S freezes the terminal

Classic terminal flow control. Add this to your shell rc:

```bash
stty -ixon
```

`Ctrl-S` save is opt-in:

```vim
let g:chopsticks_enable_ctrl_s_save = 1
```

## Markdown is too quiet

Markdown intentionally opens without spell noise, conceal, realtime lint, or
Marksman LSP by default. Opt into heavier Markdown feedback:

```vim
let g:chopsticks_markdown_lint = 1
let g:chopsticks_markdown_format_on_save = 1
let g:chopsticks_markdown_lsp = 1
let g:chopsticks_markdown_spell = 1
let g:chopsticks_markdown_conceal = 1
```

## Everything is slow

Large files automatically disable expensive features. Check:

```vim
:ChopsticksStatus
:syntax off
:ALEDisable
```

## Wrong keymap style

Default is Space leader:

```vim
let g:chopsticks_keymap_style = 'space'
```

Legacy comma layout:

```vim
let g:chopsticks_keymap_style = 'classic'
```

Put this in `${XDG_CONFIG_HOME:-~/.config}/chopsticks.vim`, then restart Vim or
run `SPC fV` to reload.

## Reset plugins

```bash
rm -rf ~/.vim/plugged ~/.vim/.undo
vim +PlugInstall +qa
```

Your local `${XDG_CONFIG_HOME:-~/.config}/chopsticks.vim` is not removed.
