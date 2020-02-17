# CarController

## Public Parameters
_Mass_ The mass of the complete vehicle in kg, assigned to the rigid body by this script.

_CoG_ The location of the centre of gravity in the [Vehicle Coordinate System](https://github.com/AlTheSlacker/UnityCar/wiki/Vehicle-Coordinate-System) measured in metres.

_Inertia Tensor_ The rigid body inertial properties in SI units, be sure to use the [Vehicle Coordinate System](https://github.com/AlTheSlacker/UnityCar/wiki/Vehicle-Coordinate-System).

## Description
This is the Fixed Update control script, i.e. all the physics is driven from here.

The physics time step is hard coded here at 120Hz which seems a good choice, the results of rigorous experimentation with this value in a variety of settings would be useful to know.
