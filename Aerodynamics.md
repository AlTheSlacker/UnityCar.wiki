## Editor Parameters
_FrontalArea_ The projected area of the car viewed from the front (units: m^2)

_Cd_ The coefficient of drag (units: dimensionless)

_Cl Front_ The coefficient of lift at the front axle line (units: dimensionless)

_Cl Rear_ The coefficient of lift at the rear axle line (units: dimensionless)

## Description
This script applies aerodynamics forces to the car rigid body depending on some public variables. These forces are based on the equation:

Drag force = 0.5 x Cd x AirDensity x FrontalArea x Velocity^2
Cd and Cl are the coefficients of drag and lift. Note that negative values for coefficients of lift indicate downforce.

AirDensity is a constant (kg/m3) adjust for altitude and weather conditions if you have too much spare time, but be aware if you change it you will need to call the Start() function again.

FrontalArea (m^2) is the area presented by the front of the car.

Velocity is the speed of the car in m/s.

The parts of the equation that do not change with time (everything except Velocity) are calculated within the Start function for efficiency.
The drag force (N) is applied to the rigid body centre of gravity.
The lift force (N) is applied at the location of the wheel colliders.

The location of the force application helps minimise the potential for unexpected effects from large moments on the wheel colliders. You could define alternative locations for centres of pressure if you wish to.

Some data sheets quote CdA, this is just Cd * frontal area, so you can use CdA as a value for Cd and set frontal area = 1 (just be sure the CdA value is using m^2 for the units).

This script always assumes travel is in the direction of the vehicle. If you want to vary lift and drag according to the drift angle you can code it in here, good luck finding some sensible data.
