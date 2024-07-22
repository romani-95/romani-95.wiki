In this section, we will look at how to create and run phonon-limited mobility calculations using an abipy workflow. For more infos about phonon calculations with Abinit, please see [https://docs.abinit.org/tutorial/eph_intro/](https://docs.abinit.org/tutorial/eph_intro/) and [https://docs.abinit.org/tutorial/eph4mob](https://docs.abinit.org/tutorial/eph4mob/) .

For this workflow, **you'll need a relaxed structure** (from the relaxation workflow for example), **the corresponding pseudos** (see the relaxation workflow section for more informations about the pseudos needed) but also **a DDB** and a **DVDB** file obtained by calculating phonons in the previous tutorial. 

### Workflow creation
First of all, we're going to create a directory where we can carry out our mobility calculation.
```
mkdir mobility_WF
```
In this directory, you need a file that will be used to create the workflow. We'll call it _**run_mobility.py**_ in this tutorial. Here is an example:
```
#!/usr/bin/env python
r"""
Flow for phonon-limited mobilities in semiconductors
====================================================
"""
import sys
import os
import abipy.data as abidata
import abipy.abilab as abilab
import abipy.flowtk as flowtk
import abipy.core.abinit_units as abu
from abipy.abilab import abiopen


def build_flow(options):

    # Working directory (default is the name of the script with '.py' removed and "run_" replaced by "flow_")
    if not options.workdir:
        options.workdir = os.path.basename(sys.argv[0]).replace(".py", "").replace("run_", "flow_")

    # Initialize the flow
    flow = flowtk.Flow(workdir=options.workdir, manager=options.manager)

    # Initialize the tmesh, sigma_kerange, sigma_erange and dense meshes for the eph integrations

    ddb_filepath = "../phonons_WF/flow_phonons/w1/outdata/out_DDB"
    dvdb_filepath = "../phonons_WF/flow_phonons/w1/outdata/out_DVDB"

    ddb = abiopen(ddb_filepath)
    kx, ky, kz = ddb.guessed_ngqpt
    tmesh = [300, 300, 1]
    sigma_kerange = [0, 0.5 * abu.eV_Ha] # 0.5 eV range for the WFK of electrons
    sigma_erange = [0, 0.25 * abu.eV_Ha] # 0.25 eV range for the EPH computation for electrons
    dense_meshes = [[6*kx,6*ky,6*kz],
                    [8*kx,8*ky,8*kz],
                    [10*kx,10*ky,10*kz],
                    [12*kx,12*ky,12*kz],
                    [14*kx,14*ky,14*kz]]

    # Initialize the structure and pseudos
    structure = abilab.Structure.from_file(ddb_filepath)
    pseudos = ["pseudo1.psp8","pseudo2.psp8"]

    # Initialize the first work and add the ground-state task
    work_gs = flowtk.Work()
    #work_gs.register_scf_task(scf_input)

    # Ground-state computation for the WFK (more empty bands)
    scf_input = abilab.AbinitInput(structure, pseudos=pseudos)

    scf_input.set_vars(
        nband=ddb.header.nband+10,
        nbdbuf=6,
        ecut=ddb.header.ecut,
        ngkpt=[2*kx, 2*ky, 2*kz],
        shiftk=[0.0, 0.0, 0.0],
        tolvrs=1.0e-12,
        diemac=12.0,
        prtden=1,
        nstep=500,
        nspinor=1,
    )

    ddb_ngqpt = [kx, ky, kz]
    # We loop over the dense meshes
    for i, sigma_ngkpt in enumerate(dense_meshes):
        # Use the kerange trick to generate a WFK file
        multi = nscf_input.make_wfk_kerange_inputs(sigma_kerange=sigma_kerange,
                                                   sigma_ngkpt=sigma_ngkpt)
        kerange_input, wfk_input = multi.split_datasets()
        kerange_input.set_vars(nspinor=1)
        wfk_input.set_vars(nspinor=1,autoparal=1)

        work_eph = flowtk.Work()
        work_eph.register_kerange_task(kerange_input, deps={work_gs[2]: "WFK"})
        work_eph.register_nscf_task(wfk_input, deps={work_gs[0]: "DEN",
                                                     work_eph[0]: "KERANGE.nc"})

        # Generate the input file for the transport calculation.
        # Use ibte_prep = 1 to activate the iterative BTE.
        eph_input = wfk_input.make_eph_transport_input(ddb_ngqpt=ddb_ngqpt,
                                                       sigma_erange=sigma_erange,
                                                       tmesh=tmesh,
                                                       eph_ngqpt_fine=sigma_ngkpt,
                                                       ibte_prep=1)
        eph_input.set_vars(nspinor=1,occopt=3,
           tsmear=0.00001,
           eph_doping=-1e15,
           mbpt_sciss=3*abu.eV_Ha)
        eph_input.set_spell_check(False)
        eph_input.set_vars(eph_prtscratew=1)

        work_eph.register_eph_task(eph_input, deps={work_eph[1]: "WFK",
                                                    ddb_filepath: "DDB",
                                                    dvdb_filepath: "DVDB"})

        flow.register_work(work_eph)

    flow.allocate(use_smartio=True)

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

The main steps of the workflow are summarized in the following figure: 

![image](https://github.com/user-attachments/assets/f699923a-464f-4c13-86ae-012c916f6859)

**If we analyse the _**run_mobility.py**_ step by step :**
 
**(1)** First, we use the phonons calculation outputs (the DDB and DVDB files) as inputs for the mobility workflows. Therefore, you need to specify the correct path to these 2 files.
This is done in the _**run_mobility.py**_ with: 
```
ddb_filepath = "../phonons/flow_phonons/w1/outdata/out_DDB"
dvdb_filepath = "../phonons/flow_phonons/w1/outdata/out_DVDB"
```

As for the other workflows, you also need to specify the pseudopotential:
```
pseudos = ["pseudo1.psp8","pseudo2.psp8"]
```

**(2)** We can specify the tmesh (Please note that e-ph calculations are not made for very low temperature regimes and that making calculations at higher temperatures requires also certain adaptations!). The first entry gives the initial temperature in Kelvin, the second entry the linear step in Kelvin, the third entry is the number of points in the mesh. For a single calculation at 300K, you can use:
```
tmesh = [300, 300, 1]
```
**(3)** Next, we have to adapt the [sigma_kerange](https://docs.abinit.org/variables/eph/#sigma_kerange) and [sigma_erange](https://docs.abinit.org/variables/eph/#sigma_erange): these two variables are used to compute only the necessary k-points relevant for transport. In fact, only "few" k-points close to the Fermi level are needed to obtain an accurate value of mobility, no need to compute the lifetime everywhere in the band structure. This reduces calculation time considerably.

The mobility in the Boltzmann transport formalism can be computed using this expression: 

![image](https://github.com/user-attachments/assets/6c34c19a-aa9b-4e2e-84b5-6f09308913d7)

but this expression contains a derivative of the Fermi occupation function with respect to the energy (df/de) that is maximal at the Fermi level and decreases very rapidly as schematized here:

![image](https://github.com/user-attachments/assets/62551cbf-c0a9-426e-84d8-033677ac32ed)
(from Guillaume Brunin, see https://journals.aps.org/prb/pdf/10.1103/PhysRevB.102.094308 for more details)

The [sigma_kerange](https://docs.abinit.org/variables/eph/#sigma_kerange) and [sigma_erange](https://docs.abinit.org/variables/eph/#sigma_erange) represent the range of energies for which we are going to calculate the k-points for the wavefunction (WFK) and the electron-phonon mobility, respectively (the "red lines" in the previous figure). From experience, a sigma_kerange of 0.5eV and a sigma_kerange of 0.25eV are more than sufficient to achieve an accurate mobility. Of course you can reduce them even further to speed up your calculations, but this requires a convergence study. 

In the case of **electron mobility** use:
```
sigma_kerange = [0, 0.5 * abu.eV_Ha] # 0.5 eV range for the WFK of electrons
sigma_erange = [0, 0.25 * abu.eV_Ha] # 0.25 eV range for the EPH computation for electrons
```

In the case of **hole mobility** use:

```
sigma_kerange = [0.5 * abu.eV_Ha, 0] # 0.5 eV range for the WFK of holes
sigma_erange = [0.25 * abu.eV_Ha, 0] # 0.25 eV range for the EPH computation for holes
```

**(4)** The variable "dense_meshes" allow you to specify the grids of k-points that will be used to compute the wavefunctions and mobilities based on the grid used in your phonons calculation. Usually, the following choice of grids seems to be a good way of achieving convergence, but it depends a lot on the system.
```
dense_meshes = [[6*kx,6*ky,6*kz],
                [8*kx,8*ky,8*kz],
                [10*kx,10*ky,10*kz],
                [12*kx,12*ky,12*kz],
                [14*kx,14*ky,14*kz]]
```

**(5)** Finally, some important parameters are specified at the end of the file for calculating mobility: 
```
eph_input.set_vars(nspinor=1,occopt=3,
           tsmear=0.00001,
           eph_doping=-1e15,
           mbpt_sciss=3*abu.eV_Ha)
```

 - [nspinor](https://docs.abinit.org/variables/gstate/#nspinor) is for spin-orbit coupling (you need nspinor=2 to activate SOC but this also need specific pseudos, etc ... see previous tutorials) 
 - [eph_doping](https://docs.abinit.org/variables/eph/#eph_doping) gives the doping charge in units of |e_charge| / cm^3 (in our case it is only needed for numerical stability!; you don't compute impurities in our case so no need to increase it !!!). This value seems optimized for our calculations, you just need to adapt it if you compute **hole mobility** (negative for n-doping, positive for p-doping but keep this value)
 - [mbpt_sciss](https://docs.abinit.org/variables/gw/#mbpt_sciss) allows us to put a energy scissor and increase the bandgap. This is also for numerical stability as small bandgap materials can tend to be very difficult to compute without it. Adding a bandgap makes no difference to the accuracy of the calculations, only the curvature of the bands is important in our case