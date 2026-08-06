## Overview

Ever wanted to hit some fancy poses, or maybe throw a swing? Poses are for you!

## Concepts

* Animations vs. Poses: An animation is a sequence of poses while each pose acts as an individual frame of the movement
* Keyframes: The individual frames that make up a pose. Each joint has its own list of keyframes. Just because each joint has its own keyframes does NOT mean that they are required to have the same keyframe times, easings, or targets as other joints.
* Blocks: Both rotors/hinges AND pistons are supported!
* Easings: How the script interpolates (goes from) the previous keyframe to the next. For example, a `linear` easing would be a constant speed, while a  `cubic` easing would accelerate/decelerate exponentially, etc.
  * For a demonstration of the easings, head over to [easings.net](https://easings.net/) and hover over each graph.
  * Easings are intended to allow you to create animations with less keyframes, making the smooth transitions fall on the script rather than you.

Commands are prefixed with "pose" since it's shorter and relate to creating, deleting, or playing back the poses of an animation.

## Setup

To start creating poses, make sure to tag the joints you want to animate as `AM+`; you can specify group numbers to separate and create animations more efficiently. Animation names are case insensitive, so you don't have to remember what capitalization you created it with!

Use these commands to create your animations:
* `pose create <name>`: Creates an animation on all AM1+ joints
* `pose create <name> #`: Creates an animation on all AM#+ joints

You can also delete them as such:
* `pose delete <name>`

Replace `<name>` with your animation name; do NOT keep the `<brackets>`.

## Keyframes

After creating a new animation, every joint in the associated AM group will now contain an `[Animation:<name>]` category in their respective Custom Data. 

There are two ways to create/edit keyframes:
* You can add keyframes manually by editing them (don't forget to run `reload`), or by using `pose record <name>`.
* Using the record command only lets you create keyframes at intervals of 1 second, so you must edit them manually or use [`pose set`](https://github.com/AfterAStorm/MechControl/wiki/Commands#:~:text=triggers%20appropriate%20timerblocks-,pose%20set,-%5Bname%5D%20%5Bframe%5D%20%5Btime) to change timings/easings (more advanced).

The Custom Data format is expressed as such:
```ini
[Animation:<name>]
Keyframes=
|1,0,linear
|2,30,linear
(more keyframes)
```
where the first character of each line is a pipe(/seperator) |, and the rest is in a comma separated format.

The numbers and text hold these meanings:
* First: the time in seconds at which the target angle should be reached.
* Second: the target angle (rotors/hinges) or meters (pistons) that should be reached.
* Third: the easing, how the pose should be interpolated from the previous pose. Keep in mind this is per-joint.

Or more effectively, like this:
```ini
|Time, Target, Easing
```

To remove keyframes you must manually edit the CustomData and `reload`.

## Playback

Use the following commands to control your animations:
* play: `pose play <name>`
* loop: `pose play <name> looped`
* stop: `pose stop <name>`

Replace `<name>` with your animation name; do NOT keep the `<brackets>`.

## Timerblocks

Timerblocks can be used to detect when a pose starts, loops, and stops.

For a complete list of the built-in events, see the [timerblocks page](https://github.com/AfterAStorm/MechControl/wiki/Timerblocks#:~:text=the%20mech%20stands-,pose,-%3Cname%3E).

> Planned feature: Markers; add your own timerblock events within the animation itself.

## Easings

If you are sure where to start, try sticking to `linear` and `sine`, and try other easings once you've gotten poses figured out!

Most easings also include a "in" and "out" variant:
* `-in` affects the start, so it gradually builds speed from super slow to really fast.
* `-out` affects the end, so it gradually slows down from really fast to super slow.
* `(no suffix)` combines the two, so it starts slow, moves fast in the middle, then slows down at the end for a smooth movement.

Generally, -out and -in easings can be combined for really cool effects, or should be used at the end of animations; otherwise, transitions may look overly snappy.

Here is a list of all available easings:

|Easing|In|Out|
|---|---|---|
|linear|||
|sine|sine-in|sine-out|
|cubic|cubic-in|cubic-out|
|quint|quint-in|quint-out|
|circular|circular-in|circular-out|
|elastic|elastic-in|elastic-out|
|quad|quad-in|quad-out|
|quart|quart-in|quart-out|
|exponential|exponential-in|exponential-out|
|back|back-in|back-out|
|bounce|bounce-in|bounce-out|
|constant|||

For the constant easing:
  * Instead of being a transition, `constant` is more of a "keep it at this keyframe", then it snaps to the next.
  * Useful to prevent having to duplicate keyframes to prevent movement
