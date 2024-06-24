In this section, we will look at how to create and run a DFPT phonon calculation using an abipy workflow. For more infos about phonon calculations with Abinit, please see https://docs.abinit.org/tutorial/rf1/ and https://docs.abinit.org/tutorial/rf2/ .

For this workflow, **you'll need a relaxed structure** (from the relaxation workflow for example), **the corresponding pseudos** (see the relaxation workflow section for more informations about the pseudos needed). 
### Determination of the q-points grid

You'll also need to **choose a q-point grid**. It is always better to perform a convergence study but DFPT phonons calculation can be quite demanding in terms of computational resources. Usually, a minimum density of approximately 1500 points per reciprocal atoms is considered enough to obtain converged phonons (https://www.nature.com/articles/sdata201865). In order to determine the q-point grid needed for your calculation, you can use this script:

```
from abipy.abilab import abiopen
import pymatgen.io.abinit.abiobjects as aobj

structure = abiopen('primitive.cif') # your cif
scf_ksampling = aobj.KSampling.automatic_density(structure, kppa=1500, chksymbreak=0)
print(scf_ksampling)
```
***
### Workflow creation
First of all, we're going to create a directory where we can carry out our phonons calculation.
```
mkdir phonons_WF
```
In this directory, you will add a file that will be used to create the workflow. We'll call it _**run_phonons.py**_ in this tutorial. Here is an example based on https://abinit.github.io/abipy/flow_gallery/run_phonons.html:
```
import sys
import os
import abipy.abilab as abilab
import abipy.data as abidata
from abipy.abilab import abiopen

from abipy import flowtk
from abipy.flowtk.eph_flows import EphPotFlow

def build_flow(options):
    # Working directory (default is the name of the script with '.py' removed and "run_" replaced by "flow_")
    if not options.workdir:
        options.workdir = os.path.basename(sys.argv[0]).replace(".py", "").replace("run_", "flow_")

    kx, ky, kz = 2, 2, 2 # This will determine basic dimensions of all other meshes 

    # Initialize the structure and pseudos
    structure = abilab.Structure.from_file("primitive.cif")
    pseudos = ["pseudo1.psp8","pseudo2.psp8"]

    # scf input for the ground state needed for the WFK
    scf_input = abilab.AbinitInput(structure, pseudos)
    scf_input.set_vars(
        ecut=45,
        nband=30,    # too much bands = hard to converge
        nbdbuf=0,
        tolvrs=1e-12,
        prtwf=1,
        prtden=1,
        nstep=300,
        ngkpt=[kx, ky, kz],
        shiftk=[0.0, 0.0, 0.0],
        nspinor=1,
    )

    ddb_ngqpt = [kx, ky, kz]

    flow = flowtk.PhononFlow.from_scf_input(options.workdir, scf_input, ddb_ngqpt,
                                            with_becs=True, with_quad=False)


    return flow


@flowtk.flow_main
def main(options):
    """
    This is our main function that will be invoked by the script.
    flow_main is a decorator implementing the command line interface.
    Command line args are stored in `options`.
    """

    return build_flow(options)

if __name__ == "__main__":
    sys.exit(main())
```
Don't forget to enter the correct path for your pseudopotentials and your cif but also the good k-point grid and ecut! **Tips**: You can directly used the _**run.abo**_ from your relaxation as the structure input!

