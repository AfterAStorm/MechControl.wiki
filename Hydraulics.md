## Overview

Hydraulics are pistons that can be used for special effect or "more lifting power".

## Setup

Every piston must be tagged with `hy`, which tells MCS which pistons to control.

## Explanation

A piston (or set of pistons, one after another, not next to each other!) must be tagged with `hy+` (case insensitive, just as every [tag](https://github.com/AfterAStorm/MechControl/wiki/Blocks-&-Tags))

The stators (a stator is the stationary part, a rotor is the spinning part), ex: rotor/hinge, do not need to be tagged, MCS will find them automagically.

The stators **MUST** have a parallel rotational axis (see example/image 2)

![Hydraulic Piston Connected With Rotors](https://raw.githubusercontent.com/AfterAStorm/MechControl/refs/heads/master/Images/tutorial/hydraulic-example-1.png)

![Hydraulic Rotors Showing Parallel Rotational Axis](https://raw.githubusercontent.com/AfterAStorm/MechControl/refs/heads/master/Images/tutorial/hydraulic-example-2.png)