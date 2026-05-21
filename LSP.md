# LSP

chopsticks uses [vim-lsp](https://github.com/prabirshrestha/vim-lsp) and
[vim-lsp-settings](https://github.com/mattn/vim-lsp-settings). The Vim LSP
client is pure VimScript and does not require Node.js.

## Install a server

Open a file of the target language:

```vim
:LspInstallServer
```

Check status:

```vim
:LspStatus
:ChopsticksStatus
```

## Main code keys

| Key | Action |
|-----|--------|
| `gd` | definition |
| `gr` | references |
| `gI` | implementation |
| `gy` | type definition |
| `K` | hover docs |
| `[d` / `]d` | LSP diagnostics |
| `SPC ca` | code action |
| `SPC cr` | rename |
| `SPC cf` | format |
| `SPC ci` | LSP status |
| `SPC co` | outline |
| `SPC cS` | workspace symbols |

Classic layout equivalents include `,dd`, `,dr`, `,dk`, `,rn`, `,ca`, `,f`,
`,o`, and `,cr`.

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
| JSON | vscode-json-language-server | yes |
| YAML | yaml-language-server | yes |
| Markdown | marksman | no |
| SQL | sqls | no |

Some language servers are npm packages. The core Vim config itself is still
Node-free.

## Completion

`asyncomplete.vim` provides completion. Completion keymaps are optional:

```vim
let g:chopsticks_enable_completion_keymaps = 1
```

When enabled:

- `Tab` / `Shift+Tab` cycle candidates
- `Enter` confirms a selection

## Diagnostics and formatting

vim-lsp and ALE coexist without overlap: ALE LSP integration is disabled, so
vim-lsp handles language intelligence while ALE handles linting and formatting.

| Source | Navigation |
|--------|------------|
| vim-lsp | `[d` / `]d` |
| ALE | `[e` / `]e` |

Format-on-save is controlled by:

```vim
SPC uf
```

Or in config:

```vim
let g:ale_fix_on_save = 0
```
