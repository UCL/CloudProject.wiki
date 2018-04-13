Assuming COSMA account setup is complete (e.g. as in [SWIFT-and-Gadget-on-cosma](https://github.com/UCL/CloudProject/wiki/SWIFT-and-Gadget-on-cosma)), a working compilation of TROVE (Intel CC 2017, AVX2+AVX+SSE4.2, static Intel and OMP linking) can be achieved on COSMA with the following:

(replace dc-cox1 with user, and scp to the uol_dirac25x.tar.gz will be required)

```
cd /cosma5/scratch/dc-cox1
scp sc676@alice2.le.ac.uk:dirac/uol_dirac25x.tar.gz .
tar zxf uol_dirac25x.tar.gz
cd Dirac_Benchmarks/TROVE_Benchmark/TROVE
module unload intel_comp/c5/2015
module load intel_comp/c5/2017
make VEC=SSE4_2
make VEC=AVX
make VEC=AVX2
cd ..
sed -i '9s/.*/THREAD_LIST="16 8"/' run_trove.sh
sed -i '8s/.*/CPN=16/' run_trove_numa.sh
cat > submit.lsf.sh << EOF
#!/bin/tcsh
#BSUB -P ds006
#BSUB -q cosma5
#BSUB -W 10:00
#BSUB -n 16
#BSUB -J TROVE-Benchmark
#BSUB -o ./TROVE_Benchmark.log
#BSUB -e ./TROVE_Benchmark.err
#BSUB -M 100000000
#BSUB -x 
setenv OMP_NUM_THREADS 16
./run_trove.sh
EOF
bsub < submit.lsf.sh
cat > submit_numa.lsf.sh << EOF
#!/bin/tcsh
#BSUB -P ds006
#BSUB -q cosma5
#BSUB -W 10:00
#BSUB -n 16
#BSUB -J TROVE-numa-Benchmark
#BSUB -o ./TROVE_numa_Benchmark.log
#BSUB -e ./TROVE_numa_Benchmark.err
#BSUB -M 100000000
#BSUB -x 
setenv OMP_NUM_THREADS 16
./run_trove_numa.sh
EOF
bsub < submit_numa.lsf.sh
```

This submits two whole-node jobs - one to explore the AVX2-AVX-SSE4.2 and 8-16 thread count space, and another to explore the effect of NUMA functionality.