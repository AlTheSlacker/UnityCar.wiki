# General
The wheel colliders are not native to Unity, but are NVIDIA PhysX entities [Docs](https://docs.nvidia.com/gameworks/content/gameworkslibrary/physx/guide/Manual/Cars.html). Unfortunately, only a few basic parameters are exposed to the Unity script.

Wheel colliders should be run with WheelCollider.ConfigureCarSubsteps(30, 8, 20), which is set in the supplied script. This allows the physics engine to sub-cycle the wheel colliders to the benefit of stability during transient events. Running without sub-cycling causes large amounts of noise during sudden torque changes, this noise then destabilises the wheel contact.

It appears from forum entries, that earlier versions of the wheel colliders failed to return rpm accurately for some users when this option was enabled, but that no longer appears to be a problem.

Mass: The mass has two significant, separate effects, rotational and translational.

## Translation

In translation, the mass (m) of the wheel is attached via the spring damper system to the car mass (M) and experienced a reaction force from the terrain collider. This is not an accurate representation for a car dynamics model as it completely neglects the spring-damper system of the tyre.

It can be seen that the wheel mass and the spring-damper system controls the frequency response of the contact with the ground. Whilst a typical wheel-tyre system would weigh approximately 20-25 kg, the complete un-sprung corner mass could be up to 100 kg for a large 4x4. However, as the wheel collider is unable to separate rotating components from the un-sprung mass I recommend you set your mass as the wheel-tyre system only. High mass reduces high frequency translational responses, freq = √(k/m), which whilst possibly aiding computational stability, reduces the ability of the suspension to react to rapid surface changes.

This mass is not included or added to the car rigid body. It has no influence over reaction load with the ground or the acceleration of the car rigid body. This mass only has two physical interactions - the frequency response of the tyre discussed here and on the following rotational inertia, discussed below.

## Rotation
Mass causes a problem here: once the wheel begins to slip, motor torque with little or no reaction from the ground causes the wheel to rapidly gain rotational velocity, storing kinetic energy (like a flywheel). When motor torque is then removed, the wheel continues to accelerate the car as the rotating wheel slows down to road speed. The best approach to dealing with this is to use a real world mass, but have some additional script to ensure unrealistic over-revving of the WC does not occur (included here in the form of an over-rev cap on torque).

I did not test the effect of high rotational mass on acceleration, but I assume it will reduce the acceleration response of the car. So I think it is best to just include the wheel-tyre mass in this value.
Although not used in this script, if you want to directly control WC rpm, then it is useful to know that the WC assumes a uniform distribution of this mass allowing you to use I = ½.m.r^2

Radius: The rolling radius of the tyre. This affects the ride height, traction force at the contact patch and speed as a function of transmission speed. The rolling radius refers to the distance from the ground to the centre of the wheel once tyre compliance (flattening of the contact area) has occurred.

Wheel Damping Rate: This damps wheel rotation. When applying your own reaction forces (e.g. aerodynamic drag forces) as used here, it is best to set the wheel damping to its minimum value (0.0001). Allowing any significant rotational dampening will cause unexpected results in the final model. This has nothing to do with the suspension spring-damper system.

# Suspension Spring
Spring: This is the collider vertical spring rate at the tyre contact patch. To use a spring rate based on a real world car spring will require a modification based on the car's mechanical advantage and spring angle.
The value to use for the spring will depend on the corner mass of the car and the desired handling characteristic.
For example: A 1200 kg road car with a 50/50 weight distribution applies a static vertical load of approximately 3000 N per wheel. A target suspension compliance, of 120 mm for 1g would require a spring rate of 25 000 N/m. 
Softer springs will need more "Suspension Distance" to work effectively.

Damper: Avoid over damping, the damping will become dominant and the car will behave like the springs are too stiff. 1200+ Ns/m is a reasonable value to explore around. If the car is under damped the car will be very "wobbly". Over damped and changes to the spring rates will appear ineffective. There is no option to have anything more sophisticated than this "one-way" damping.

Suspension Distance: This is the total suspension travel from full bump to full rebound. Once this limit is reached the suspension locks up. The initial condition depends on the suspension spring setting "Target Position".
Target Position (%): This combines with the "Suspension Distance" parameter above. 1.0 indicates the wheel is hanging down from the car as far as it can, it would have the full distance of "Suspension Distance" to compress, but have no ability to drop further. Conversely 0.0 means it is full compressed, it can drop up to the full distance of "Suspension Distance", but hit a bump and it won't move, the suspension is already on the stops. Generally 0.5 seems to work for most applications.

Force App Point Distance: This is the option to offset the contact force vertically up from the contact point. Setting this to a value other than 0.0 m will change how much pitch and roll occurs (this changes the offset of the force from the rigid body C of G). Setting this to the height of the C of G will result in no lateral or longitudinal load transfer. It is recommended to leave this at 0.0 m. 

Center: This controls where Unity has placed the wheel collider centre. Set y to a positive value corresponding to the offset generated by the combination of "Suspension Distance" and "Target Position".

