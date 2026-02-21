# LSP 配置指南

chopsticks 使用分级 LSP 后端系统。根据运行环境在启动时自动选择正确的后端，**无需手动配置**。

---

## 后端选择逻辑

```
条件                                  后端
────────────────────────────────────────────────────────────
Vim 8.0.1453+ 且有 Node.js 14.14+  →  CoC（coc.nvim）
Vim 8.0+，无 Node.js               →  vim-lsp
所有配置                            →  ALE（始终启用）
```

`.vimrc` 中在 `plug#end()` 之后设置的运行时标志：

```vim
let g:use_coc    = (has('nvim') || has('patch-8.0.1453')) && executable('node') && exists('g:plugs["coc.nvim"]')
let g:use_vimlsp = !g:use_coc && has('patch-8.0.0') && exists('g:plugs["vim-lsp"]')
```

两个后端提供**相同的快捷键映射**：`gd`、`gy`、`gi`、`gr`、`K`、`[g`、`]g`、`,rn`、`,ca`、`,f`、`,ws`、`,o`、`,cD`。

---

## 后端一：CoC（coc.nvim）

需要 **Vim 8.0.1453+** 和 **Node.js 14.14+**。

### 安装 CoC 语言服务器

在 Vim 内执行：

```vim
:CocInstall coc-pyright          " Python（Pyright）
:CocInstall coc-tsserver         " JavaScript / TypeScript
:CocInstall coc-go               " Go
:CocInstall coc-rust-analyzer    " Rust
:CocInstall coc-json             " JSON
:CocInstall coc-yaml             " YAML
:CocInstall coc-html coc-css     " HTML、CSS
:CocInstall coc-sh               " Shell / Bash
```

### CoC 专属快捷键

| 快捷键 | 操作 |
|--------|------|
| `,ad` | 在浮窗中显示诊断 |
| `,cA` | 整个文件的代码操作 |
| `,qf` | 快速修复当前行 |
| `,cl` | 执行 code lens |
| `,cc` | CoC 命令列表 |
| `,cr` | 恢复上次 CoC 列表 |
| `Ctrl+Space` | 手动触发补全 |
| `Ctrl+f` / `Ctrl+b` | 滚动浮窗（需要 Vim 8.2.0750+） |

### CoC 配置文件

CoC 读取 `~/.vim/coc-settings.json`，在 Vim 中编辑：

```vim
:CocConfig
```

配置示例：

```json
{
  "suggest.maxCompleteItemCount": 20,
  "diagnostic.errorSign": "X",
  "diagnostic.warningSign": "!",
  "python.pythonPath": "/usr/bin/python3"
}
```

### CoC 状态栏集成

CoC 自动与 vim-airline 集成。当前函数名和错误计数通过以下配置显示在状态栏：

```vim
set statusline^=%{coc#status()}%{get(b:,'coc_current_function','')}
```

### 符号高亮

在 CoC 模式下，光标停留 `updatetime`（300ms）后，光标处符号及其所有引用会被高亮。

---

## 后端二：vim-lsp

在无 Node.js 时使用。纯 VimScript 实现——除了语言服务器二进制文件本身外，不需要任何外部运行时。

### 安装语言服务器

打开目标语言的文件后执行：

```vim
:LspInstallServer
```

`vim-lsp-settings` 自动检测文件类型并下载对应的二进制文件，默认安装到 `~/.local/share/vim-lsp-settings/servers/`。

已配置的语言服务器映射：

| 文件类型 | 服务器 |
|----------|--------|
| Python | `pylsp`、`pyright-langserver` |
| Go | `gopls` |
| Rust | `rust-analyzer` |
| TypeScript | `typescript-language-server` |
| JavaScript | `typescript-language-server` |
| Shell | `bash-language-server` |

### 检查服务器状态

```vim
:LspStatus      " 显示正在运行的服务器及其状态
```

### vim-lsp 符号列

```
X   错误
!   警告
i   信息
>   提示
```

### 保存时自动格式化（vim-lsp）

当 vim-lsp 激活时，以下文件类型会在保存时（`BufWritePre`）执行 `LspDocumentFormatSync`：`python`、`go`、`rust`、`typescript`、`javascript`、`sh`。

**注意：** vim-lsp 激活时，ALE 的 `fix_on_save` 自动禁用（`g:ale_fix_on_save = !g:use_vimlsp`），防止双重格式化。

### asyncomplete 设置

```vim
set completeopt=menuone,noinsert,noselect
let g:asyncomplete_auto_popup = 1
let g:asyncomplete_popup_delay = 200   " 弹出前等待的毫秒数
```

---

## ALE（始终启用）

无论选择哪个 LSP 后端，ALE 始终处理 Lint。

### 已配置 Linter

| 语言 | Linter |
|------|--------|
| Python | `flake8`、`pylint` |
| JavaScript | `eslint` |
| TypeScript | `eslint`、`tsserver` |
| Go | `gopls`、`golint` |
| Rust | `cargo` |
| Shell | `shellcheck` |
| YAML | `yamllint` |
| Dockerfile | `hadolint` |

### 已配置 Fixer（自动格式化）

| 语言 | Fixer |
|------|-------|
| 所有 | `remove_trailing_lines`、`trim_whitespace` |
| Python | `black`、`isort` |
| JavaScript | `prettier`、`eslint` |
| TypeScript | `prettier`、`eslint` |
| Go | `gofmt`、`goimports` |
| Rust | `rustfmt` |
| JSON | `prettier` |
| YAML | `prettier` |
| HTML | `prettier` |
| CSS | `prettier` |
| Markdown | `prettier` |

### ALE 行为

- 保存和打开文件时 Lint（非实时）
- 符号使用 ASCII：`X` 错误，`!` 警告
- `fix_on_save` 默认启用，vim-lsp 激活时自动关闭

---

## 补全弹窗

两个后端均使用 `pumheight=15`，将补全弹窗最多显示 15 项。

| 快捷键 | 操作 |
|--------|------|
| `Tab` | 下一项 |
| `Shift+Tab` | 上一项 |
| `Enter` | 确认选择 |

---

← [[快捷键映射]] | [[语言支持]] →
