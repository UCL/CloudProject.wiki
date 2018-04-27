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
TROVE causes us problems when trying to run it in Singularity: please see writeup on the [[csd3cpu page | MILC-and-TROVE-on-csd3cpu-(singularity)]]