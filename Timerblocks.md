## Overview

Timerblocks let you listen for events, such as when the mech starts or stops walking.

The format for timer block tags is `tb:event:subevent:subsubevent` (Sub-events/sub-sub-events are optional). The tag and events are case insensitive.

## Events

A list of events where the first bullet is an event, and any subsequent bullets are subevents.

### Movement

* `walk`
  * When the mech starts walking
  * `forwards`
    * When the mech walks forwards
  * `backwards`
    * When the mech walks backwards
  * `halt`
    * When the mech stop walking
* `turn`
  * When the mech starts turning
  * `left`
    * When the mech turns left
  * `right`
    * When the mech turns right
  * `halt`
    * When the mech stops turning
* `strafe`
  * When the mech starts strafing
  * `left`
    * When the mech strafes left
  * `right`
    * When the mech strafes right
  * `halt`
    * When the mech stops strafing
* `crouch`
  * When the mech crouches
* `stand`
  * When the mech stands
* `pose`
  * `<name>`
    * The pose name is case insensitive
    * `start`
      * Whenever the animation starts
    * `loop`
      * Whenever the animation loops (doesn't include stopping)
    * `stop`
      * Whenever the animation stops
  * e.g.: `TB:POSE:punch:STOP` to trigger after-actions or other poses