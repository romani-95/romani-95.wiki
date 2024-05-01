For more informations about workflows, please see https://abinit.github.io/abipy_book/flows.html

### Abipy

To run calculations with Abinit via workflows, you need to install Abipy (https://github.com/abinit/abipy) first. It is advisable to do this in a new environment:
```
conda create --name abienv python=3.11
conda activate abienv
conda config --add channels conda-forge
conda install numpy scipy netcdf4
conda install abipy
```

### manager.yml & scheduler.yml
Next, you will need to add 2 important files that will be used for workflows in specific location:

* the **manager.yml** file (in ~/.abinit/abipy or in the workflow directory):

_The **manager.yml** takes care of task submission. This includes the creation of the submission script, the initialization of the environment as well as the optimization of the parallel algorithms (number of MPI processes, number of OpenMP threads, automatic parallelization)_ (For more infos: https://abinit.github.io/abipy/workflows/taskmanager.html)

Example of **manager.yml** for Lucia:
```
hardware: &hardware
##############################################
   num_nodes: 270
   sockets_per_node: 2
   cores_per_socket: 64
   mem_per_node: 256Gb

job: &job
    mpi_runner: srun
    mpi_runner_options: --mpi=cray_shasta
    shell_runner: None
    pre_run:
            - source /gpfs/home/acad/ucl-modl/rclaes/codes/ml_files/modules.txt
            - export PATH=/gpfs/home/acad/ucl-modl/rclaes/codes/abinit_modified/abinit-9.8.4/src/98_main:$PATH

policy:
        autoparal: 0

qadapters:
  - priority: 1
    queue:
       qtype: slurm
       qname: batch
       qparams:
          account: htforft

    limits:
       timelimit: 48:00:00
       min_cores: 112
       max_cores: 112
       max_mem_per_proc: 3900
       min_mem_per_proc: 3900
    hardware: *hardware
    job: *job
```

Example of **manager.yml** for BlueBEAR:
```
qadapters:
  - priority: 1
    queue:
       qtype: slurm
       qname: icelake-shared
       qparams:
          account: scanlodo-wide-gap-oxides
          nodes: 1

    job:
       modules:
           - bear-apps/2022a
           - ABINIT/9.10.5-intel-2022a
       mpi_runner: /rds/bear-apps/2022a/EL8-ice/software/impi/2021.6.0-intel-compilers-2022.1.0/mpi/2021.6.0/bin/mpirun
       shell_runner: None
       pre_run:
           - ulimit -s unlimited

    limits:
       timelimit: 48:00:00
       min_cores: 36
       max_cores: 36
       max_mem_per_proc: 4096
       min_mem_per_proc: 4096

    hardware:
        num_nodes: 104
        sockets_per_node: 2
        cores_per_socket: 36
        mem_per_node: 512Gb
```

* the **scheduler.yml** file (in ~/.abinit/abipy):
```
seconds: 30   # number of seconds to wait.

max_njobs_inqueue: 500   # max number of jobs in the queue  
max_nlaunches: 200 
```






