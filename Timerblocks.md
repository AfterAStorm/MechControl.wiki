## Overview

Timerblocks let you listen for events, such as when the mech starts or stops walking.

The format for timer block tags is `tb:event:subevent` (Sub-events are optional)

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
* `crouch`
  * When the mech crouches
* `stand`
  * When the mech stands