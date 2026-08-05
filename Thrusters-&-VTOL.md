## Overview

Thrusters let you fly around, so why can't your mech look cool while doing it?

## Setup

There is an array of tags made specifically for this, notably:
* `th` for tagging the thrusters themselves (otherwise other scripts or the game controls them)
* `vy`, `vp`, `vt`, `vf`, `vs`, `vv` for tagging vtol joints

## Thrusters

To enable thrusters, you must use [`thrusters [toggle]`](https://github.com/AfterAStorm/MechControl/wiki/Commands#:~:text=halt%20stop-,thrusters,-%5Btoggle%5D). While thrusters are enabled, legs are disabled, unless [`VtolActive`](https://github.com/AfterAStorm/MechControl/wiki/Configuration#:~:text=%F0%9F%94%92-,VtolActive,-Determines%20whether%20the) is `true`.

Thrusters will respond to all normal inputs as if it was a normal ship, and any subgrided thrusters will be controlled based on their direction, so a downwards thruster relative to the cockpit will act as a downwards thruster.

## Hovering

To enable hover mode, you must use [`hover [toggle]`](https://github.com/AfterAStorm/MechControl/wiki/Commands#:~:text=thruster%20vtol%20mode-,hover,-%5Btoggle%5D). Thrusters must be enabled for the current hover mode to do anything.

While hover mode is enabled, thrusters will still respond to user input, but will also attempt to keep the grid from falling due to gravity. It's not perfect since subgrid thrusters don't apply forces the same as normal thrusters, and not being aligned to gravity almost always introduces a helicopter-like drift.

## Vtol

To enable vtol, you must use [`vtol [toggle]`](https://github.com/AfterAStorm/MechControl/wiki/Commands#:~:text=Toggle%20thrusters-,vtol,-%5Btoggle%5D). Thrusters must be enabled for the vtol mode to do anything.

While vtol mode is active, vtol joints (as described in Setup) will react to user inputs (as described below). If any legs have `VtolActive`, their hip and strafe joints will react to user inputs as well, but with less configurability.

Every vtol joint rests at its "zero", which is determined by their [`VtolOffset`](https://github.com/AfterAStorm/MechControl/wiki/Configuration#:~:text=%F0%9F%94%92-,VtolOffset,-This%20joint%27s%20vtol), and rotates to their set rotor/hinge Maximum and Minimum limits. If the rotor limits are not set for a direction, it will not rotate in that direction. The joint's 

Here is a list of all joints and their required inputs to move:
* `vy`: Yaw; controlled by mouse x.
* `vp`: Pitch; controlled by mouse y.
* `vt`: Turn; controlled by [whatever turns the mech](https://github.com/AfterAStorm/MechControl/wiki/Controls).
* `vf`: Forward; controlled by W+S.
* `vs`: Strafe; controlled by [whatever strafes the mech](https://github.com/AfterAStorm/MechControl/wiki/Controls).
* `vv`: Vertical; controlled by Space+C.