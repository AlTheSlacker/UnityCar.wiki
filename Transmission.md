## Editor Parameters
_EngineClutchLockRPM_ To avoid slow acceleration whilst pulling away, set the target minimum engine speed (units: rpm).

_Automatic_ Setting to true will allow the transmission select the optimum gear for a given vehicle velocity.

_NumberOfGears_ The number of forward gears.

_GearRatio*_ Allows you to manually define specific gear ratios.

_FinalDriveRatio_ This is the gear ratio found in the differential and is typically going to allow the user to tune their acceleration / top speed.

_DiffSlipLimit*_ Differential slip limit (see below).

_DiffTransferLimit*_ Differential torque transfer limit (see below).

_Drive_ Select which wheels are driven.

_FourWDFrtTorque_ specify the % of torque delivered to the front wheels for a 4WD system.

## Description
The transmission script will handle up to 10 forward gears and 1 reverse gear. You don't have to work out the ratios yourself, but you can if you want to - be sure to check out my Excel sheet if you want to play with the ratios. When calculated by the script, top gear is always assumed to be 1:1, but if you manually set your ratios then you can make one or more gears overdrive.

With this in mind you can see that final drive ratio will determine the top speed unless you have added an overdrive gear (assuming you have enough power - you can check on the Transmission tab of the spreadsheet). You get to choose your final drive ratio, this is not calculated because ultimate top speed may not be your most desired performance metric.
You can change gears manually (default keys are left shift and left control) or the script will shift for you. 

EngineClutchLockRPM determines the lowest engine speed that will be used to calculate available power. The driver is assumed to be slipping the clutch to achieve this (or consider it as the stall speed of the torque converter).
The transmission supports Front Wheel Drive (FWD), Rear Wheel Drive (RWD) and Four Wheel Drive (4WD). When 4WD is selected there is a fixed torque distribution between front and rear: 4wdFrtTorque e.g. a value of 0.4 means 40% of torque always goes to the front wheels. Increasing this value increases power under-steer (like a FWD car) decreasing it increases power over-steer (like a RWD car).

So, rather embarrassingly, it turns out I have made a mistake modelling the open/free differential by diverting torque instead of power across it. In the real world it always provides a 50:50 torque split, limited by the traction of the wheel with least grip. Fortunately, although my approach of transferring torque is wrong, it feels pretty reasonable to drive. As you can't get the reaction torque from a wheel collider, the quick fix is to either set the DiffTransferLimitFront to 0.0, or perhaps 0.2 (this will effectively reduce the torque to the driven wheel whilst adding torque to the already slipping wheel).

Both axles can have independently configured differentials. You should check the Excel sheet to get a feel for the values. Quick summary for you though (Front and Rear are the same purpose, just for different axles):

DiffSlipLimitFront This is the point at which torque transfer is capped. Positive values are for a free differential (aka open differential), where the wheel that is slipping the most receives more torque. Negative values are for Limited Slip Differentials (LSD). LSDs will shift torque to the wheel that is slipping less.

DiffTransferLimitFront This is the maximum percentage of  half the torque received by the differential that will be transferred. Setting this to 0.0 means that the differential will always deliver a 50:50 torque split. 1.0 means that all the torque sent to the differential can potentially be delivered to one wheel.

