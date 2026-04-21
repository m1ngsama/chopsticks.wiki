# LSP

chopsticks uses [vim-lsp](https://github.com/prabirshrestha/vim-lsp) — pure VimScript, no Node.js runtime. Language servers are managed by [vim-lsp-settings](https://github.com/mattn/vim-lsp-settings).

## Install a server

Open a file of the target language, then:

```vim
:LspInstallServer
```

It auto-detects the filetype and installs the right server. Check status:

```vim
:LspStatus
```

## Configured servers

| Language | Server | Needs Node.js? |
|----------|--------|:--------------:|
| Python | pylsp | no |
| Go | gopls | no |
| Rust | rust-analyzer | no |
| C / C++ | clangd | no |
| Shell | bash-language-server | yes |
| JS / TS | typescript-language-server | yes |
| HTML | vscode-html-language-server | yes |
| CSS / SCSS | vscode-css-language-server | yes |
| JSON | vscode-json-language-server | yes |
| YAML | yaml-language-server | yes |
| Markdown | marksman | no |
| SQL | sqls | no |

The LSP engine itself (vim-lsp) needs zero Node.js. Some *language servers* are npm packages — those are the ones marked "yes" above.

## Completion

[asyncomplete.vim](https://github.com/prabirshrestha/asyncomplete.vim) provides the popup. Config:

- `Tab` / `Shift+Tab` — cycle items
- `Enter` — confirm selection
- Popup appears automatically (50ms delay)
- Max 15 items visible

## Diagnostics

vim-lsp and ALE coexist without overlap (`g:ale_disable_lsp = 1`).

| Source | Signs | Navigation |
|--------|-------|-----------|
| vim-lsp | `X` error, `!` warning, `i` info, `>` hint | `[g` / `]g` |
| ALE | `X` error, `!` warning | `[e` / `]e` |

ALE handles linting + format-on-save. vim-lsp handles everything else (completion, go-to-def, hover, rename, code actions).

## ALE fixers

| Language | Linters | Fixers |
|----------|---------|--------|
| Python | flake8, pylint | black, isort |
| JS / TS | eslint | prettier, eslint |
| Go | staticcheck | goimports |
| Rust | cargo | rustfmt |
| C | cc | clang-format |
| Shell | shellcheck | — |
| CSS / SCSS | stylelint | prettier |
| Markdown | markdownlint | prettier |
| YAML | yamllint | prettier |
| SQL | sqlfluff | sqlfluff |
| Dockerfile | hadolint | — |

Format-on-save is on by default. Disable per-project:

```vim
" .vimrc in project root
let g:ale_fix_on_save = 0
```

## TTY mode

Over SSH or in a console, diagnostics degrade gracefully:
- Virtual text disabled
- Document highlights disabled
- Signs still work
- Echo-on-cursor still works
