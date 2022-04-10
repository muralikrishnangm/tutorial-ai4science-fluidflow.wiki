**Installation instructions for various ML software used for running the [miniWeatherML](https://github.com/mrnorman/miniWeatherML.git) app type climate problems**

**By MGM, ORNL**


# Table of contents
* [Setting up Python for ML](#Python_for_ML)
* [Pytorch installation on `thatchroof`](#Pytorch_Thatchroof)
* [Installing PyTorch C++ distribution](#Pytorch_Cpp)


# Setting up Python for ML <a name="Python_for_ML"></a>

* Date Added: 15 October 2020

## General setup
* Follow instructions in:
https://machinelearningmastery.com/setup-python-environment-machine-learning-deep-learning-anaconda/

## Useful Modules:

* Data analysis
    * NetCFD
    ```Shell
    pip install netCDF4
    ```
    * Custom plotting style
        * Find your matplotlib configuration directory from Python:
        ```Python
        import matplotlib as mpl
        mpl.get_configdir()
        ```
        * Place your `style_mgm.mplstyl` file in the directory:
        ```Shell
        <path to config directory>/.matplotlib/stylelib/
        ```
* PyTorch
    * NAdam: https://facebookresearch.github.io/qhoptim/pyt.html#qhoptim.pyt.QHAdam.from_nadam
    ```Shell
    pip install qhoptim
    ```
[Back to Top](#table-of-contents)

# Pytorch installation on your local machine <a name="Pytorch_Thatchroof"></a>
* Date Added: 9 October 2020

## Prerequisites

* Install from source if CUDA capability is less than `cc37` (August 19, 2020).

* Install `cuDNN`.

* Remove existing installation of pytorch, torchvision:
    ```Shell
    conda uninstall -y pytorch
    pip uninstall -y torch
    pip uninstall -y torch
    pip uninstall -y torch
    ```

## Steps
* Reference: https://github.com/pytorch/pytorch#from-source
1. Install the dependencies: 
    ```Shell
    conda install numpy ninja pyyaml mkl mkl-include setuptools cmake cffi typing_extensions future six requests
    conda install -c pytorch magma-cuda101
    ```
  
2. Get the PyTorch Source:
    ```Shell
    git clone --recursive https://github.com/pytorch/pytorch
    cd pytorch
    git submodule sync
    git submodule update --init --recursive
    ```

3. Install PyTorch:
    ```Shell
    export CMAKE_PREFIX_PATH=${CONDA_PREFIX:-"$(dirname $(which conda))/../"}
    python setup.py install
    ```

3. Come out of the pytorch directory to run python and validate the installation:
    ```Shell
    cd ..
    python -m torch.utils.collect_env
    python
    ```
    ```Python
    import torch
    print(torch.cuda.current_device()) # This should show if `cuda` is enabled
    cuda = torch.device('cuda')
    a = torch.tensor([1., 2.], device=cuda)
    print(a)
    ```
[Back to Top](#table-of-contents)

# Installing PyTorch C++ distribution <a name="Pytorch_Cpp"></a>

* Date Added: 9 October 2020

* Reference: https://pytorch.org/tutorials/advanced/cpp_export.html#step-3-loading-your-script-module-in-c

1. Download distribution by selecting libtorch links in: https://pytorch.org/get-started/locally/

2. Copy `libtorch` folder to your working directory

3.	Make a sample cpp code to call a tensor (called example-app.cpp)
    ```C++
    #include <torch/torch.h>
    #include <iostream>

    int main() {
      torch::Tensor tensor = torch::rand({2, 3});
      std::cout << tensor << std::endl;
    }
    ```

4. Make a `CMakeLists.txt` file:
    ```Text
    cmake_minimum_required(VERSION 3.0 FATAL_ERROR)
    project(example-app)

    find_package(Torch REQUIRED)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${TORCH_CXX_FLAGS}")
    INCLUDE_DIRECTORIES(/usr/local/Cellar/netcdf/4.7.4_1/include)
    LINK_DIRECTORIES(/usr/local/Cellar/netcdf/4.7.4_1/lib)

    add_executable(example-app example-app.cpp)
    target_link_libraries(example-app "${TORCH_LIBRARIES}" netcdf-cxx4 netcdf)
    set_property(TARGET example-app PROPERTY CXX_STANDARD 14)
    ```
    * `NetCDF` directories, libraries are optional
    * Replace `example-app.cpp` with the name of your `.cpp` file
    * Check `CXX_STANDARD` for latest from pytorch: https://pytorch.org/cppdocs/installing.html

5. Run to following commands in working directory:
   ```Shell
   mkdir build
   cd build
   cmake -DCMAKE_PREFIX_PATH=$PWD/../libtorch ..
   cmake --build . --config Release
   ```
   * This should generate the output file example-app

6. Run the output file from build directory:
   ```Shell
   ./example-app
   ```
[Back to Top](#table-of-contents)