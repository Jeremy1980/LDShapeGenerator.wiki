First step is set **-s/--shape** argument. This argument is necessary to know with calculation this tool must take to create the appropriate output file. Use **--shapelist** argument to know what you can create.

Second step is set **-g/--geometry** argument. This argument has different folding for different figures.

For _cylinder_, _triangular_:
> --geometry HEIGHT

For _rectangular_:
> --geometry LENGTHxWIDTHxHEIGHT

For _hexagonal_:
> --geometry HEIGHT

For _pyramid_:
> --geometry LOWER-BASE-SIZE

For _trapezoid_:
> --geometry WIDTH  [--kind perpendicular|oblique perpendicular|oblique]

For _sphereoid_, _tent_:
> --geometry HEIGHTxWIDTHxLENGTH  [--kind full|none|right|left  full|none|right|left]


***
***