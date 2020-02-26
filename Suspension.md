## Editor Parameters
Just the front parameters are mentioned here for brevity, units defined here to help reduce confusion.

_SuspDisplacementRangeFront_ This is the range of suspension travel from full droop (aka jounce) to full bump (units: m).

_SuspStiffnessFront_ This is the wheel rate (units: N/m). Not to be confused with spring rates for your real world suspension springs.

_suspDamperFront_ The wheel damping rate (units: Ns/m). Not to be confused with damper rates for your real world suspension dampers.

_fAR Be_ The front anti-rollbar (aka sway bar) efficiency. This is the percentage of load transfer that will be applied by the ARB. (units: dimensionless).

_frontBumperFAxleDistance_ The longitudinal distance from the origin of the [vehicle coordinate system](https://github.com/AlTheSlacker/UnityCar/wiki/Vehicle-Coordinate-System) to the front axle line. (units: m).

_trackFront_ The distance between the front wheel centre lines (units: m).

_rollingRadiusFront_ The distance from the wheel centre to the ground-plane, including tyre compression (units: m).

_unsprungMassFront_ This is the mass directly referenced by the wheel collider - not all that it seems, so read the notes on [Wheel Colliders](https://github.com/AlTheSlacker/UnityCar/wiki/Wheel-Collider).

## Description
This script positions the Wheel Colliders in the Start() method. This greatly reduces the chances of human positioning error, but it does also mean that you *must* enter the correct positional values in the editor, you can't just drag the WCs around to position them (e.g. for changes in track or wheelbase)

### Positioning Data
The WCs are positioned here depending on the following variables:

`float frontBumperFAxleDistance`

`float frontBumperRAxleDistance`

`float trackFront`

`float trackRear`

The car model is positioned from the ground plane at the very front of the car, on the car's centre-line. 

frontBumperAxleDistance is the longitudinal distance, in metres, from the front of the car to the front axle line. 

rearBumperAxleDistance is the equivalent for the rear axle position. From this you can see that:

wheelbase = rearBumperAxleDistance - frontBumperAxleDistance

trackFront is the transverse distance from the centre-line of the LH front tyre to the centre-line of the RH front tyre (measured in metres). trackRear is the equivalent for the rear wheels.


