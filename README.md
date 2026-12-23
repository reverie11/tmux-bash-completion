# TMUX bash completion
Stand-alone TMUX bash completion for older machine that doesnt have bash-completion >=2.17.0 or simply
for those who want to be different

## Current Status

| | This plugin | bash-completion 2.18+ |
|---|---|---|
| commands and aliases | ✓ | ✓ |
| unique prefixes (`tmux att -t <TAB>`) | ✓ | ✗ |
| options of every command | ✓ | ✓, but misses options after `][` in usage text (e.g. 8 of `display-menu`'s 12) |
| chained commands (`new \; split-window -h`) | ✓ | ✓ |
| nested commands (`bind-key x new-window -c …`) | ✓ | ✓ |
| files and directories by type (`-f`, `source-file`, `-c`, `load-buffer`) | ✓ | ✓ |
| sessions | ✓ | ✓ |
| windows `main:1` and panes `main:1.0` | ✓ | ✗ |
| clients, paste buffers | ✓ | ✗ |
| `-L` socket names, `-S` socket paths | ✓ | `-S` as any file |
| shell commands (`new vi<TAB>`, `-c`) | ✓ | ✗ |
| `-L`/`-S`/`-f` passed on to every query | ✓ | ✗ |

## Installation

### Requirements
- bash 4 or newer
- tmux, any recent version (≤ 3.5 and 3.6+ usage formats are both handled)

### Using [tpm](https://github.com/tmux-plugins/tpm)

1. Add it to your `tmux.conf` next to your other plugins:

```tmux
set -g @plugin 'reverie11/tmux-bash-completion'
```

2. press `prefix` + <kbd>I</kbd> inside tmux or on terminal:
```
bash path/to/tpm/bin/install_plugins
```

3. add this to `~/.bashrc`:
```bash
TMUX_COMPLETION_PLUGIN=$HOME/.config/tmux/plugins/tmux-bash-completion/completions/tmux
if declare -F _comp_load >/dev/null; then
  _comp_load tmux             # bash-completion >= 2.12
elif declare -F __load_completion >/dev/null; then
  __load_completion tmux      # bash-completion < 2.12
fi
if ! complete -p tmux >/dev/null 2>&1 && [ -f "$TMUX_COMPLETION_PLUGIN" ]; then
  source "$TMUX_COMPLETION_PLUGIN"
fi
unset TMUX_COMPLETION_PLUGIN
```

4. refresh your `.bashrc`:
```bash
source ~/.bashrc
```

### Alternatively, curl it yourself
```bash
curl https://raw.githubusercontent.com/reverie11/tmux-bash-completion/master/completions/tmux \
  -o  ~/.local/share/bash-completion/completions/tmux
hash -r
```
