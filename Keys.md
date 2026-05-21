# Keys

Default layout: `space`. Leader is `SPC`, localleader is `,`.

This layout is designed for QWERTY keyboards where CapsLock is mapped to
tap-Esc / hold-Ctrl. Vim keeps native `<C-w>` windows and standard LSP motions.

## Fast path

| Key | Action |
| --- | ------ |
| `SPC ?` | active cheat sheet |
| `SPC SPC` | fuzzy find files |
| `SPC /` | ripgrep project |
| `SPC ,` | buffers |
| `SPC Tab` | alternate buffer |
| `SPC e` / `SPC E` | file browser at cwd / file directory |
| `SPC w` / `SPC W` | save / save all |
| `SPC qq` / `SPC qx` | quit / save and quit |

## Code

| Key | Action |
| --- | ------ |
| `gd` | definition |
| `gr` | references |
| `gI` | implementation |
| `gy` | type definition |
| `K` | hover docs |
| `[d` / `]d` | LSP diagnostics |
| `[e` / `]e` | ALE errors |
| `SPC ca` | code action |
| `SPC cr` | rename |
| `SPC cf` | format buffer or visual selection |
| `SPC ci` | LSP status |
| `SPC co` | document symbols |
| `SPC cS` | workspace symbols |
| `SPC rr` | run current file |

## Find and search

| Key | Action |
| --- | ------ |
| `SPC ff` | files |
| `SPC fb` | buffers |
| `SPC fg` | git files |
| `SPC fr` | recent files |
| `SPC fl` / `SPC fL` | buffer lines / all lines |
| `SPC sg` | grep project |
| `SPC sw` | grep word under cursor |
| `SPC s/` / `SPC s:` | search history / command history |
| `SPC sc` | commands |
| `SPC sm` | marks |
| `SPC st` | tags |

## Edit

| Key | Action |
| --- | ------ |
| `s` + 2 chars | EasyMotion visible jump |
| `SPC S` + 2 chars | same jump, discoverable fallback |
| `cl` | native `s` substitute replacement |
| `cc` | native `S` substitute replacement |
| `gc` / `gcc` | comment visual selection / line |
| `cs"'` | change surrounding double quote to single quote |
| `Alt+j` / `Alt+k` | move line down / up |
| `SPC U` | undo tree |
| `SPC y` / `SPC p` | system clipboard in visual mode |
| `SPC =` | re-indent visual selection |
| `SPC cW` | strip trailing whitespace |
| `SPC sr` | replace selected word |
| `[<Space>` / `]<Space>` | insert blank line above / below |

## Git

| Key | Action |
| --- | ------ |
| `SPC gs` | status |
| `SPC gd` | diff |
| `SPC gb` | blame |
| `SPC gc` | commit |
| `SPC gl` | log graph |
| `SPC gC` / `SPC gB` | commits / buffer commits |
| `]x` / `[x` | next / previous conflict marker |

Push and pull are intentionally not mapped. Use `:Git push` and `:Git pull`.

## Windows, buffers, quickfix

| Key | Action |
| --- | ------ |
| `<C-w>h/j/k/l` | navigate splits |
| `SPC z` | maximize / restore split |
| `SPC bp` / `SPC bn` | previous / next buffer |
| `SPC bd` | close buffer while keeping layout |
| `SPC bo` | close other buffers |
| `SPC tt` / `SPC th` | terminal / horizontal terminal |
| `]q` / `[q` | next / previous quickfix item |
| `SPC xq` / `SPC xQ` | open / close quickfix |
| `SPC xl` / `SPC xL` | open / close location list |

## Markdown and toggles

| Key | Action |
| --- | ------ |
| `,mp` | Markdown preview in browser |
| `,mt` | Markdown table of contents |
| `F2` | paste mode |
| `F3` | line numbers |
| `F4` | relative numbers |
| `F6` | invisible characters |
| `SPC us` | spell check |
| `SPC uf` | ALE format-on-save |

## Classic layout

Set this in local config:

```vim
let g:chopsticks_keymap_style = 'classic'
```

Classic keeps comma leader bindings such as `,ff`, `,rg`, `,b`, `,dd`, `,dk`,
`,rn`, `,ca`, `,f`, `,cr`, `,gs`, `,gd`, `,gb`, `,gL`, `,u`, `,w`, `,x`, and
`,?`. It also keeps native Normal-mode `s`.
