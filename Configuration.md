## Overview

Configurations are the one and only way to customize your mech and the script that controls it.

> **IMPORTANT:** For changes to take effect, you must run the [reload](https://github.com/AfterAStorm/MechControl/wiki/Commands#:~:text=more%20performance%20heavy-,reload,-Reload%20all%20the) command or use [setup mode](https://github.com/AfterAStorm/MechControl/wiki/Commands#:~:text=Setup%20%26%20Utilities-,setup,-%5Btoggle%5D)

There is currently 3 different kinds of configurations:
* Global
  * This is script wide and is held within the programmable block's Custom Data
* Leg
  * This is per leg group and is held within any of the leg block's Custom Data
* Arm
  * This is per arm joint and is held within the arm joint
    * > **NOTE:** In the main script, arms have no extra configuration; use the [addon](https://github.com/AfterAStorm/MechControl/wiki/Addon) for more options

Please note that most of these settings are changeable with [commands](https://github.com/AfterAStorm/MechControl/wiki/Commands) (do not save after reload).

## Syntax

The configurations are in a INI format, as in:  
[section]  
key = value

## Configurations

Here is a list of all configurations and their settings. Values wrapped in (parenthesis) are the defaults.

✏ - Changeable with commands
🔒 - Not changeable with commands

---

### Global

#### Controls

* 🔒 `ReverseTurnControls` (false)
  * This switches the strafe and turn keybinds, [keybinds are referenced here](https://github.com/AfterAStorm/MechControl/wiki/Controls)

#### Mech

* ✏ `StandingHeight` (1)
  * This changes how high the legs stand, acts as a multiplier
* ✏ `ThrusterBehavior` (Override)
  * This changes [jetpack](https://github.com/AfterAStorm/MechControl/wiki/Jetpack) behavior, valid values are **Override** and **Hover**
* ✏ `StandingLean` (0)
  * Changes how far the mech "leans" while idle
* ✏ `AccelerationLean` (0)
  * Changes how far the mech "leans" while walking

#### Walking

* ✏ `WalkCycleSpeed` (2)
  * How fast the mech walks, acts as a multiplier
* ✏ `CrouchSpeed` (1)
  * How fast the mech crouches, acts as a multiplier
* ✏ `AutoHalt` (true)
  * Should the mech automatically stop when no input is being pressed

#### Joints

* 🔒 `AccelerationMultiplier` (1)
* 🔒 `DecelerationMultiplier` (1.5)
  * Both change how fast the mech accelerates/decelerates, acts as a multiplier
* 🔒 `MaxRPM` (...)
  * The maximum RPM of all rotors/hinges, highest RPM in the game is 60
* 🔒 `TorsoTwistSensitivity` (1)
  * Change how sensitive the torso twist rotor is
* 🔒 `TorsoTwistMaxSpeed` (60)
  * Change torso twist rotor max speeds (same rules apply as MaxRPM)

#### Stablization / Steering

* 🔒 `SteeringSensitivity` (5)
  * Changes how fast steering is: x / 60th speed, so 30 is half max power/rpm
* 🔒 `SteeringTakesPriority` (true)
  * Make the turning animation take priority over the walking one, useful for spideroid-like mechs

#### Blocks

* 🔒 `CockpitName` (auto)
  * If not auto, specify a cockpit, otherwise pick the main cockpit
* 🔒 `RemoteControlName` (auto)
  * If not auto, specify a remote control, otherwise pick the main remote control

#### Debug

* 🔒 `ShowStats` (false)
  * Show runtime statistics in programmable block echo

---

### Leg

* ✏ `LegType` (1)
  * The leg type, defined as:
    * 1 = Humanoid
    * 2 = Chickenwalker
    * 3 = Spideroid
    * 4 = Crab
    * 5 = Digitigrade
* 🔒 `HipOffsets` (0)
* 🔒 `KneeOffsets` (0)
* 🔒 `FootOffsets` (0)
* 🔒 `QuadOffsets` (0)
  * Specifies leg-specific offsets for all associated joints
* ✏ `StepLength` (1)
  * How far the leg steps forwards/backwards, acts as a multiplier
* ✏ `StepHeight` (1)
  * How far the leg lifts up, acts as a multiplier
* ✏ `WalkSpeed` (1)
  * Change how fast the legs walk, to change all at once, use the global WalkCycleSpeed setting, acts as a multiplier
* ✏ `CrouchSpeed` (1)
  * Change how fast the legs crouch, acts as a multiplier
* 🔒 `ThighLength` (2.5)
* 🔒 `CalfLength` (2.5)
  * Change thigh and calf lengths, used in inverse kinematic calculations
    * > **EXPERIMENTAL:** Set it to 0 to automatically find it

