# chopsticks

Project-work Vim for engineers: find, jump, run, grep, git, LSP, and
self-documenting keys over SSH. Pure VimScript. No Node.js for the core.

```bash
curl -fsSL https://raw.githubusercontent.com/m1ngsama/chopsticks/main/get.sh | bash
```

Open Vim after install. Plugins install automatically on first launch.

## What pain does it solve?

Stock Vim is a strong editor core, but it does not ship a complete project
workflow. You still have to assemble fuzzy finding, project grep, git, LSP,
diagnostics, formatters, runners, terminal behavior, and a stable keymap.

chopsticks makes that assembly one reproducible config:

- QWERTY-friendly Space leader layout
- `s` as a fast visible-text jump
- Native Vim habits preserved where they matter: `gd`, `gr`, `K`, `<C-w>hjkl`,
  `cl`, `cc`
- Remote/TTY degradation for SSH and console work
- `SPC ?`, `:ChopsticksTutor`, and `:ChopsticksStatus` for onboarding

## 10 keys to know

```text
SPC ?           active cheat sheet
SPC SPC         fuzzy find file
SPC /           ripgrep project
SPC ,           buffers
s + 2 chars     visible jump
gd / gr / K     definition / refs / docs
SPC rr          run current file
SPC gs          git status
SPC w           save
SPC qx          save and quit
```

Classic comma layout is still available with:

```vim
let g:chopsticks_keymap_style = 'classic'
```

## Pages

| Page | |
|------|-|
| [[Install]] | platforms, profiles, first launch |
| [[Keys]] | Space layout and legacy classic layout |
| [[LSP]] | language servers, completion, diagnostics |
| [[Architecture]] | module layout and extension points |
| [[Troubleshooting]] | common problems and quick fixes |
