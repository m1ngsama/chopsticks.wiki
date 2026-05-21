# Keys

Leader: `,` (comma). Press `,?` inside vim for the built-in cheat sheet.

## Files

| Key | Action |
|-----|--------|
| `Ctrl+p` | fuzzy find file (git-aware) |
| `,e` / `,E` | file browser / vertical split (netrw) |
| `,b` | search open buffers |
| `,rg` | ripgrep project |
| `,rG` | ripgrep word under cursor |
| `,fh` | recent files |
| `,fl` / `,fL` | lines in buffer / all buffers |
| `,fc` | commands |
| `,fm` | marks |
| `,f/` / `,f:` | search / command history |
| `,,` | switch to last file |
| `,h` / `,l` | prev / next buffer |
| `,bd` | close buffer (keep layout) |

## Code

| Key | Action |
|-----|--------|
| `gd` | definition |
| `gy` | type definition |
| `gi` | implementation |
| `gr` | references |
| `K` | hover docs |
| `[g` / `]g` | prev / next LSP diagnostic |
| `[e` / `]e` | prev / next ALE error |
| `,rn` | rename |
| `,ca` | code action |
| `,f` | format (buffer or visual selection) |
| `,o` | file outline |
| `,ws` | workspace symbols |
| `,cr` | run current file |
| `Tab` / `S-Tab` | cycle completions |
| `Enter` | confirm completion |

## Edit

| Key | Action |
|-----|--------|
| `s` + 2 chars | EasyMotion jump |
| `gc` / `gcc` | toggle comment (visual / line) |
| `cs"'` | change surrounding `"` → `'` |
| `ds(` | delete surrounding parens |
| `Alt+j` / `Alt+k` | move line down / up |
| `Y` | yank to end of line |
| `,y` / `,Y` | yank to system clipboard |
| `,F` | re-indent entire file |
| `,W` | strip trailing whitespace |
| `,*` | search/replace word under cursor |
| `//` | search visual selection |
| `gV` | reselect last paste |
| `,u` | undo tree |

## Git

| Key | Action |
|-----|--------|
| `,gs` | status (`s` to stage, `cc` to commit) |
| `,gd` | diff |
| `,gb` | blame |
| `,gc` | commit |
| `,gp` | push |
| `,gl` | pull |
| `]x` / `[x` | next / prev conflict marker |

## Windows

| Key | Action |
|-----|--------|
| `Ctrl+h/j/k/l` | navigate splits (+ tmux panes) |
| `,z` | maximize / restore window |
| `,= / ,- / ,+ / ,_` | resize height / width |
| `,tv` / `,th` | terminal vertical / horizontal |
| `Esc Esc` | exit terminal mode |
| `]q` / `[q` | next / prev quickfix |

## Writing

| Key | Action |
|-----|--------|
| `,mp` | markdown preview in browser |
| `,mt` | table of contents |
| `,zen` | zen mode (Goyo + Limelight) |
| `zr` / `zm` | unfold / fold headings |

## Misc

| Key | Action |
|-----|--------|
| `jk` | exit insert mode |
| `Ctrl+s` | save (any mode) |
| `:w!!` | sudo save |
| `,w` / `,x` / `,q` | save / save+quit / quit |
| `,ev` / `,sv` | edit / reload vimrc |
| `,so` | source current vim file |
| `,cp` / `,cf` | copy path / filename to clipboard |
| `,ms` | scratch markdown buffer |
| `,cd` | cd to current file's dir |
| `,ss` | toggle spell check |
| `Space` | toggle fold |
| `F2` paste / `F3` line# / `F4` relnum / `F6` listchars |
