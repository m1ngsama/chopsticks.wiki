# chopsticks

Vim for engineers who work on local machines and SSH hosts. Pure VimScript,
fast startup, profile-aware plugins, and a QWERTY-friendly Space leader layout.

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash
```

## v3 defaults

- Default keymap style: `space`
- Leader: `SPC`
- Localleader: `,`
- Normal-mode `s`: EasyMotion two-character visible jump
- Native substitute replacements: `cl` for `s`, `cc` for `S`
- Git push/pull: no default hotkeys; run `:Git push` or `:Git pull`
  explicitly
- First help surface: `SPC ?`
- Guided practice: `:ChopsticksTutor`
- Health check: `:ChopsticksStatus`

Set `let g:chopsticks_keymap_style = 'classic'` in
`${XDG_CONFIG_HOME:-~/.config}/chopsticks.vim` to keep the legacy comma layout.

## What is included

- 23 to 25 plugins depending on profile, tmux, and opt-in auto-pairs
- LSP, completion, rename, code actions, diagnostics, and formatting
- FZF files, buffers, grep, tags, marks, commands, and histories
- Fugitive and GitGutter for status, diff, blame, commit, log, and conflicts
- Quiet Markdown defaults with explicit preview and table-of-contents commands
- TTY-aware behavior for SSH and console work
- Modular runtime split across small `modules/*.vim` files

## Start here

| Page | Use |
| ---- | --- |
| [[Install]] | Install, profiles, local config, first launch |
| [[Keys]] | Space keymap, classic keymap, v3 migration notes |
| [[LSP]] | Language servers, diagnostics, completion, formatting |
| [[Architecture]] | Module layout, extension points, test surface |
| [[Troubleshooting]] | Common install, Vim, SSH, and tooling issues |
| [[Migration to v3]] | Breaking changes from the legacy comma layout |
