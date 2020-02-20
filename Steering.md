## Editor Parameters
_SteerLock_ The maximum angle that the front wheels may be turned.

_SteerReturnLow_ The degrees per second that the wheels return to 0 degrees deflection when no steering input is received at low speed.

_SteerReturnHigh_ The degrees per second that the wheels return to 0 degrees deflection when no steering input is received at high speed.

_SteerAdjustLow_ The degrees per second that the wheels rotate when steering input is received at low speed.

_SteerAdjustHigh_ The degrees per second that the wheels rotate when steering input is received at high speed.

_HighVel_ Defines what is high speed for the functions described above.

_SteerAssist_ If true it prevents excessive steering angle being applied when the wheels are already slipping, very helpful for keyboard play. Does not interfere with opposite lock application for skid recovery.

_MaxSlip_ The limit in degrees at which SteerAssist becomes active.

## Description
The steering system works by gradually increasing the steering angle when requested and gradually returning the wheels to zero steering angle when no input is received. The rate of change of steering angle can also be adjusted depending on the speed of the car. By playing with these parameters, you can completely change the responsiveness and drivability of the car. 

The values will need to be adjusted depending on the handling characteristics of individual cars, the type of track they are being driven on and individual drivers! Have an experiment with it, but remember you should expose these to the player in the User Interface somehow.

This script is aimed at keyboard controlled cars, if you want to use a mouse/gamepad/steering wheel then you will need to significantly develop this section.

Steering includes the Ackermann correction script, which is pretty simple, but will greatly improve the low speed feel of the car. If you aren't familiar with Ackermann steering angles, you can get a good description from https://en.wikipedia.org/wiki/Ackermann_steering_geometry . However, this does not really require any changes for use on any car, unless you plan to script something with 4 Wheel Steer.
