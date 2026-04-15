# LSP Setup

chopsticks uses **vim-lsp** as its LSP backend — a pure VimScript client that
requires no Node.js or external runtime. ALE provides async linting alongside it.

---

## vim-lsp

### Install Language Servers

Open a source file of the target language, then:

```vim
:LspInstallServer
```

`vim-lsp-settings` detects the filetype and downloads the correct server binary.

Check status:

```vim
:LspStatus
```

### Configured Servers

| Filetype | Server |
|----------|--------|
| Python | pylsp, pyright-langserver |
| Go | gopls |
| Rust | rust-analyzer |
| TypeScript/JavaScript | typescript-language-server |
| Shell | bash-language-server |
| HTML | vscode-html-language-server |
| CSS/SCSS | vscode-css-language-server |
| JSON | vscode-json-language-server |
| YAML | yaml-language-server |
| Markdown | marksman |
| SQL | sqls |

### Key Mappings

All LSP mappings are configured in the `lsp_install` augroup when a language
server attaches to a buffer:

| Key | Action |
|-----|--------|
| `gd` | Go to definition |
| `gy` | Go to type definition |
| `gi` | Go to implementation |
| `gr` | Show all references |
| `K` | Hover documentation |
| `[g` | Previous diagnostic |
| `]g` | Next diagnostic |
| `,rn` | Rename symbol |
| `,f` | Format selection (visual) or format (normal) |
| `,ca` | Code action at cursor |
| `,o` | File outline |
| `,ws` | Workspace symbols |
| `,cD` | Diagnostics list |

### Completion

Completion is provided by **asyncomplete.vim** + **asyncomplete-lsp.vim**:

- `Tab` — next completion item
- `Shift+Tab` — previous completion item
- `Enter` — confirm completion

### vim-lsp Notes

- Format-on-save active for: Python, Go, Rust, TypeScript, JavaScript, Shell
- ALE fix-on-save disabled when vim-lsp is active (avoids double-format)

---

## Markdown LSP (marksman)

Markdown LSP requires the `marksman` binary installed on your system:

```bash
marksman --version    # check if installed

# Install:
brew install marksman                 # macOS
sudo pacman -S marksman               # Arch
./install.sh                          # all platforms (automatic)
```

The `coc-settings.json` file in the repo configures marksman as a language server.
When the repo is cloned to `~/.vim`, this file is already in place.

---

## ALE (always active)

ALE provides async linting regardless of vim-lsp status.

- Lints on file open and on leaving insert mode
- Signs: `X` = error, `!` = warning
- Navigate: `[e` / `]e`, detail: `,aD`
- Fix-on-save: disabled when vim-lsp is active (avoids double-format)

---

<- [[Key-Mappings]] | [[Language-Support]] ->
