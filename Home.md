Welcome to the OPTIMA-ICCS wiki!

# OOPS Library
The OOPS Library is a set of BLAS functions implemented for execution on Alveo High Performance Compute Cards / Data center accelerator Cards

The below list contains each implemented kernel of OOPS library.
Some kernels have limitations regarding their execution.
These limitation are refereed below each kernel

## L1

## L2

## L3

## SpMV

## SpMV

The project structure is as follows

# host folder
Contains host code for each kernel (workload generation, preparation/collection of data to/from the FPGA and verification of the results)

# kernel folder 
Contains HW kernels for different BLAS functions.
  

## L1
* 


# kernel_config_files folder
Contains cfg files required for kernels (during compilation of kernel code, system synthesis and packaging)

# template_project folder
Contains a generic template project, that can be used to test all the kernels. Detailed instructions on what needs to be modified for other kernels are in its readme file.


