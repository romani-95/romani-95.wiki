In this section, we will look at how to create and run a relaxation calculation using an abipy workflow. In this case, the use of a workflow is probably a bit overkill (it is only one calculation) but it will help you get familiar with these workflows.

To perform this relaxation, you will need a primitive cif (e.g. from the https://next-gen.materialsproject.org/) and the corresponding pseudos (from the http://www.pseudo-dojo.org/). 

### Pseudopotentials with ABINIT
It is strongly recommended to use norm-conserving pseudopotentials in the **psp8** format and not PAW pseudopotentials as used in VASP. On the [Pseudo-Dojo website](http://www.pseudo-dojo.org/), you have several choices:

(1) the type of pseudos: NC SR (norm-conserving scalar relativistic for classic calculations) or NC FR (norm-conserving full relativistic for SOC calculations for instance).

(2) the exchange-correlation (XC) functional: PBE, PBEsol or LDA

![image](https://github.com/romani-95/romani-95/assets/84527701/2575c2b7-1bb8-4a39-be8d-68446e73ca0d)

***
### Workflow creation and launch
First of all, we're going to create a directory where we can carry out our relaxation.
```
mkdir relax_WF
```
In this directory, you will add a file that will be used to create the workflow. We'll call it _**run_relax.py**_ in this tutorial. Here is an example:

```
#!/usr/bin/env python
r"""
Flow for the relaxation 
====================================================
"""
import sys
import os
import abipy.data as abidata
import abipy.abilab as abilab
import abipy.flowtk as flowtk
import abipy.core.abinit_units as abu

def build_flow(options):

    # Working directory (default is the name of the script with '.py' removed and "run_" replaced by "flow_")
    if not options.workdir:
        options.workdir = os.path.basename(sys.argv[0]).replace(".py", "").replace("run_", "flow_")

    # Initialize the flow
    flow = flowtk.Flow(workdir=options.workdir, manager=options.manager)

    # Initialize the structure and pseudos
    structure = abilab.Structure.from_file("primitive.cif")

    pseudos = ["pseudo1.psp8","pseudo2.psp8"]

    # Relaxation of the unit cell 
    relax_input = abilab.AbinitInput(structure, pseudos=pseudos)

    relax_input.set_vars(
        ecut=45,
        ecutsm=0.5,
        kptopt=1,
        ngkpt=[10, 10, 10],
        shiftk=[0.0, 0.0, 0.0],
        toldfe=1e-12,
        tolmxf=1e-5,
        diemac=12.0,
        optcell=2,
        ionmov=22,
        ntime=100,
        nstep=300,
        nspinor=1,
        dilatmx=1.15)

    # Initialize the relax work and add the relaxation task
    work_relax = flowtk.Work()
    work_relax.register_relax_task(relax_input)
    flow.register_work(work_relax)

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
Don't forget to enter the correct path for your pseudopotentials and your cif! Also, adapt the k-grid (ngkpt) accordingly to your convergence study. 

_**Description of some important tags:**_

* [ecut](https://docs.abinit.org/variables/basic/#ecut): the kinetic energy cutoff in **Hartree** (1 Ha = 27.2113845 eV)
* [ngkpt](https://docs.abinit.org/variables/basic/#ngkpt): the k-point grid (only relevant if [kptopt](https://docs.abinit.org/variables/basic/#kptopt) >=0) 
* [toldfe](https://docs.abinit.org/variables/basic/#toldfe): tolerance of the difference of total energy (causing the SCF cycle to stop); 1e-12 is often enough (see also toldff, tolrff, tolvrs and tolwfr that are aimed for the same goal) 
* [tolmxf](https://docs.abinit.org/variables/rlx/#tolmxf): tolerance on the maximal force (causing the structural relaxation iterations to stop); 1e-5 is often enough
* [optcell](https://docs.abinit.org/variables/rlx/#optcell): optcell = 0 just move the atoms; optcell = 1 move the volume only; optcell = 2 full optimization of cell geometry
* [ionmov](https://docs.abinit.org/variables/rlx/#ionmov): choice of the algorithm that control the displacements ; 22 or 2 are usually used (based on Broyden-Fletcher-Goldfarb-Shanno minimization (BFGS))  
* [nspinor](https://docs.abinit.org/variables/gstate/#nspinor): 1 for non-SOC ; 2 for SOC activated (need specific pseudos ; NC FR on the [Pseudo-dojo](http://www.pseudo-dojo.org/))

It is highly recommended to check out the utility of the other tags on the Abinit website!
***
You can then create your workflow using:
```
python run_relax.py
```
Some clusters allow you to do this directly, but sometimes you need to be on an interactive node. Alternatively, you can use a submission script, here's an example for BlueBear:
```
#!/bin/bash

#SBATCH --job-name=flow_create
#SBATCH --ntasks=1
#SBATCH --mem-per-cpu=3950
#SBATCH --time=0-00:10:00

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

python run_relax.py

echo "--"
```
Now you should have a new folder created containing a **work** (```w0```) which contains a **task** (```t0```). In this ```w0/t0``` folder, you can find a _**run.abi**_ file containing the relaxation inputs as well as _**job.sh**_ file which will be used to run the calculation.

Now we can go back to our main ```relax_WF``` directory and add a new submission script that will run the workflow. Here's an example for BlueBear:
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

abirun.py flow_relax scheduler > sched.stdout

echo "--"
```
All you have to do is submit the job and your relaxation workflow is launched!
***
### Analysis of the outputs

When the relaxation is complete, you should have several new files in the  ```/flow_relax/w0/t0/``` folder. The most interesting ones are run.log and run.abo and the out_HIST.nc in the ```/flow_relax/w0/t0/outdata/```. If the calculation went smoothly, you should get a message similar to the following at the end of the run.abo:
```
 Calculation completed.
.Delivered   0 WARNINGs and  13 COMMENTs to log file.
+Overall time at end (sec) : cpu=     132860.6  wall=     133396.0
```
If this is the case, we can then use abipy to analyse the results. For instance, you can use the following script (from https://abinit.github.io/abipy/gallery/plot_hist.html) to check the results:
```
from abipy.abilab import abiopen
import abipy.data as abidata

# Open the HIST file.
# (alternatively one can use the shell and `abiopen.py OUT_HIST.nc -nb`
# to open the file in jupyter notebook.
hist = abiopen("outdata/out_HIST.nc")

# The structure at the end of the structural relaxation.
print(hist.final_structure)

# Plot the evolution of the lattice parameters, forces, etotal, ...
hist.plot(tight_layout=True)

# For the plotly version use: hist.plotly()

# Plot the total energy at the different relaxation steps.
hist.plot_energies(tight_layout=True)

hist.close()
```