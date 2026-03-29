# LSP 配置指南

chopsticks 使用分层 LSP 后端系统，启动时根据环境自动选择，无需手动配置。

---

## 后端选择逻辑

```
条件                                      后端
-----------------------------------------------------------
Vim 8.0.1453+ 且 Node.js 14.14+  →  CoC（coc.nvim）
Vim 8.0+（无 Node.js）           →  vim-lsp
所有配置                          →  ALE（始终启用）
```

两种后端使用**相同的按键映射**：`gd`, `gy`, `gi`, `gr`, `K`, `[g`, `]g`,
`,rn`, `,ca`, `,f`, `,ws`, `,o`, `,cD`。

---

## 后端一：CoC（coc.nvim）

需要 **Vim 8.0.1453+** 和 **Node.js 14.14+**。

### 安装 CoC 扩展

在 Vim 内执行（或由 `install.sh` 自动安装）：

```vim
:CocInstall coc-pyright          " Python（Pyright）
:CocInstall coc-tsserver         " JavaScript / TypeScript
:CocInstall coc-go               " Go
:CocInstall coc-rust-analyzer    " Rust
:CocInstall coc-json             " JSON
:CocInstall coc-yaml             " YAML
:CocInstall coc-html coc-css     " HTML、CSS
:CocInstall coc-sh               " Shell / Bash
:CocInstall coc-sql              " SQL
```

### Markdown LSP（marksman）

Markdown LSP 通过 `coc-settings.json` 配置原生语言服务器（`coc-marksman` 这个 npm 包并不存在）：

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

此文件位于 `~/.vim/coc-settings.json`（由 `install.sh` 自动创建符号链接）。

安装 `marksman` 二进制文件：

```bash
brew install marksman           # macOS
sudo pacman -S marksman         # Arch
./install.sh                    # 所有平台（自动处理）
```

---

## 后端二：vim-lsp

当 Node.js 不可用时自动启用。纯 VimScript 实现，无外部运行时依赖。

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

---

## ALE（始终启用）

无论使用哪种 LSP 后端，ALE 都会提供异步 Lint：

- 打开文件时和离开插入模式时检查
- 边栏标记：`X` = 错误，`!` = 警告
- 导航：`[e` / `]e`，查看详情：`,aD`
- 使用 CoC 时启用保存时自动修复；使用 vim-lsp 时禁用（避免双重格式化）

---

← [[快捷键映射]] | [[语言支持]] →
