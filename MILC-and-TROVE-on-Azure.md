To run MILC or TROVE on a single-node setup on Azure:

Initial setup required registering at least
* Microsoft.Network
* Microsoft.Compute
* Microsoft.Batch

via the Azure Portal - attempts via PowerShell didn't work.

* Create a Resource >
* Compute >
* Red Hat Enterprise Linux 7.2 >
* Set Name and User name
* Provide public key
* Set Resource Group > Use existing=Cloudbenchmark
* Location=East US
* OK
* Select D32S_V3 Standard
* Leave all Settings as is
* Create

Wait for resource to spin up...

Get ssh address from the resource's Portal page. SSH in with username@ip.

# MILC

SCP the files `./qla_bench-qla-1.7.1-f3` and `./qla_bench-qla-1.7.1-d3` from a version of MILC compiled on COSMA or another system with `-static-intel -qopenmp-link=static -static` - ideally reuse the instructions at [[MILC-on-COSMA]].

Run `./qla_bench-qla-1.7.1-f3` and `./qla_bench-qla-1.7.1-d3`
