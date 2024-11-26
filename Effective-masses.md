Conductivity effective mass: https://www.nature.com/articles/s41524-017-0013-3


Sumo
To calculate the band edge effective mass in [sumo 17](https://github.com/SMTG-UCL/sumo) you need to run a band structure along a high-symmetry path and then use sumo-bandstats. The information on how to do this is:

Generate the k-points along the high symmetry path: [sumo-kgen — sumo 2.2.1 documentation 21](https://smtg-ucl.github.io/sumo/sumo-kgen.html)

Once you have done a DFT calculation using those k-points, you can extract the effective masses using: [sumo-bandstats — sumo 2.2.1 documentation 34](https://smtg-ucl.github.io/sumo/sumo-bandstats.html)

amset
Alternatively, you can use [amset 38](https://github.com/hackingmaterials/amset) which relies on Fourier interpolation of the band structure using BoltzTraP2. There are two options.

Use amset eff-mass: This calculates the conductivity effective mass as defined here: [https://www.nature.com/articles/s41524-017-0013-3 69](https://www.nature.com/articles/s41524-017-0013-3)

Use amset plot band --stats vasprun.xml: This calculates the effective mass in the same way as sumo but using a band structure interpolated from a uniform calculation.

Problems with amset eff-mass if the grid is too small:

ex: MgSb2O6

Effective masses k13138

  conc [cm⁻³]    temp [K]    mₓₓ*    mᵧᵧ*    m₂₂*
-------------  ----------  ------  ------  ------
    -1.00e+15       300.0   0.281   0.281   0.243
     1.00e+15       300.0   1.449   1.449   1.773

Effective masses k776:

  conc [cm⁻³]    temp [K]    mₓₓ*    mᵧᵧ*    m₂₂*
-------------  ----------  ------  ------  ------
    -1.00e+15       300.0   0.230   0.230   0.280
     1.00e+15       300.0   1.376   1.376   1.453
