# Troubleshooting

## I do not know the keys

Inside Vim:

```vim
SPC ?
:ChopsticksTutor
```

The cheat sheet follows the active profile and keymap style.

## I want the old comma layout

Add this to `${XDG_CONFIG_HOME:-~/.config}/chopsticks.vim`:

```vim
let g:chopsticks_keymap_style = 'classic'
```

## Plugins are missing

```vim
:PlugInstall
:PlugUpdate
```

If a plugin directory is corrupt:

```bash
rm -rf ~/.vim/plugged/<plugin-name>
vim +PlugInstall
```

## LSP is not starting

Open a source file and run:

```vim
:LspInstallServer
:LspStatus
:ChopsticksStatus
```

Some language servers need external runtimes. JS/TS, HTML, CSS, JSON, YAML, and
Shell servers are usually npm packages. Python, Go, Rust, C/C++, Markdown, and
SQL can avoid Node.js.

## Formatting is too noisy

Disable ALE format-on-save globally:

```vim
let g:ale_fix_on_save = 0
```

Or toggle it in the Space layout:

```vim
SPC uf
```

Markdown is quiet by default. Enable heavier Markdown tooling only when needed:

```vim
let g:chopsticks_markdown_lint = 1
let g:chopsticks_markdown_format_on_save = 1
let g:chopsticks_markdown_lsp = 1
let g:chopsticks_markdown_spell = 1
let g:chopsticks_markdown_conceal = 1
```

## macOS system Vim reports diff option errors

Upgrade to the latest release. v3 appends optional `diffopt` enhancements
defensively, so macOS `/usr/bin/vim` builds that reject individual diff options
still start cleanly.

## Ctrl+s freezes the terminal

`Ctrl+s` is optional and disabled by default. If you enable it and your terminal
freezes, add this to your shell rc:

```bash
stty -ixon
```

## Installer cannot use sudo on Linux

In non-interactive mode, system package installation is skipped if sudo needs a
password. Already-installed tools are still detected. Missing tools can be
installed manually, then rerun:

```bash
cd ~/.vim
./install.sh --profile=engineer
```

## Everything is slow

Run:

```vim
:ChopsticksStatus
```

Large files disable expensive features automatically. For manual debugging:

```vim
:syntax off
:ALEDisable
```

## Reset plugins

```bash
rm -rf ~/.vim/plugged
vim +PlugInstall +qa
```

Your local config in `${XDG_CONFIG_HOME:-~/.config}/chopsticks.vim` is not
removed by this.
