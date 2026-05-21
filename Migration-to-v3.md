# Migration to v3

v3 makes the ergonomic keymap the default. It is a major release because the
default leader changes from comma to Space.

## Keep old behavior

```vim
let g:chopsticks_keymap_style = 'classic'
```

Put that in `${XDG_CONFIG_HOME:-~/.config}/chopsticks.vim`.

## New default habits

| Old classic | New Space | Action |
| ----------- | --------- | ------ |
| `,?` | `SPC ?` | cheat sheet |
| `,ff` | `SPC SPC` or `SPC ff` | files |
| `,rg` | `SPC /` or `SPC sg` | grep project |
| `,b` | `SPC ,` or `SPC fb` | buffers |
| `,,` | `SPC Tab` | alternate buffer |
| `,w` | `SPC w` | save |
| `,x` | `SPC qx` | save and quit |
| `,cr` | `SPC rr` | run current file |
| `,dd` | `gd` | definition |
| `,dr` | `gr` | references |
| `,dk` | `K` | hover docs |
| `,rn` | `SPC cr` | rename |
| `,ca` | `SPC ca` | code action |
| `,f` | `SPC cf` | format |
| `,u` | `SPC U` | undo tree |
| `,gs` | `SPC gs` | git status |
| `,gL` | `SPC gl` | git log graph |

## `s` changed

In Space layout, Normal-mode `s` is a fast EasyMotion visible jump:

```vim
s + 2 chars
```

Use:

- `cl` for native `s` substitute behavior
- `cc` for native `S` substitute behavior
- `SPC S` as a discoverable EasyMotion fallback

## Push and pull changed

Git push and pull no longer have default hotkeys. Use explicit commands:

```vim
:Git push
:Git pull
```

This prevents accidental remote writes while preserving fast local git status,
diff, blame, commit, and log workflows.
