This wiki gives the instructions to compile CP2K on ROCM.
## Needed libraries
* Intel MKL
* MPI(openmpi or intelmpi)
* gfortran
* rocm(2.0 and above)
## 1. clone repo 
* git clone https://github.com/xiexiguo/cp2k.git
* git checkout hip-master
* git submodule update --init --recursive 

## 2. edit Makefile
* Edit arch/Linux-x86-64-hip-gfortran-mkl.psmp

* Set MKLROOT to the MKL's path

* Change libmkl_blacs_openmpi_lp64.a to libmkl_blacs_intelmpi_lp64.a if using intelmpi

## 3. make
make ARCH=Linux-x86-64-hip-gfortran-mkl VERSION=psmp
Binary file can be found at exe/Linux-x86-64-hip-gfortran-mkl/cp2k.psmp

## 4. run test
cd tests/QS/benchmark_HFX/LiH/
mpirun -np 16 ../../../../exe/Linux-x86-64-hip-gfortran-mkl/cp2k.psmp input_bulk_B88_3.inp