Assuming COSMA account setup is complete (e.g. as in [SWIFT-and-Gadget-on-cosma](https://github.com/UCL/CloudProject/wiki/SWIFT-and-Gadget-on-cosma)), a working compilation of MILC (Intel CC 2017, AVX, static Intel and OMP linking, IPO, -fast) can be achieved on COSMA with the following:

```
cd ~
wget https://asc.llnl.gov/CORAL-benchmarks/Micro/MILCmk-v1.tar.bz2 .
tar xvjf MILCmk-v1.tar.bz2
cd MILCmk-v1
sed -i '1s/.*/CC = icc/' Makefile
sed -i '3s/.*/COPT = -O3 -xAVX -static-intel -qopenmp-link=static -static -ipo -fast/' Makefile
sed -i '4s/.*/OMP = -qopenmp/' Makefile
sed -i '8s/.*/CFLAGSA = -restrict -std=c99/' Makefile
module unload intel_comp/c5/2015
module load intel_comp/c5/2017
make
cat > submit.lsf.sh << EOF
#!/bin/tcsh
#BSUB -P ds006
#BSUB -q cosma5
#BSUB -W 10
#BSUB -n 16
#BSUB -J MILC-Benchmark
#BSUB -o ./MILC_Benchmark.log
#BSUB -e ./MILC_Benchmark.err
#BSUB -M 1000000
#BSUB -x 
setenv OMP_NUM_THREADS 16
./qla_bench-qla-1.7.1-f3
./qla_bench-qla-1.7.1-d3
EOF
bsub < submit.lsf.sh
```