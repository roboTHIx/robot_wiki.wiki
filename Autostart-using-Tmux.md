# Autostart using Tmux

## Best Practice / Basics Tmux
**for autostart applications only use one terminal per session!**

So it's possible to see all running shells when typing `tmux ls`

### Creating new Tmux Session
`tmux new -s <session-name>`

### Detaching from Session
press `Ctrl + B` followed by `D`

### Attaching to Session
`tmux attach -t <session-name>`

### Sending Command to Tmux Session
`tmux send -t test "<command>" ENTER `


## Example Autostart Script using Tmux

`tmux new -s turtlesim`

`tmux send -t test "source /opt/ros/galactic/setup.zsh" ENTER`  

`tmux send -t test "ros2 run turtlesim turtlesim_node" ENTER `



