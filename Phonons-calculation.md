In this section, we will look at how to create and run a DFPT phonon calculation using an abipy workflow. For more infos about phonon calculations with Abinit, please see https://docs.abinit.org/tutorial/rf1/ and https://docs.abinit.org/tutorial/rf2/

For this workflow, **you'll need a relaxed structure** (from the relaxation workflow for example), **the corresponding pseudos** (see the relaxation workflow section for more informations about the pseudos needed). You'll also need to choose **a k-point grid**. It is always better to perform a convergence study but DFPT phonons calculation can be quite demanding in terms of computational resources. Usually, a minimum density of approximately 1500 points per reciprocal atoms is considered enough to obtain converged phonons (https://www.nature.com/articles/sdata201865). In order to determine the k-point grid needed for your calculation, you can use this script:

```
from abipy.abilab import abiopen
import pymatgen.io.abinit.abiobjects as aobj

structure = abiopen('primitive.cif')
scf_ksampling = aobj.KSampling.automatic_density(structure, kppa=1500, chksymbreak=0)
print(scf_ksampling)
```

