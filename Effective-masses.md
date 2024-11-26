
Conductivity effective mass: https://www.nature.com/articles/s41524-017-0013-3
One of the most important descriptors in transport properties is the effective mass, as it is directly related to the carrier mobility within a material and, consequently, its electrical conductivity. This relationship can be described through the Drude model (write the equation here), where conductivity is ..., mobility is ..., and effective mass is ..., ... .

Typically, a low effective mass is desirable for achieving high transport properties. The effective mass is inherently tied to the material's band structure: if the conduction band minimum (CBM) or valence band maximum (VBM) is highly curved, a low effective mass can be expected. Conversely, flatter bands result in a higher effective mass and consequently poorer transport properties.

There are several methods to compute the effective mass of a material. The simplest approach involves fitting the CBM or VBM with a parabolic model, yielding what is known as the "band edge effective mass." This can be calculated using Sumo with a conventional band structure along a high-symmetry path via the sumo-bandstats tool. However, since this method depends only on the band edge structure, it may lead to discrepancies in cases where the band structure exhibits valley degeneracy or is challenging to fit to a parabolic shape.

Alternatively, you can use amset with the command amset plot band --stats vasprun.xml to compute the band edge effective mass using a band structure interpolated from a uniform calculation. This approach captures directional dependencies present in the band structure more accurately.

To address these limitations, we recommend computing the conductivity effective mass, which relies on a Fourier interpolation of the band structure and includes a constant relaxation time in the calculation. This method provides the effective mass along the three crystallographic directions, accounting for valley degeneracy and resulting in a value directly linked to the material's transport properties.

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
