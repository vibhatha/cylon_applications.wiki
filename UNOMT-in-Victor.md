# Software Installation

1. All sources: `sandbox/UNOMT`
2. Pytorch Source `sandbox/UNOMT/pytorch_source`
2. Cylon Source `sandbox/UNOMT/cylon_source`

# Notes in Installation

1. Check GCC compiler path (set them manually as CMAKE args) (make sure to load the latest GCC via `module load`)
2. Numpy version must be 1.19.1
3. Install Cyon first and then Pytorch

## How to Install PyTorch

```bash
git clone --recursive https://github.com/pytorch/pytorch
cd pytorch
# if you are updating an existing checkout
git checkout 1.7
git submodule sync
git submodule update --init --recursive
pip3 install mkl
pip3 install mkl_include
pip install pyyaml
export USE_CUDA=0 USE_CUDNN=0 USE_MKLDNN=1
BUILD_TEST=0 BUILD_BINARY=0 USE_MPI=1 python setup.py clean
BUILD_TEST=0 BUILD_BINARY=0 USE_MPI=1 python setup.py install
```

# Set Up Bash Path

```bash
export LD_LIBRARY_PATH=/N/u2/v/vlabeyko/sandbox/UNOMT/cylon_source/cylon/build/arrow/install/lib64:/N/u2/v/vlabeyko/sandbox/UNOMT/cylon_source/cylon/build/lib:$LD_LIBRARY_PATH
```

# Run UNO with Pandas

```bash
git clone git@github.com:vibhatha/Benchmarks.git
git checkout loocv_pandas
python unoMT_baseline_pytorch.py --resp_val_start_epoch 2 --epochs 5
```

# Run with UNO Cylon Pytorch MPI

```bash
git clone git@github.com:vibhatha/Benchmarks.git
git checkout loocv_cylon_torch_dist_mpi
mpirun -n 4 python unoMT_baseline_pytorch.py --resp_val_start_epoch 2 --epochs 5
```

# OPENMPI Configs for IB

```bash
export OMPI_MCA_btl_openib_allow_ib=1
export OMPI_MCA_btl_openib_if_include="mlx4_0:1"
```