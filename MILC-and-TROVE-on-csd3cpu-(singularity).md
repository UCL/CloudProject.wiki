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

# TROVE

TROVE causes us problems when trying to run it in Singularity.

A Singularity production image is immutable - it cannot be changed at runtime. The filesystem within the container has only 1MB space left. This is enough to write simple files without worry, but if the workflow (either with `singularity run ` or `singularity shell`) outputs larger files (as with the `*.chk` files output by TROVE), then there is no space available in the internal filesystem for these. Execution will lead to 'No space on the device' errors. As the image is immutable, we cannot change the available space within internal directories at runtime. 

The solution is to mount/bind the output directories from the host filesystem into the image. This is achieved with e.g. 
```
singularity run --bind /home/singularity-images:/internal/directory trove.simg
```
and point the output to `/internal/directory`.

However, here come unstuck by the behaviour of TROVE (which, as far as I understand, cannot be changed with input parameters).

If we install TROVE from the [[tarball | https://github.com/spco/singularity-recipes/blob/master/Singularity.trove-intel]] into `/path/to/trove`, we have the following structure:

```
/TROVE
├── compiled_trove.tar.gz
├── H2CO-1
│   └── file1.inp
├── OUT
├── run_trove_numa.sh
├── run_trove.sh
└── TROVE
    ├── trove_mAVX2.x
    ├── trove_mAVX.x
    └── trove_mSSE4_2.x
```
If we run `./run_trove.sh` or `./run_trove_numa.sh`, these will output the stdout etc into files in `OUT` (this could be changed by editing these scripts), but it **also** outputs `.chk` files to the upper `/TROVE` directory. This output location doesn't seem to be editable easily. I'm not certain whether trove_m*.x outputs to the directory it is called from (`/TROVE`, as we're running `./run_trove.sh`), or whether it targets the directory above the `.x` exectuable. Either way, this is a problem.

Because our container can't be expanded, these large `.chk` files need to go into a directory that's mounted from outside. If these files are sent to $CWD by TROVE, then $CWD needs to be mounted. Mounting a directory will clobber any contents, including the `run_trove.sh` file. Similarly, if they are sent to the directory above the `*.x` file being called, then **that** directory will need to be mounted, and this will clobber the `*.x` file.

Demonstration:
```
[sc676@spectre13 singularity-recipes]$ singularity exec --bind .:/TROVE/OUT spco-singularity-recipes-trove-intel.simg ls /TROVE
compiled_trove.tar.gz  H2CO-1  OUT  run_trove_numa.sh  run_trove.sh  TROVE
[sc676@spectre13 singularity-recipes]$ singularity exec --bind .:/TROVE/OUT spco-singularity-recipes-trove-intel.simg df -h /TROVE
Filesystem      Size  Used Avail Use% Mounted on
singularity     1.0M     0  1.0M   0% /
[sc676@spectre13 singularity-recipes]$ singularity exec --bind .:/TROVE spco-singularity-recipes-trove-intel.simg ls /TROVE
compiled_trove.tar.gz	qla_bench-qla-1.7.1-f3	Singularity.milc-gcc	 spco-singularity-recipes-milc-gcc.simg
OUT			README.md		Singularity.milc-intel	 spco-singularity-recipes-trove-intel.simg
qla_bench-qla-1.7.1-d3	Singularity		Singularity.trove-intel  upload_test
[sc676@spectre13 singularity-recipes]$ singularity exec --bind .:/TROVE spco-singularity-recipes-trove-intel.simg df -h /TROVE
Filesystem      Size  Used Avail Use% Mounted on
-                70T  5.1T   65T   8% /TROVE
```

As such, I believe that TROVE would need to be rewritten (only a few lines' change) to place the .chk files into a different directory, or give the option to do so. Otherwise, I'm not sure how to provide the necessary filesystem space.