# chopsticks

Vim config for people who ship code on any machine. Pure VimScript. No Node.js. Works over SSH.

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash
```

Then open vim. Plugins install automatically on first launch.

## What's in the box

29 plugins. 12 modules. One `~/.vimrc` that sources them all.

- **LSP** — go-to-definition, hover docs, rename, code actions. Pure VimScript (vim-lsp).
- **Lint + format on save** — ALE runs black, prettier, gofmt, rustfmt automatically.
- **Fuzzy everything** — files, buffers, grep, tags, marks, commands. All FZF.
- **Git** — status, diff, blame, push, pull. Conflict marker navigation.
- **Zen mode** — Goyo + Limelight. `,zen` and distractions disappear.
- **Run any file** — `,cr` detects the language and runs it.
- **TTY-aware** — degrades gracefully on SSH, console, slow links. Never breaks.

## 10 keys to know

```
,?              cheat sheet (every binding)
Ctrl+p          fuzzy find file
gd              go to definition
K               hover docs
,rg             ripgrep project
,gs             git status
,cr             run current file
,zen            zen mode
,w              save
jk              exit insert mode
```

## Pages

| Page | |
|------|-|
| [[Install]] | platforms, dependencies, manual steps |
| [[Keys]] | every keybinding, compact |
| [[LSP]] | language servers, completion, diagnostics |
| [[Architecture]] | modular layout, how to hack it |
| [[Troubleshooting]] | common problems, quick fixes |
