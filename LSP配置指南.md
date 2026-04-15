# LSP 配置指南

chopsticks 使用 vim-lsp 作为唯一的 LSP 后端，纯 VimScript 实现，无需 Node.js。

---

## vim-lsp

纯 VimScript LSP 客户端，无外部运行时依赖。配合 asyncomplete.vim 提供异步补全。

### 安装语言服务器

打开目标语言的源文件，然后执行：

```vim
:LspInstallServer
```

`vim-lsp-settings` 自动检测文件类型并下载正确的服务器二进制。

检查状态：

```vim
:LspStatus
```

### 已配置的服务器

| 文件类型 | 服务器 |
|---------|--------|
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

### 按键映射

| 按键 | 功能 |
|------|------|
| `gd` | 跳转到定义 |
| `gy` | 跳转到类型定义 |
| `gi` | 跳转到实现 |
| `gr` | 查找所有引用 |
| `K` | 悬停显示文档 |
| `[g` | 上一个诊断 |
| `]g` | 下一个诊断 |
| `,rn` | 重命名符号 |
| `,ca` | 光标处代码动作 |
| `,f` | 格式化选区/当前行 |
| `,ws` | 工作区符号搜索 |
| `,o` | 文件大纲 |

### vim-lsp 说明

- Tab/Enter/Shift+Tab 补全操作
- 支持保存时自动格式化：Python, Go, Rust, TypeScript, JavaScript, Shell
- ALE fix-on-save 在 vim-lsp 模式下禁用（避免双重格式化）

---

## Markdown LSP（marksman）

Markdown LSP 通过 `coc-settings.json` 配置 marksman 语言服务器：

```json
{
  "languageserver": {
    "marksman": {
      "command": "marksman",
      "args": ["server"],
      "filetypes": ["markdown"],
      "rootPatterns": [".git", ".marksman.toml"]
    }
  }
}
```

此文件位于 `~/.vim/coc-settings.json`（仓库克隆到 `~/.vim` 后已在正确位置）。

安装 `marksman` 二进制文件：

```bash
brew install marksman           # macOS
sudo pacman -S marksman         # Arch
./install.sh                    # 所有平台（自动处理）
```

---

## ALE（始终启用）

ALE 提供异步 Lint，与 vim-lsp 互补：

- 打开文件时和离开插入模式时检查
- 边栏标记：`X` = 错误，`!` = 警告
- 导航：`[e` / `]e`，查看详情：`,aD`
- fix-on-save 在 vim-lsp 模式下禁用（避免双重格式化）

---

← [[快捷键映射]] | [[语言支持]] →
