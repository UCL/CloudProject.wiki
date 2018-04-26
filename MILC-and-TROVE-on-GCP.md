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

On the VM, run (identically to [[here | https://github.com/UCL/CloudProject/wiki/MILC-and-TROVE-on-Azure#milc]])
```
scp sc676@alice2.le.ac.uk:MILCmk-v1/qla_bench-qla* .
./qla_bench-qla-1.7.1-f3
./qla_bench-qla-1.7.1-d3
```
to scp the compiled binaries from ALICE2 and run them.