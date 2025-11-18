# Example of Godot Scatter bug

Tested with Godot 4.5.1 and 4.5.1 mono on Ubuntu 22.04.5 LTS with

When duplicating the scatter node in main.tscn, Godot freezes.
The same does not happen in the scatter showcase.
Also: When opening a new scene while scatter objects in the current scene are still loading, Godot also crashes. 

