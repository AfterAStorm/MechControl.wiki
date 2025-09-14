## Overview

Legs are the main structure on which mechs operate, why use wheels when you can use legs!

## Percentage vs. Meter Options

Most of the options support percentages (%) and meters (m), ex:

`StandingHeight=90%` or `StandingHeight=2m`

The percentages are all based on the leg's capabilities, for example, the StandingHeight is based upon how far the leg can extend:

> **NOTE:** The "legs capabilities" ***DO NOT*** account for hinge limits!

> **NOTE:** Values can be negative or go over 100%, they are not bounded!

![Maximum Height and Standing Height Showcase](https://raw.githubusercontent.com/AfterAStorm/MechControl/refs/heads/master/Images/tutorial/standingheight-1.gif)

The meters are based on the leg's capabilities, but specified in meters. If you want your leg to stand exactly 2 meters off the ground, set it to "2m". This assumes your configuration is correct (thigh/calf/etc lengths are correct) and other specifications.

## Options

* StandingHeight
* StandingLean
* StandingWidth
  * Based on the maximum length the leg can extend (sum of all lengths, ex: ThighLength + CalfLength + ...)
* StepHeight
* CrouchHeight
  * Based on the standing height, so a StepHeight of 50% and StandingHeight of 80% means when lifted, the "StandingHeight" will be 40%.
  * OR: How much of the standing height to lift, so 10% means 10% of the StandingHeight will be lifted
* StepLength
* StrafeDistance
  * Based on the maximum length the leg can extend horizontally based on the StandingHeight (intersection of circles) 
* StandingDistance
  * For DIGI: Based on StandingHeight, tricky to explain; just try it out!
  * For SPIDEROIDs: Based on the maximum length the leg can extend (since technically spideroid is a sideways humanoid leg!)