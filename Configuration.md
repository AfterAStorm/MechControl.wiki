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

Please note that most of these settings are changeable with [commands](https://github.com/AfterAStorm/MechControl/wiki/Commands) (do not save after reload).

## Syntax

The configurations are in a INI format, as in:  
[section]  
key = value

## Configurations

Here is a list of all configurations and their settings. Values wrapped in (parenthesis) are the [commands](https://github.com/AfterAStorm/MechControl/wiki/Commands) to edit them.

✏ - Changeable with commands
🔒 - Not changeable with commands

---

### Global

#### Controls

* 🔒 `ReverseTurnControls`
  * This switches the strafe and turn keybinds, [keybinds are referenced here](https://github.com/AfterAStorm/MechControl/wiki/Controls).
* ✏ `AutoHalt` (autohalt)
  * Should the mech automatically stop when no input is being pressed.
* 🔒 `TorsoLegAlignment`
  * This switches whether the mech will calculate "forward" based on the cockpit's direction meaning you can spin the cockpit to specify a direction.

#### Joints

These are options per-joint, which then are shared between legs, arms, and other subsystems.

* 🔒 `AccelerationMultiplier`
* 🔒 `DecelerationMultiplier`
  * Both change how fast the mech accelerates/decelerates, acts as a multiplier.
* 🔒 `IndependentStep`
  * This switches whether the mech's legs should step foot one at a time. =2 leg groups have an AT-AT style walk pattern, >2 leg groups have a alternating spider style walk pattern, 1 leg group has no changes.
* 🔒 `SyncStep`
  * This switches whether the left/right leg pairs are offset or not; useful for sprinting and dog-like mechs.

#### Stabilization / Steering

* 🔒 `TurnSpeed` (5)
  * Changes how fast gyro steering is in RPMs, or how fast AI stabilization turns in magical units.
* 🔒 `SteeringTakesPriority` (true)
  * Make the turning animation take priority over the walking one, useful for spideroid-like mechs.
* 🔒 `CameraGravity` (true)
  * This switches whether the mech's "down" is determined by planetary/artificial gravity, or by cameras. Useful to allow spacewalks with stabilization or walking on high sloped surfaces.
* 🔒 `HipBalancing` (true)
  * This switches whether the mech's legs try to swing into slopes to keep the feet flat with the ground. Requires cameras to be able to see the slope relatively early.
* 🔒 `HeightBalancing` (true)
  * This switches whether the mech's legs try to balance to keep the hip flat by adding a form of standing height offset. Requires cameras to be relative to where the foot is.
* 🔒 `PrecisionLocking` (true)
  * This switches whether the leg groups' magnets will wait for the last side to lock before unlocking the next. Useful for ensuring mechs do not fall while being upside-down.

#### Blocks

* 🔒 `CockpitName` (auto)
  * If not auto, specify a cockpit, otherwise pick the main cockpit.
* 🔒 `RemoteControlName` (auto)
  * If not auto, specify a remote control, otherwise pick the main remote control.

---

### Leg

See [legs](https://github.com/AfterAStorm/MechControl/wiki/Legs) for more information on each option.

* ✏ `LegType` (autotype)
  * The leg type, defined as:
    * 1 = Humanoid
    * 2 = Chicken walker
    * 3 = Spideroid
    * 4 = Crab
    * 5 = Digitigrade
    * 6 = Prismatic
* ✏ `StandingHeight` (standingheight)
  * This changes how high the legs stand, acts as a multiplier.
* ✏ `StandingLean` (standinglean)
  * How far the foot "leans" in/out, lean is not a good word for it, but you decided on it!
* ✏ `StandingWidth` (standingwidth)
  * How far the foot strafes in/out, ex: power stance.
* ✏ `StepLength` (steplength)
  * How far the leg steps forwards/backwards, based on the leg's size.
* ✏ `StepHeight` (stepheight)
  * How far the leg lifts up, based on the leg's size.
* ✏ `StandingDistance` (standingdistance)
  * How far the leg is distanced, leg specific.
* 🔒 `TurnLength`
  * How far the leg turns.
* ✏ `StrafeLength` (strafelength)
  * How far the leg steps left/right, based on the leg's size.
* ✏ `CrouchHeight` (crouchheight)
  * This changes how far the leg crouches, based on the StandingHeight (e.g. 50% CrouchHeight will go 50% the length of the StandingHeight).
* ✏ `StepSpeed` (stepspeed)
  * Change how fast the legs walk, acts as a multiplier.
* ✏ `CrouchSpeed` (crouchspeed)
  * Change how fast the legs crouch, acts as a multiplier.
* 🔒 `HipOffsets`
* 🔒 `KneeOffsets`
* 🔒 `FootOffsets`
* 🔒 `QuadOffsets`
* 🔒 `StrafeOffsets`
* 🔒 `TurnOffsets`
  * Specifies leg-specific offsets for all associated joints.
* 🔒 `ThighLength`
* 🔒 `CalfLength`
* 🔒 `AnkleLength`
  * Change thigh/calf/ankle lengths, used in inverse kinematic calculations.
  * If set to "auto", MCS will attempt to find it itself.
  * if you want weirder legs or it's not finding it properly, set it yourself in meters.
* 🔒 `VtolActive`
  * Determines whether the legs participate in VTOL (hips/strafe angles).
  * When disabled, legs are **not** disabled, and just stand idle.

---

### Joint

* 🔒 `Offset`
  * This joint's angle offset; where the joint's "zero" is for arms and torso twist, and a starting offset for legs.
* 🔒 `VtolOffset`
  * This joint's vtol angle offset; where the joint's "zero" is for vtol. This is different from Offset, since you can tag leg blocks as vtol.
* 🔒 `Influence`
  * How much this leg group affects this joint; e.g. two chained knees (...->K->K->...) with a 50% influence, making it walk properly again. Use with caution, as this throws away the predictableness of inverse kinematics.
* 🔒 `Multiplier`
  * This joint's speed multiplier for arms or torso twist. Similar to a "sensitivity" setting.