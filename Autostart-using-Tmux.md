# Autostart using Tmux

## Best Practice / Basics Tmux
**for autostart applications only use one terminal per session!**

So it's possible to see all running shells when typing `tmux ls`

### Creating new Tmux Session
`tmux new -s <session-name>`

### Only creating new Tmux Session and detach
`tmux new -s <session-name> -d`

### Detaching from Session
press `Ctrl + B` followed by `D`

### Attaching to Session
`tmux attach -t <session-name>`

### Sending Command to Tmux Session
`tmux send -t test "<command>" ENTER `


## Example Autostart Script using Tmux

`tmux new -s turtlesim -d`

`tmux send -t turtlesim "source /opt/ros/galactic/setup.zsh" ENTER`  

`tmux send -t turtlesim "ros2 run turtlesim turtlesim_node" ENTER `



