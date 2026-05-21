# LSP

chopsticks uses `vim-lsp`, `vim-lsp-settings`, `asyncomplete.vim`, and
`asyncomplete-lsp.vim`. The core LSP engine is pure VimScript and does not
require Node.js.

## Install a server

Open a file of the target language:

```vim
:LspInstallServer
:LspStatus
:ChopsticksStatus
```

Language servers are installed on demand by `vim-lsp-settings`.

## Default Space keys

| Key | Action |
| --- | ------ |
| `gd` | definition |
| `gr` | references |
| `gI` | implementation |
| `gy` | type definition |
| `K` | hover docs |
| `[d` / `]d` | previous / next LSP diagnostic |
| `SPC ca` | code action |
| `SPC cr` | rename |
| `SPC cf` | format |
| `SPC ci` | LSP status |
| `SPC co` | document symbols |
| `SPC cS` | workspace symbols |

Classic layout keeps the legacy comma LSP maps: `,dd`, `,dt`, `,di`, `,dr`,
`,dk`, `,dp`, `,dn`, `,rn`, `,ca`, `,f`, `,o`, and `,ws`.

## Servers

| Language | Server | Node needed |
| -------- | ------ | ----------- |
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

## Completion

Completion is automatic. Optional insert-mode completion keymaps can be enabled:

```vim
let g:chopsticks_enable_completion_keymaps = 1
```

Then:

- `Tab` / `Shift-Tab`: cycle items
- `Enter`: confirm selection

## ALE and LSP

ALE handles linting and formatting. vim-lsp handles definitions, references,
hover, rename, actions, symbols, and completion. `g:ale_disable_lsp = 1`
prevents duplicate diagnostics.

Space diagnostics:

- LSP: `[d` / `]d`
- ALE: `[e` / `]e`
- ALE detail: `SPC xd`
- Format-on-save toggle: `SPC uf`

Markdown is intentionally quiet by default. Marksman, markdownlint, spell,
conceal, and realtime preview are opt-in through profile or local config.
