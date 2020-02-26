## Editor Parameters
_EngineRPMIdle_ RPM: Idle (units: RPM).

_EnginePowerIdle_ Power at idle (units: HP).

_EngineRPMLowPowerBand_ RPM: end of low power band(units: rpm).

_EnginePowerLowPowerBand_ Power at end of low power band (units: HP).

_EngineRPMMaxPower_ RPM: Point of maximum power(units: rpm).

_EnginePowerMaxPower_ Maximum power (units: HP).

_EngineRPMMax_ RPM: Maximum engine speed(units: rpm).

_EnginePowerMaxRPM_ power at maximum engine speed (units: HP).

## Description
The engine script receives a power curve (HP/rpm) for wide open throttle and converts it to a torque array. This is the one script that does not expect SI units for the input data - I assumed that most people were just far more familiar with horsepower and rpm: A conversion takes place in the script to produce torque data as Nm and rpm.

The script calculates the current rpm based on the car velocity and the transmission gearing. Maximum available torque is then returned as a linear interpolation of the torque array based on this rpm. 


 