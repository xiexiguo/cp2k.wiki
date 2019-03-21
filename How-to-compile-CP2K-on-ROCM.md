# 1. clone repo 
git clone https://github.com/xiexiguo/cp2k.git

git checkout hip-master

git 

# 2. edit Makefile
* edit arch/Linux-x86-64-hip-gfortran-mkl.psmp

* set MKLROOT to the MKL's path

* change libmkl_blacs_openmpi_lp64.a to libmkl_blacs_intelmpi_lp64.a if using intelmpi

# 3. make