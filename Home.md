# chopsticks — Vim Configuration

A native Vim configuration engineered for full-stack development workflows.
Vim 8.0+ · vim-lsp (no Node.js) · TTY-aware · Zero icon fonts · 14 languages.

```bash
git clone https://github.com/m1ngsama/chopsticks.git ~/.vim
cd ~/.vim && ./install.sh
```

**Version: v1.0.0**

---

## Documentation (English)

| Page | Description |
|------|-------------|
| [[Installation]] | Full install walkthrough, all platforms, manual steps |
| [[Key-Mappings]] | Every keybinding, organized by category |
| [[LSP-Setup]] | vim-lsp (pure VimScript, no Node.js) and ALE configuration |
| [[Language-Support]] | Per-language formatters, linters, and indent rules |
| [[Configuration-Reference]] | Design principles, runtime flags, plugin list |
| [[Troubleshooting]] | Common issues and fixes |

---

## Quick Reference

```
Leader key: , (comma)
Press ,? → cheat sheet

Top 10 keys:
  ,e              File browser (netrw)
  Ctrl+p          Fuzzy file search (git-aware)
  gd              Go to definition
  K               Show docs
  [g / ]g         Prev/next diagnostic
  ,rn             Rename symbol
  ,gs             Git status
  ,rg             Search project (ripgrep)
  ,w / ,q         Save / Quit
  ,?              Show all shortcuts
```

---

*v1.0.0 · MIT License · [Source](https://github.com/m1ngsama/chopsticks) · [Releases](https://github.com/m1ngsama/chopsticks/releases)*
