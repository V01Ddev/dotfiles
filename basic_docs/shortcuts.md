# tmux & fzf shortcuts

The key bindings set in `tmux/tmux.conf` and `bashrc`. The tmux prefix is
**`C-space`**, written **`P`** below. Rows marked *(default)* are tmux
built-ins that the custom bindings rely on.

## Sessions

| Keys | Action |
|---|---|
| `P N` | New session: asks for a name, opens in the current directory and switches to it. A blank name gets a number; an existing name switches to that session. |
| `P s` | Pick a session and switch to it *(default)*. `x` kills the highlighted session, but **not the one you're in**: on tmux 3.8 that crashes the server and every session is lost. |
| `P X` | Kill the current session (asks y/n) and move to the next one |
| `P d` | Detach *(default)* |

## Windows & panes

| Keys | Action |
|---|---|
| `P c` | New window in the current directory |
| `P "` / `P %` | Split above/below / side by side, in the current directory |
| `P h` `j` `k` `l` | Move to the pane left / down / up / right |
| `P m` | Mark the current pane *(default)*. The next two rows use it. |
| `P C-j` | Join the marked pane **above/below** this one |
| `P J` | Join the marked pane **beside** this one |
| `P @` | Join a pane by target (`2` or `2.1`) beside this one |
| `P !` | Break the current pane out into its own window *(default)* |
| `P \|` / `P _` | Make the columns equal width / the rows equal height |

## Copy mode (vi)

| Keys | Action |
|---|---|
| `P [` | Enter copy mode *(default)* |
| `v` / `C-v` | Start a selection / switch to a block (rectangle) selection |
| `y` / `Enter` | Copy the selection to the system clipboard (OSC 52) and leave copy mode |

## fzf (bash)

| Keys | Action |
|---|---|
| `C-r` | Fuzzy history search |
| `C-t` | Insert file/directory paths |
| `Alt-c` | Pick a directory and cd into it. **`Tab`** jumps into the highlighted folder so you can keep searching inside it. |
| `**<Tab>` | Fuzzy path completion |
