## Overview

Commands are a way to communicate with the script to change settings such as speed, and enacting actions such as walking.

To run a command, go to the programmable block in the terminal, change the Argument, and press Run.

## Syntax

Commands follow the format `command argument`, when [brackets] specify an optional argument and <lesser/greater> signs are required arguments.

For any command that involves changing settings with numbers e.g. [value], you can set, add, or subtract a number from it.

* To set a value, use `=<number>`, such as: `stepspeed =3`
* To add a value, use `+<number>`, such as: `stepspeed +3`
* To subtract a value, use `-<number>`, such as: `stepspeed -3`

For any command that involves [toggle], being a boolean (true/false):

* To toggle, use `toggle` or leave it blank
* To toggle on, use `on` or `true`
* To toggle off, use `off` or `false`

Any argument not stated here will be explained in the command's description.

## Command List

### Setup & Utilities

* `setup [toggle]`
  * Toggle setup mode; basically like running "reload" constantly with the side effect of being more performance heavy
* `reload`
  * Reload all the blocks and their associated configurations
  * > **NOTE:** This is **REQUIRED** for leg/arm custom data configurations to take effect; *alternatively use setup mode*
  * > **NOTE:** For the programmable block's custom data, a reload or recompile is required; *alternatively use setup mode*
* `autorename [placeholder]`
  * Rename all leg blocks based on a placeholder, [read more here.](https://github.com/AfterAStorm/MechControl/wiki/Autorename)
* `autotag`
  * ~~Attempts to find all hips, knees, etc. automatically based on the programmable block's current grid, useful for spiders~~
  * Currently: find all knees/feet/quads based on hips
* `autotype <type>`
  * Automatically retype all legs, want to switch to Chicken walker? Use `autotype 2`

### Movement

* `walk [forwards/backwards]`
  * Toggle walk override, if no argument is provided, it will toggle between walking forwards and halting; if an argument is provided, it will toggle between that direction and halting
* `halt`
  * Stops walking
* `crouch [toggle]`
  * Toggle crouch
* `turn [value]`
  * Change turn override, -1 is left, 1 is right, 0 is halt (default)
* `thrusters [toggle]`
  * Toggle thrusters
* `hover [toggle]`
  * Toggle thruster mode, default toggles between Override and Hover, otherwise, on is hover, off is override

### Joints & Arms

* `twist [degrees]`
  * Set the torso twist rotors to go to the degrees specified 0 to 360, by default 0
* `arm`
  * Reset arms to their default zeros
* `armcontrol`
  * Toggle arm control

### Settings

* `stepspeed [value]`
  * Change walk speed
* `crouchspeed [value]`
  * Change crouch speed
* `lean [value]`
  * Change both standing and acceleration lean
* `standinglean [value]`
  * Change standing lean -- how offset the mech is while idle
* `accelerationlean [value]`
  * Change acceleration lean -- how offset the mech is while walking
* `standingheight [value]`
  * Change standing height -- multiplier for how far the legs reach down
* `steplength [value]`
  * Change step length -- how far the feet will travel
* `stepheight [value]`
  * Change step height -- how far the feet lift off the ground
* `autohalt [toggle]`
  * Toggle autohalt -- when true, mech will slow down when no movement is being held; when false, no such throttle "decay" is had

### Miscellaneous

* `limp [toggle]`
  * Turn off rotors and other leg blocks for a limp effect