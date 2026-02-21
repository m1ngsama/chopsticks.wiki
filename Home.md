# chopsticks — Vim Configuration

A native Vim configuration engineered for production workflows.
Vim 8.0+ · Auto-fallback TTY support · Zero icon fonts · Tiered LSP.

```
git clone https://github.com/m1ngsama/chopsticks.git ~/.vim
cd ~/.vim && ./install.sh
```

---

## Documentation (English)

| Page | Description |
|------|-------------|
| [[Installation]] | Full install walkthrough, prerequisites, manual steps |
| [[Key-Mappings]] | Every keybinding, organized by category |
| [[LSP-Setup]] | CoC (Node.js) and vim-lsp (no Node.js) configuration |
| [[Language-Support]] | Per-language formatters, linters, and indent rules |
| [[Configuration-Reference]] | Design principles, runtime flags, plugin list |
| [[Troubleshooting]] | Common issues and fixes |

---

## 文档（中文）

| 页面 | 说明 |
|------|------|
| [[首页]] | 中文导航首页 |
| [[安装指南]] | 完整安装流程、前置条件、手动步骤 |
| [[快捷键映射]] | 所有快捷键，按类别整理 |
| [[LSP配置指南]] | CoC（需要 Node.js）和 vim-lsp（无需 Node.js）配置 |
| [[语言支持]] | 各语言的格式化、Lint 和缩进规则 |
| [[配置参考]] | 设计原则、运行时标志、插件列表 |
| [[问题排查]] | 常见问题与解决方案 |

---

## Quick Reference

```
Leader key: , (comma)

Press , and wait 500ms → interactive keybinding guide

Top 10 keys:
  Ctrl+n      File tree
  Ctrl+p      Fuzzy file search
  gd          Go to definition
  K           Show docs
  [g / ]g     Prev/next diagnostic
  ,rn         Rename symbol
  ,gs         Git status
  ,rg         Search project (ripgrep)
  ,w / ,q     Save / Quit
  ,           (pause) Show all shortcuts
```

---

*MIT License · [Source](https://github.com/m1ngsama/chopsticks)*
