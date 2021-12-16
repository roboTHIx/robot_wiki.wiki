# Autostart using Tmux

## Best Practice Tmux
**for autostart applications only use one terminal per session!**

So it's possible to see all running shells when typing `tmux ls`

### Creating new Tmux Session
`tmux new -s <session-name>`

### Detataching from Session
press `Ctrl + B` followed by `D`

### Ataching to Session
`tmux attach -t <session-name>`