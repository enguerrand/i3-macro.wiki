# Usage examples of i3-macro
First, put the script somewhere where it makes sense. I personally have it in ~/.config/i3/scripts

## Pseudo Maximize
Note that with the current implementation you MUST use workspace names that begin with or are equal to the respective workspace number for this to work.
Also, you need to have jq installed on your system.

In order to toggle the pseudo maximize function by pressing $mod+f use the following command in your config:

    bindsym $mod+f exec --no-startup-id "~/.config/i3/scripts/i3-macro toggle_pseudo_maximize"

This will create a new workspace with an offset of 10 (by default), move the currently focused container to it and move the focus there, too. 
From there, the same command will move the container back to it's original location.
Note that you can modify the default offset by passing the desired offset to the i3-macro call like so:

    bindsym $mod+f exec --no-startup-id "~/.config/i3/scripts/i3-macro toggle_pseudo_maximize 100"
