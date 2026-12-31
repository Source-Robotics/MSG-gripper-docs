# Mechanical assembly

The assembly is shown step by step in the 3D assembly manual, which builds the gripper with the 100 mm rail and the
21.5 mm stepper, and in the repository's video. Watch the video once before you start, with the parts in front of
you.

[Open the 3D assembly manual](https://docs.source-robotics.com/assembly/msg/)

<iframe width="100%" height="460" src="https://www.youtube-nocookie.com/embed/EosuDy-heqM" title="MSG gripper assembly" frameborder="0" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

[Open the video on YouTube](https://youtu.be/EosuDy-heqM)

## The order

Touch earthed metal before you pick up the driver, and hold it by its edges: static electricity damages it.

1. The driver first: calibrated, in gripper mode, with the thermistor, as [Driver setup and first run](https://docs.source-robotics.com/MSG-gripper-docs/1.2/build/first-run/)
   describes. The motor calibration turns the stepper several revolutions, which the racks cannot follow, so it
   happens before the pinion meshes.
2. The brass inserts into the printed parts with a soldering iron.
3. The stepper, with the pinion on its shaft and the driver on its back, into the body, and its four screws in
   from the rail side. It goes in before the rail: afterwards the racks cover these screws.
4. The rail with its two carriages and the jaw carriers onto the body, between the two jaw blockers, so that the
   pinion meshes with both racks.
5. The driver's power and CAN cables to the M8 connector in the body; the connector lid over it.
6. The stepper cover over the driver, with the termination switch reachable through its opening.
7. The shaft coupler onto the coupler plate at the back of the body, then the ring cover, or `ring_cover-PAROL6`
   for the PAROL6 wrist.
8. The jaws onto the carriers, the camera into its mount.

!!! success "Check"
    With the supply off, push one jaw by hand over the whole stroke: both jaws move together, smoothly, without a
    tight spot, and nothing rubs on the cable. The termination switch is reachable through the stepper cover.
    A stiff spot now makes the gripper calibration stop short later
    ([Calibration](https://docs.source-robotics.com/MSG-gripper-docs/1.2/09-troubleshooting/#calibration)).

## The cable

The gripper's cable is not in the box. [The cable](https://docs.source-robotics.com/MSG-gripper-docs/1.2/04-installation/cable/) has the parts, the wiring
diagrams for PAROL6 and PAR6, and the warning that the two are not interchangeable; the repository's
[cable guide](https://github.com/Source-Robotics/MSG-compliant-AI-stepper-gripper/blob/main/Assembly%20manual/Building_cables.md)
is the original.

## The jaws

Printing, gluing and padding the jaws: [Printing the parts](https://docs.source-robotics.com/MSG-gripper-docs/1.2/build/printing/) and [Jaws](https://docs.source-robotics.com/MSG-gripper-docs/1.2/04-installation/jaws/).
