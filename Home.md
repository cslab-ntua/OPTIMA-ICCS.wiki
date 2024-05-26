Welcome to the OPTIMA-ICCS wiki!

# OOPS Library
The OOPS Library is a set of linear algebra functions implemented and optimized for execution on Alveo High Performance Compute Cards / Data center accelerator Cards

The below list contains each implemented kernel of OOPS library along with a sort description.
All kernels support **single precision floating point** data type   
Some kernels have limitations regarding their supported data formats and execution.
These limitation are refereed along with each kernel

***

## BLAS (Basic Linear Algebra Subprograms)
## L1

* asum -> _sum of absolute values_ 
    * N must be ..
* axpy -> _y = a*x + y_ 
* copy -> _copy x into y_
* ddot -> _dot product with extended precision accumulation_
* dot -> _dot product_
* iamax -> _index of max abs value_
* iamin -> _index of min abs value_
* nrm2 -> _Euclidean Norm_
* rot -> _setup Givens rotation_
* rotm -> _setup modified Givens rotation_
* scal -> _x = a*x_
* swap -> _swap x and y_

## L2
* gbmv -> _banded matrix vector multiply_
* gemv -> _matrix vector multiply_
* gemv_new -> _matrix vector multiply_
* sbmv -> _symmetric banded matrix vector multiply_
* spmv -> _symmetric packed matrix vector multiply_
* symv -> _symmetric matrix vector multiply_
* tbmv -> _triangular banded matrix vector multiply_
* tbsv -> _solving triangular banded matrix problems_
* tpmv -> _triangular packed matrix vector multiply_
* tpsv -> _solving triangular packed matrix problems_
* trmv -> _triangular matrix vector multiply_
* trsv -> _solving triangular matrix problems_

## L3
* gemm -> _matrix matrix multiply_
* symm -> _symmetric matrix matrix multiply_
* trmm -> _triangular matrix matrix multiply_
* trsm -> _solving triangular matrix with multiple right hand sides_

## SpMV

## CAE


***

The project structure is as follows

# host folder
Contains host code for each kernel (workload generation, preparation/collection of data to/from the FPGA and verification of the results)

# kernel folder 
Contains HW kernels for different OOPS functions.
  
# kernel_config_files folder
Contains cfg files required for kernels (during compilation of kernel code, system synthesis and packaging)

# template_project folder
Contains a generic template project, that can be used to test all the kernels. The template project structure must not be changed in order for the building scripts to work properly.

***

# How to use the template project to test the kernels
## Initial configuration
1. Clone the main branch OPTIMA-ICCS repository 
    - This can be done from the main page of the [repository](https://github.com/cslab-ntua/OPTIMA-ICCS/tree/main) 
2. Navigate to the root of template project directory

        cd your_path_to_git_repo/OPTIMA-ICCS/template_project/

3. Open the make_script.sh with a text editor
4. Navigate to _line 64_ and change the XILINX variables according to you system setup

        export XILINX_XRT=/opt/xilinx/xrt
        export XILINX_VIVADO=/opt/Xilinx/Vivado/2022.1/
        export XILINX_VITIS=/opt/Xilinx/Vitis/2022.1/
        export XILINX_VITIS_HLS=/opt/Xilinx/Vitis_HLS/2022.1/

## Testing kernels
1. Navigate to the root of template project directory

        cd your_path_to_git_repo/OPTIMA-ICCS/template_project/

2. Use the copy_files.sh script in order to copy into the template_project the kernel for testing. You can change the "kernel_name" with the desired kernel from the [list](https://github.com/cslab-ntua/OPTIMA-ICCS/wiki/Home/wiki#l1)

        bash copy_files.sh -k="kernel_name"

3. Execute the make_scirpt.sh with the desired arguments.
    - \-k=\* or --kernel=\*   : specify the "kernel_name"
    - \-c=\* or --cus=\*      : specify the number of CUs depending on the kernel implementation. You can check the supported numbers of CUs for a specific kernel by navigating to the corresponding directory inside the [kernel_config_files](https://github.com/cslab-ntua/OPTIMA-ICCS/tree/main/kernel_config_files) directory. The supported number of CUs for each kernel is also referred on the .cfg files name 
    - \-p=\* or --platform=\* : specify the platform. Could be either "u55" or "u280". The default setting is "u55"
    - \-t=\* or --target=\*   : specify the target for building the project. Could be "Emulation-SW", "Emulation-HW" or "Hardware". The default value is "Emulation-SW"

        




