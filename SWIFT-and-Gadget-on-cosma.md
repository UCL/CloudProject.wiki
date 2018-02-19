1. Register/log into SAFE with project code `ds006`: https://safe.epcc.ed.ac.uk/dirac/signup.jsp
2. Request login account for `cosma`
3. Wait
4. Receive login instructions, including path to data directory (5TB vs 5GB home)
5. Login and run benchmarks. Note:
   1. `cosma` uses LSF
   2. `dc-wood2` is a symlink to my data directory
   3. I'm using `bash`
   4. Lydia helped with this but all errors/omissions are mine!

### [Gadget](https://wwwmpa.mpa-garching.mpg.de/~volker/gadget/):
#### Benchmark_EAGLE_50
````
ssh cosma
cd dc-wood2
curl -k --digest -u benchmark:password https://www.cosma.dur.ac.uk/benchmark/Benchmark_EAGLE_50.tar | tar x
cd L50
(cd Gadget && make clean && make)
cat >submit.lsf.sh <<'EOF'
#BSUB -P ds006
#BSUB -q cosma5
#BSUB -W 72:00
#BSUB -n 512
#BSUB -J Benchmark_EAGLE_50
#BSUB -oo ./Benchmark_EAGLE_50_out.%J
#BSUB -eo ./Benchmark_EAGLE_50_err.%J
#BSUB -N
mpirun -aff=automatic:latency Gadget/P-Gadget3 eagle.param 2 23
EOF
bsub <submit.lsf.sh
````
See `submit.sh` for further options. Simulation can be controlled using `eagle.param`.
#### Benchmark_EAGLE_IO
````
ssh cosma
cd dc-wood2
curl -k --digest -u benchmark:password https://www.cosma.dur.ac.uk/benchmark/Benchmark_EAGLE_IO.tar.gz | tar x
cd L25_io_heavy
(cd Gadget && make clean && make)
cat >submit.lsf.sh <<'EOF'
#BSUB -P ds006
#BSUB -q cosma5
#BSUB -W 72:00
#BSUB -n 512
#BSUB -J Benchmark_EAGLE_IO
#BSUB -oo ./Benchmark_EAGLE_IO_out.%J
#BSUB -eo ./Benchmark_EAGLE_IO_err.%J
#BSUB -N
mpirun -aff=automatic:latency Gadget/P-Gadget3 eagle.param 2 23
EOF
bsub <submit.lsf.sh
````
See `mpi_submit` for further options. Simulation can be controlled using `eagle.param`.
### [SWIFT](http://icc.dur.ac.uk/swift/):
#### SWIFT-Benchmark
````
ssh cosma
cd dc-wood2
curl -k --digest -u benchmark:password https://www.cosma.dur.ac.uk/benchmark/SWIFT-Benchmark.tar.gz | tar xf
cd SWIFT-Benchmark/swiftsim
./autogen.sh && ./configure --disable-doxygen-doc && make
cd examples/EAGLE_25
cat >submit.lsf.sh <<'EOF'
#BSUB -P ds006
#BSUB -q cosma5
#BSUB -W 72:00
#BSUB -n 8
#BSUB -J SWIFT-Benchmark
#BSUB -oo ./SWIFT-Benchmark_out.%J
#BSUB -eo ./SWIFT-Benchmark_err.%J
#BSUB -N
#BSUB -R "span[ptile=1]"
mpirun ../swift_mpi -s -a -t 16 -n 4096 eagle_25.yml
EOF
bsub <submit.lsf.sh
````
See `SWIFT-Benchmark-Script.slurm` for further options (note this is a SLURM submit script). `-n` controls the number of time steps` (try using small number to start with).

### TODO:
1. Figure out if/why `L50` fails with HDF5 error