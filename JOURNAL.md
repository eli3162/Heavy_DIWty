---
title: "Heavy DIWty"
github: "https://github.com/eli3162/Heavy_DIWty"
description: "Heavy DIWty is a custom Direct Ink Writing (DIW) 3D printer (do you get the pun?), useful for printing gels, solvents, and CANDYYYYYY! Both the printer frame and controller are custom-built."
created_at: "2026-12-04"
total_time: "20h"
---

# December 4, 2026: Started designing the PCB schematic
<!-- fabricate:entry 4697 -->

## Heavy DIWty
This session, I started designing the PCB schematic, here's what I added:
- TMC2208 Stepper Motor Drivers (x6) <- Drives the stepper motors
- Thermosistors (x4) <- Heat Sensing
- Fans (x2) <- Cooling
- Heating Elements (x4) <- Heatbed and Extruder
- Acceleration Sensor (x1) <- Input Shaping
- Extra GPIO stuff <- Possible addons
- Debugging pins <- Diagnose printer board
- Microstepping Control Jumpers (x6) <- Control Microstepping (duh)

Todo for next session:
- USB port
- Serial Port

- Ethan Li

Timelapse: https://lapse.hackclub.com/timelapse/O8GjRQuqVQ61
Timelapse: https://lapse.hackclub.com/timelapse/hnZ61evUxJtD

**Total time spent: 3h**

# December 10, 2026: Finalized Schematic and started layout and routing traces
<!-- fabricate:entry 5869 -->

These past few sessions, I have finished reviewing and auditing the schematic, and have started on the PCB layout and traces. I added:
- Edge Cuts for the board dimensions; 100mm x 90mm for now :<
- Decorative Silkscreen design featuring my project logo and Hack Club Fabricate logo
- Finished compact layout for the components
- Finalized port locations for easy access
- Added my name (very important)
- Added USB Serial port like I said I would

Stuff to do next session:
- Keep wiring traces
- Debug with DRC

That's it for today!
 -Ethan Li

Timelapse: https://lapse.hackclub.com/timelapse/KXplYRGrzm-M
Timelapse: https://lapse.hackclub.com/timelapse/QX59J0gEiRmu
Timelapse: https://lapse.hackclub.com/timelapse/BJnA_LFYPNRL

**Total time spent: 4h 30m**

# December 11, 2026: Routed Traces for PCB
<!-- fabricate:entry 5981 -->

This session, I:
- Wired Traces
- Calculated proper trace widths
- Added cool silkscreen decos
- Debugged DRC, and removed all errors and warnings
- Fixed clearance issues

Next session I will:
- Add proper component values for BOM
- Add silkscreen labels for components and ports
- Add 3d models for Kicad rendering
- Add mode silkscreen decorations on the back of the board
- Optimize trace lengths

That wraps up today's session!
-Ethan Li

Timelapse: https://lapse.hackclub.com/timelapse/RdqWtkGs5LU_

**Total time spent: 3h**

# December 12, 2026: Added labels and fixed soldermasks and labeled BOM
<!-- fabricate:entry 6116 -->

This session I:
- Added labels for all the plugs
- Added component values for the BOM
- Fixed soldermask and hole / pad shapes

Next Session I will:
- Finalize the PCB and BOM, and submit design
- Start working on 3D Model of printer frame (CoreXY hopefully)

Goodnight!
-Ethan Li

Timelapse: https://lapse.hackclub.com/timelapse/dp5TtP_kCM3W
Timelapse: https://lapse.hackclub.com/timelapse/Pg5zqoKKWkBb

**Total time spent: 2h 30m**

# December 13, 2026: Started Designing Printer Frame in CAD
<!-- fabricate:entry 6228 -->

This session I:
- 3d Modeled MGN7 Linear Rails and Carriages
- Designed a CoreXY Belt System
- Finished the X and Y axis
- Added 3d Printer Mounting thingies?
- Modeled an extruder hotend and mount (No direct drive, only bowden setup)

Next Session I will:
- Add Z axis support (Hopefully Foldable :>)

Screenshots cause why not:
![](https://fabricate.hackclub-assets.com/25e919600bad0b286edd72edc9e7d2c868b01a8be392414998a5df9cae4ba50c/image-png/image_2026-12-13_215357794.png)
![](https://fabricate.hackclub-assets.com/366076252cf64c197e4b05d28f3b3e68b0630137201544a3c6377b6b96a82097/image-png/image_2026-12-13_215421549.png)

Have a wonderful day! 
-Ethan Li

Timelapse: https://lapse.hackclub.com/timelapse/Y1uOgJyYmB2U
Timelapse: https://lapse.hackclub.com/timelapse/ebFd9tgHegq6

**Total time spent: 7h**