Another important tag to adapt is [nband](https://docs.abinit.org/variables/basic/#nband). In the case of phonon calculations, a nband value equal to the number of occupied bands seems to help the convergence. In order to determine the number of occupied bands, you can check the _**run.abo**_ from your relaxation: the **nband tag** corresponds to the total number of bands used in the calculation (occupied and empty) and the **occ tag** shows the number of electrons per bands and therefore the number of occupied bands. 

Most of the tags have been discussed in the section on relaxation but it is highly recommended to check out the utility of the other tags on the [Abinit website](https://docs.abinit.org/variables/#A)!
***
In the same way as for the relaxation, you can then create your workflow using:
```
python run_phonons.py
```
Some clusters allow you to do this directly, but sometimes you need to be on an interactive node. Alternatively, you can use a submission script, here's an example for BlueBear:
```
#!/bin/bash

#SBATCH --job-name=flow_create
#SBATCH --ntasks=1
#SBATCH --mem-per-cpu=3950
#SBATCH --time=0-00:10:00
#SBATCH --qos=bbshort

# Load Modules
module --force purge
module load bear-apps/2022a
module load ABINIT/9.10.5-intel-2022a

# OpenMp Environment
export OMP_NUM_THREADS=1
# Commands before execution
ulimit -s unlimited

source ~/.bashrc
conda activate abienv

python run_phonons.py

echo "--"
```
Now you should have a new folder created containing 2 "works" (```w0``` et ```w1```). The first work ```w0``` contains a ground-state task (```w0/t0```) that produces the wavefunction (WFK) file used in DFPT. Then in ```w1```, we have multiple tasks that are generated automatically in order to compute the dynamical matrix on a [kx, ky, kz] mesh. Symmetries are taken into account: only q-points in the irredutible Brillouin zone (IBZ) are generated and for each q-point only the independent atomic perturbations are computed. Of course, the larger your q-points grid, the more perturbations you will have to calculate (and the more tasks you will have in your ```w1``` directory).

Now we can go back to our main phonons_WF directory and add a new submission script that will run the workflow. Here's an example for BlueBear:
```
#!/bin/bash

#SBATCH --ntasks=1
#SBATCH --time=2-0:0:0
#SBATCH --account=scanlodo-wide-gap-oxides
#SBATCH --qos=bbdefault
##SBATCH --mail-type=ALL
#SBATCH --mem-per-cpu=4096
#SBATCH --nodes=1

# Load Modules
module --force purge
module load bear-apps/2022a
module load ABINIT/9.10.5-intel-2022a

source ~/.bashrc
conda activate abienv

abirun.py flow_phonons scheduler > sched.stdout

echo "--"
```
All you have to do is submit the job and your phonons workflow is launched! You can track the progress of your calculations using the ```sched.stdout``` file.
***
### Analysis of the outputs

If all the calculations went well, you should normally have a similar message in the ```sched.stdout``` file in the directory _**phonons_WF**_:
```
Submitted on: Fri May  3 14:41:00 2024
Completed on: Sat May  4 07:59:01 2024
Elapsed time: 17:18:00.267430
Flow completed successfully
```
If this is the case, you should have 2 important files in the directory ```flow_phonons/w1/outdata```: the _**out_DDB**_ and _**out_DVDB**_ files. The _**out_DDB**_ will allow us to plot the band structure, while the `**out_DVDB**` will be used mainly for transport calculations in our case. 

In order to plot the phonon band structure, you can use the following script (for Bluebear, you will probably need to run this on an interactive node, see https://docs.bear.bham.ac.uk/bluebear/interactive/)

```
from abipy import abilab                                                                                         
import abipy.data as abidata                                                                                     
import os      
                                                                                                                                                                                                                   
ddb_filepath = "flow_phonons/w1/outdata/out_DDB"                                                              
ddb = abilab.abiopen(ddb_filepath)             
                                                                                               
# Call anaddb to compute phonon bands and DOS. Return PHBST and PHDOS netcdf files.
phbstnc, phdosnc = ddb.anaget_phbst_and_phdos_files(
    ndivsm=20, nqsmall=20, lo_to_splitting=True, asr=2, chneut=1, dipdip=1, dos_method="tetra")

# Extract phbands and phdos from the netcdf object.
phbands = phbstnc.phbands
phdos = phdosnc.phdos
```


For more information on the DDB file and what you can do with it, please see https://abinit.github.io/abipy_book/ddb.html.

