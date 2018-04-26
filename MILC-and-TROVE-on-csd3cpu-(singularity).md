After access is granted (SSH public key exchanged), login is simply

```
ssh dc-cox1@login-cpu.hpc.cam.ac.uk
```

# MILC

Running MILC on singularity uses the Singularity recipe I made and stored at https://github.com/spco/singularity-recipes. This uses a CentOS 7 OS, and MILC binaries I compiled where I have Intel license access, then stored in the GitHub repo.

```
module load singularity/current
singularity pull --name spco-singularity-recipes-milc-intel.simg shub://spco/singularity-recipes:milc-intel
singularity run spco-singularity-recipes-milc-intel.simg 
```
The `pull` line could be replaced by a manual `cp` or `scp` of the `.simg` built elsewhere.