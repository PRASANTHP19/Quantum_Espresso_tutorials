# Qunatum Espresso Installation and Testing

# Installation

## Things to know before installation

Before installing any software the user should know some basic terms and how the installation works in Linux in this case Ubuntu.

### Terminal

A terminal is command line too which you can use to interact with the operating system with commands when a Application program interface (API where you give predifined commands to the program rather than mouse clicks in a GUI to do various tasks). There is set of already defined command in the command line tool which allows use to do various things in  operating system.

### Some basic commands in terminal]

`cd` - The change directory command change the directory to given location

`cd <directory path>`  eg: `cd /home/opt`

`mkdir` - Make a directory

`mkdir <directory path>`

General configuration script

QE can be installed either in gpu or cpu mode by giving different options to config

for most genaral case with cuds and GPU support and with mpi parellisation we can cofigure with options

```
./configure FC=nvfortran CC=nvc CXX=nvc++ MPIF90=mpif90 --with-cuda=/opt/nvidia/hpc_sdk/Linux_x86_64/24.9/cuda/12.6     --with-cuda-runtime=12.6 --with-cuda-cc=75 --enable-openmp --with-cuda-mpi=yes
```

/usr/local/cuda-12.6

for serial compilation `./configure` will work

## Build Procedure

### Adding path variables for compilation

For  QE to work we need to first install  GPU driver for this go NVIDIA  site and check driver version, then install driver with

```
sudo ubuntu-drivers install nvidia:<560>

** 535 is the version number have to replace with number in nvidia site**
```

after installing drive check if driver is installed with

`nvidia-smi`

if driver is installed properly driver and graphics card info will be displayed.

then set paths to nvidia sdk

export PATH=/opt/nvidia/hpc_sdk/Linux_x86_64/24.9/compilers/bin:$PATH

run

`nvaccelinfo`

we can get cuda version and c compiler verison cc from this

**exported paths in bash will reset after bash restart so add to .bashrc  or specify explicit path in cofiguration script**

export other paths to nvidia hpc sdk

```
export PATH=/opt/nvidia/hpc_sdk/Linux_x86_64/24.9/comm_libs/mpi/bin:$PATH export LD_LIBRARY_PATH=/opt/nvidia/hpc_sdk/Linux_x86_64/24.9/comm_libs/mpi/lib:$LD_LIBRARY_PATH export OMPI_FC=nvfortran export OMPI_CC=nvc export OMPI_CXX=nvc++
```

export these paths by adding it to .bahhrc

```
# NVIDIA HPC SDK compilers
export PATH=/opt/nvidia/hpc_sdk/Linux_x86_64/24.9/compilers/bin:$PATH
export LD_LIBRARY_PATH=/opt/nvidia/hpc_sdk/Linux_x86_64/24.9/compilers/lib:$LD_LIBRARY_PATH

# CUDA toolkit
export PATH=/opt/nvidia/hpc_sdk/Linux_x86_64/24.9/cuda/12.6/bin:$PATH
export LD_LIBRARY_PATH=/opt/nvidia/hpc_sdk/Linux_x86_64/24.9/cuda/12.6/lib64:$LD_LIBRARY_PATH

# MPI libraries and executables
export PATH=/opt/nvidia/hpc_sdk/Linux_x86_64/24.9/comm_libs/mpi/bin:$PATH
export LD_LIBRARY_PATH=:$LD_LIBRARY_PATH
```

### Run configuration script

configure with MPI CUD and OpenMP

./configure FC=nvfortran CC=nvc CXX=nvc++ MPIF90=mpif90     --with-cuda=/opt/nvidia/hpc_sdk/Linux_x86_64/24.9/cuda/12.6     --with-cuda-runtime=12.6     --with-cuda-cc=75     --enable-openmp     --with-cuda-mpi=yes

this script will make the makefile which have directives and sequence for compiling all codes.

### Run make to compile scripts

`make all`

or

`make -j6 all`

for 6 parallel CPU’s or any other number you prefer.

or

`time make -j6 all`

to get compilation time printed after process

wait for compilation to finish

# Testing

## Executing build in test scripts

there is makefile in the test directory just running `make`  will run this makefile and give options.
