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
* Select F32s_v2 Standard (Skylake) or D32S_V3 Standard (Haswell)
* Leave all Settings as is
* Create

Wait for resource to spin up...

Get ssh address from the resource's Portal page. SSH in with username@ip.

# MILC

On the VM, run
```
scp sc676@alice2.le.ac.uk:MILCmk-v1/qla_bench-qla* .
export OMP_NUM_THREADS=16
./qla_bench-qla-1.7.1-f3
./qla_bench-qla-1.7.1-d3
```
to scp the compiled binaries from ALICE2 and run them. These binaries should be from a version of MILC compiled on COSMA or another system with `-static-intel -qopenmp-link=static -static` - ideally reuse the instructions at [[MILC-and-TROVE-on-COSMA]].

# TROVE

On the VM, run 
```
scp sc676@alice2.le.ac.uk:dirac/uol_dirac25x.tar.gz .
tar zxf uol_dirac25x.tar.gz
cd Dirac_Benchmarks/TROVE_Benchmark/TROVE
```
SCP compiled versions of the code from elsewhere e.g.
```
scp sc676@alice2.le.ac.uk:dirac/Dirac_Benchmarks/TROVE_Benchmark/TROVE/trove_m\{SSE4_2,AVX,AVX2\}.x .
```
Edit the scripts to only run 8 and 16-thread tests:
```
cd ..
sed -i '9s/.*/THREAD_LIST="16 8"/' run_trove.sh
sed -i '8s/.*/CPN=16/' run_trove_numa.sh
```
Run tests:
```
export OMP_NUM_THREADS=16
./run_trove.sh
./run_trove_numa.sh
```