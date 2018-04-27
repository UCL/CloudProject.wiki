# GCP VM setup instructions

After logging into GCP with the registered email:

* Cloud Launcher >
* Compute Engine >
* VM Instances > 
* Create >
  * named instance-1
  * Location us-east1-b
  * Select 32 vCPUS, 120 GB
  * RHEL, SSD, 20 GB
  * Compute Engine default service account
  * Allow default access
  * SSH keys - add own public key
* Create (wait for creation felt faster than Azure)

To SSH into the VM you can:
* Active Google Cloud Shell
 `gcloud compute --project "cloudbenchmark-195717" ssh --zone "us-east1-b" "instance-1"`
* Go to Compute Engine > VM Instances and select the SSH button next to the correct VM.

When finished with the VM, logout, press Stop, and then delete.

I then created an identical Instance Template, so that I can re-use this at a later date without manual setup (manual changes can be made from the template if desired).

To spin up an instance from the template: 
* Go to Left Menu > Instance Templates
* Select template. Dots on left > Create VM > edit as you like, or just Create

# MILC

On the VM, run  the same commands as [[here | https://github.com/UCL/CloudProject/wiki/MILC-and-TROVE-on-Azure#milc]]

# Trove

On the VM, run the same commands as [[here | https://github.com/UCL/CloudProject/wiki/MILC-and-TROVE-on-Azure#trove]]

# Singularity
To run a Singularity image of MILC/TROVE on GCP:

Create a VM from the template (instance-template-1) above, and name it instance-template-singularity.
```
sudo yum install wget tar gzip make gcc
VERSION=2.4.5
wget https://github.com/singularityware/singularity/releases/download/$VERSION/singularity-$VERSION.tar.gz
tar xvf singularity-$VERSION.tar.gz
tar xvf singularity-$VERSION.tar.gz
cd singularity-$VERSION
./configure --prefix=/usr/local
make
sudo make install
```
## MILC
For MILC, run
```
singularity pull --name spco-singularity-recipes-milc-intel.simg shub://spco/singularity-recipes:milc-intel
singularity run spco-singularity-recipes-milc-intel.simg 
```

## TROVE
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
│   └── file1.inp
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