## Editor Parameters
_BrakeMaxDeceleration_ Defines the target level of deceleration (units: g)

_BrakeFrontBias_ The front / rear split of brake force (units: %, e.g. typical value 0.6)

## Description
The brake system is very simple. There are only two variables you control; deceleration and bias.

BrakeMaxDeceleration defines the target level of deceleration, e.g. 0.9 g. You can set this to any number you like, but ultimately it is limited to the amount of grip your tyres have.

BrakeFrontBias defines the front / rear split of brake force. The amount of bias will depend on the height of your car centre of gravity; the higher it is, the more load transfer to the front. If you have it correct, the front tyres will lock up just before the rear tyres when braking in a straight line.

The script calculates the maximum braking torque for front and rear wheels, based on the above parameters, car mass and the rolling radius of the tyres. Brake force is then linearly scaled using the value of the brake input (with a keyboard this will probably be 100% most of the time).

There's no ABS code, but it should be added here if required.