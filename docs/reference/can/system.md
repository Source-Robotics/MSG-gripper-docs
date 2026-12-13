# System

Node ID, stopping, saving, resetting, clearing errors, the watchdog and the heartbeat setup: the driver's system
messages a gripper host uses.

<!-- can-commands: system -->

## Parameters a gripper uses

Settings without a message of their own are numbered parameters. Send_Parameter (ID 36) writes one,
Send_Get_Parameter (ID 37) asks for one, and the driver answers with Respond_Parameter (ID 38). The frames and the
whole list are on the STEPFOC site,
[Parameters](https://docs.source-robotics.com/STEPFOC-docs/latest/reference/can/parameters/). These concern a
gripper:

| Parameter | What it is | Values |
|---|---|---|
| 16 | the driver's current limit in mA, for the motor modes; gripper moves and the gripper calibration leave it as it is | a float |
| 18 | brake or coast when idle; kept by Send_Save_config | 1 brake, 0 coast; a driver that never saved it brakes |
| 90 | `#Rstint`: zero the velocity and current integrators on every setpoint command | 0 or 1; 0 on a gripper |
| 91 | `#Term`: the thermistor measurement | 0 or 1; 1 on a gripper |
| 92 | `#Gripper`: gripper mode, in force at once; written only while the driver is idle | 0 or 1; 1 on a gripper |
| 93 | read only: the gripper's stroke between positions 0 and 255, in encoder ticks | 0 until the gripper is calibrated, and from firmware 111 while it calibrates |
| 103 | from firmware 112: the driver's speed error threshold in ticks/s; it watches gripper mode and the gripper calibration too ([Errors](../../06-operation/errors.md#the-drivers-speed-error-threshold)) | 0 (off, the default) or 2000 to 2,000,000; on a gripper 0 or above 60,000 |
| 105 | from firmware 112: the speed loop's anti-windup; it works in gripper mode too ([How the gripper works](../../06-operation/how-it-works.md#what-the-current-limit-does)) | 0 (off, the default) or 1 |

Parameters 103 and 105 are new in firmware 112, and Send_Save_config keeps them. Parameter 104 of the same release,
a d current that follows the load, does nothing in gripper mode.

Parameters 90 to 93 are new in firmware 110, and from 110 Send_Save_config keeps 18 too; it keeps 90 to 92 like
the other settings. A value outside the range is refused, and the value in force stays.

The Python library names them from 1.22 (`PARAM_RSTINT`, `PARAM_THERMISTOR`, `PARAM_GRIPPER_MODE`,
`PARAM_GRIPPER_STROKE`); 1.21 takes the numbers. `gripper.Send_Parameter(92, 1)` writes one;
`gripper.Send_Get_Parameter(93)` asks for one, and its answer, passed through `UnpackData`, lands in
`gripper.parameters[93]`.
