# CarController

## Public Parameters
_Mass_ The mass of the complete vehicle in kg, assigned to the rigid body by this script.

_CoG_ The location of the centre of gravity in the [Vehicle Coordinate System](https://github.com/AlTheSlacker/UnityCar/wiki/Vehicle-Coordinate-System) measured in metres.

_Inertia Tensor_ The rigid body inertial properties in SI units, be sure to use the [Vehicle Coordinate System](https://github.com/AlTheSlacker/UnityCar/wiki/Vehicle-Coordinate-System).

## Description
This script pulls all the other scripts together and contains the only FixedUpdate script. I'll discuss it by function here:
### void Awake()
The physics time step is set here, to prevent it being forgotten by new users, however, once you are familiar with the asset you will probably want to remove it from here and manually set it in your project.

The wheel colliders must be in the order Rear Left, Rear Right Front Left, and Front Right. This is critical to all of these scripts working, so don't mix them up.

rB is the car Rigidbody, it is a fundamental part of the car model. Some useful information on rigid bodies follows:
The "Use Gravity" box should be checked.
The "Is Kinematic" box should be unchecked: Checking this turns physics off for the rigid body.
Drag and Angular drag should be 0.0 - control of motion is provided by script calculated drag forces and wheel collider forces.
Rigid body mass is the car mass (F Mass in the inspector) and is set by script.

Rigid bodies have some additional properties that are not exposed by default in the inspector:

_Rigidbody.centerOfMass_ (https://docs.unity3d.com/ScriptReference/Rigidbody-centerOfMass.html) 
It is far more convenient to have the master body at the front of the car and to then position from it. The centerOfMass property is used to define the car centre of gravity location relative to the parent object. Unity assumes the inertia properties are about this location. 

_Rigidbody.inertiaTensor_ (https://docs.unity3d.com/ScriptReference/Rigidbody-inertiaTensor.html) 
Inertial properties are very important; Unity's system of using the mass and collider volumes is not ideal for car modelling as cars are full of lumped masses and empty space. A good selection of car inertia data is available from:
https://www.nhtsa.gov/DOT/NHTSA/NRD/Multimedia/PDFs/VRTC/ca/nhtsa_inertia_database_metric.pdf (from page 10). Be sure to use the correct, SI, unit system.
### void FixedUpdate()
This is the function that is called every physics cycle. It starts with references to the other car scripts. Not much else happens here, just calls to functions in the other scripts to turn the input controller requests into wheel collider updates.

The only significant check is to confirm that the driven wheel colliders are within 10% of the maximum rotational speed the transmission permits. This is a sanity check to prevent slipping wheels being accelerated to very high rotational velocities. Failure to control this type of wheel spin leads to the rotating wheel accelerating the car even after the throttle is released as the wheel continues to release the stored kinetic energy.
