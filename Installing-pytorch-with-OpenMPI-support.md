As per the README, install the dependencies, you'll need anaconda, CUDA, CuDNN as well.


```
export CMAKE_PREFIX_PATH="$(dirname $(which conda))/../" # [anaconda root directory]

# Install basic dependencies
conda install numpy pyyaml mkl mkl-include setuptools cmake cffi typing
conda install -c mingfeima mkldnn

# Add LAPACK support for the GPU
conda install -c pytorch magma-cuda92 # or [magma-cuda80 | magma-cuda91] depending on your cuda version
```

If you get a gcc error because your compiler is too new, run this
```
conda install gcc libgcc
```

Install openmpi, which should link automatically by runnning
```
conda install -c conda-forge openmpi
```