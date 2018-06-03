Cyclecloud and elasticluster were tried to build a Cluster on GCP.

## Cyclecloud

Unsuccessful as I didn't manage to [add an image](https://docs.cyclecomputing.com/administrator-guide-v6.8.1/image_reference) on GCP to the cluster template.

## Elasticluster

Using elasticluster with an addition to their playbook [#564](https://github.com/gc3-uzh-ch/elasticluster/pull/564) I'v managed to get a cluster running with Grid on it:

On a folder named `config.d` I've added a `elasticluster_google.conf` with the following:
```config
[cloud/google]
provider=google
gce_client_id=<id>
gce_client_secret=<secret>
gce_project_id=<project_id>
zone=europe-west4-b

[login/google]
image_user=<your_user>
image_sudo=yes
user_key_name=elasticluster
# You can generate the keypair with the command: `gcloud compute config-ssh`
user_key_private=~/.ssh/id_rsa
user_key_public=~/.ssh/id_rsa.pub

[setup/slurm]
provider=ansible
frontend_groups=slurm_master
compute_groups=slurm_worker
# `submit` nodes are normally not used but are available if
# you want to load-balance SSH access to the cluster
submit_groups=slurm_submit,glusterfs_client

# install NIS/YP to manage cluster users
global_var_multiuser_cluster=yes

[cluster/slurm-on-gce]
setup=slurm
frontend_nodes=1
compute_nodes=4
ssh_to=frontend
login=google
cloud=google
security_group=default
flavor=n1-standard-1
image_id=centos-7-v20180516

[cluster/slurm-on-gce/compute]
flavor=n1-standard-16

```

Then to run create the cluster, from the directory where `config.d` resides:
```bash
elasticluster -c config start slurm-on-gce # run it again if not all nodes were created succesfuly
elasticluster -c config ssh slurm-on-gce 
```

### Installing Grid
```bash
tmux new -s grid
module load mpi/openmpi3 compilers/gcc7
git clone https://github.com/paboyle/Grid.git
cd Grid
./bootstrap.sh
mkdir build; cd build
```

Then the compilation process:

```bash
../configure --enable-precision=single --enable-simd=AVX512 --enable-comms=mpi3 CXX=mpicxx
make
```

This failed, as suggested in the docs `AVX512` is changed to `AVX2`

```bash
CXXFLAGS='-lrt' ../configure --enable-precision=single --enable-simd=AVX2 --enable-comms=mpi3 CXX=mpicxx
make; make check
```

The check failed with:
```
--------------------------------------------------------------------------
    As of version 3.0.0, the "sm" BTL is no longer available in Open MPI.
    
    Efficient, high-speed same-node shared memory communication support in
    Open MPI is available in the "vader" BTL.  To use the vader BTL, you
    can re-run your job with:
    
        mpirun --mca btl vader,self,... your_mpi_application
--------------------------------------------------------------------------
```

Therefore, when running a benchmark this is used:
```bash
#!/bin/bash

#SBATCH --nodes=2
#SBATCH --ntasks-per-node=16
#SBATCH --time=10:00:00
#SBATCH --job-name=GridITT
    
mpirun -n 2  --mca btl vader,self Benchmark_ITT --mpi 2.1.1.1 --shm 1024
```

Other jobs with larger number of nodes have failed. MPI not configured properly??