# Keys

Default layout: `space`. Leader is `SPC`; localleader is `,`.

Press `SPC ?` inside Vim for the active cheat sheet. It follows your active
profile and hides disabled features.

## Canonical Space layout

### Fast path

| Key | Action |
|-----|--------|
| `SPC SPC` | fuzzy find file, git-aware |
| `SPC ,` | buffers |
| `SPC /` | ripgrep project |
| `SPC Tab` | alternate buffer |
| `SPC e` / `SPC E` | sidebar for cwd / file directory |

### Files and search

| Key | Action |
|-----|--------|
| `SPC ff` | files |
| `SPC fb` | buffers |
| `SPC fg` | git files |
| `SPC fr` | recent files |
| `SPC fl` / `SPC fL` | lines in buffer / all lines |
| `SPC sc` | commands |
| `SPC sm` | marks |
| `SPC s/` / `SPC s:` | search / command history |
| `SPC sg` | grep project |
| `SPC sw` | grep word under cursor |
| `SPC st` | tags |

### Code

| Key | Action |
|-----|--------|
| `gd` | definition |
| `gr` | references |
| `gI` | implementation |
| `gy` | type definition |
| `K` | hover docs |
| `[d` / `]d` | LSP diagnostics |
| `[e` / `]e` | ALE errors |
| `SPC ca` | code action |
| `SPC cr` | rename |
| `SPC cf` | format |
| `SPC ci` | LSP status |
| `SPC co` | outline |
| `SPC cS` | workspace symbols |
| `SPC rr` | run current file |

### Edit

| Key | Action |
|-----|--------|
| `s` + 2 chars | screen-local EasyMotion jump |
| `SPC S` + 2 chars | same jump fallback |
| `cl` / `cc` | native `s` / `S` substitute replacements |
| `gc` / `gcc` | comment selection / line |
| `cs"'` | change surrounding `"` to `'` |
| `Alt+j` / `Alt+k` | move line down / up |
| `SPC U` | undo tree |
| `SPC y` / `SPC p` | system clipboard yank / paste |
| `SPC sr` | replace selected word |
| `SPC =` | re-indent visual selection |
| `SPC cW` | strip trailing whitespace; visual mode limits it to the selection |
| `[<Space>` / `]<Space>` | insert blank line above / below |

### Git

| Key | Action |
|-----|--------|
| `SPC gs` | status |
| `SPC gd` | diff |
| `SPC gb` | blame |
| `SPC gc` | commit |
| `SPC gl` | log graph |
| `SPC gC` | FZF commits |
| `SPC gB` | FZF buffer commits |
| `]x` / `[x` | conflict markers |

Git push/pull are intentionally not bound. Use `:Git push` and `:Git pull`
explicitly.

### Windows, quickfix, terminal

| Key | Action |
|-----|--------|
| `<C-w>h/j/k/l` | navigate Vim splits |
| `SPC bp` / `SPC bn` | previous / next buffer |
| `SPC bd` / `SPC bo` | close buffer / close other buffers |
| `SPC z` | maximize / restore split |
| `SPC tt` / `SPC th` | terminal / horizontal terminal |
| `]q` / `[q` | next / previous quickfix |
| `SPC xq` / `SPC xQ` | open / close quickfix |
| `SPC xl` / `SPC xL` | open / close location list |

### Toggles and survival

| Key | Action |
|-----|--------|
| `SPC w` / `SPC W` | save / save all |
| `SPC qq` / `SPC qx` | quit / save and quit |
| `SPC ?` | active cheat sheet |
| `SPC us` | spell check |
| `SPC uf` | format on save |
| `F2` / `F3` / `F4` / `F6` | paste / line numbers / relative numbers / invisible chars |
| `SPC fv` / `SPC fV` | edit / reload vimrc |
| `:ChopsticksTutor` | guided practice |
| `:ChopsticksStatus` | health diagnostics |

## Legacy classic layout

Enable with:

```vim
let g:chopsticks_keymap_style = 'classic'
```

| Classic key | Action |
|-------------|--------|
| `,?` | active cheat sheet |
| `,ff` | files |
| `,b` | buffers |
| `,rg` / `,rG` | grep project / grep word |
| `,,` | alternate buffer |
| `,dd` / `,dr` / `,dk` | definition / references / docs |
| `,rn` / `,ca` / `,f` | rename / code action / format |
| `,cr` | run current file |
| `,S` + 2 chars | EasyMotion jump |
| `,u` | undo tree |
| `,gs` / `,gd` / `,gb` / `,gc` | git status / diff / blame / commit |
| `,gL` | git log graph |
| `,w` / `,x` / `,q` | save / save and quit / quit |
| `,ev` / `,sv` | edit / reload vimrc |
