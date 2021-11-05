## Editor Parameters

_TyreFriction_ A scalar for the amount of grip from the tyre.

## Description
The wheel friction curves (WFC) are set in this script. WFCs are your control over the tyre-road forces. Important things to know about WFCs:

1) They are used to describe forces versus normalised load. Normalised load is a way of expressing the lateral/transverse force as a % of the vertical force on the tyre.  e.g. a corner weight of 300 kg under 1 g equals 3000 N. You may then use your WFC to deliver 60% of 3000 N (1800 N) at 20% slip. This means that the one tyre model is not dependent upon the mass of your car (this is not the case in the real world where tyres generally perform better when lightly loaded, but it's good enough for this).

2) Longitudinal slip, I believe is an indication of the percentage along the longitudinal friction curve, with 100% indicating it is using the longitudinal force from the 1.0 value of the curve. [This is a correction from a previous statement here where I had assumed it was a % of circumference]

3) Lateral slip is measured in radians from wheel direction. So maximum lateral slip is Pi/2 radians for a 100% lateral slide.

Have a look at the curves in the spreadsheet. You can see there is a peak at extremumSlip and then a drop off to asymptote value. The curves are generated as a spline of the values that you enter, like the spreadsheet charts do, so be considerate of the limitations of excessive discontinuities with splines. Generally (and counter-intuitively), curves where the peak is wide will feel more sensitive to drive: When the peaks are narrow, users will quickly fall off the peaks and end up on the long flat asymptote values (especially when controlling with a keyboard).

The shape of the curves will change with different ground materials e.g. loose materials, ice or grass will all be lower and less peaky. The stiffness parameter is a scalar for the output force, i.e. increasing stiffness increases force.
At this point you could add functionality to the Update() script to check for changes in GetGroundHit to test for different ground materials and then adjust the tyre properties accordingly, but I have not added that (too specific to the implementation). As a guide for mainstream tyres:

Dry road	0.80 - 1.20

Wet road	0.50 - 0.70

Gravel		0.30 - 0.60

Sand		0.15 - 0.60

Ice		0.05 - 0.10

For reference a competition tyre will get up to about 1.6 on dry tarmac, maybe 1.7 for a short lived tyre. There's lots of information online to check out on this. The current tyre models give an equivalent coefficient of friction of 1.0. So you can easily scale this with the Stiffness value if you would like a little more or less grip with the same WFC profile.
