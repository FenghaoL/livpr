# 🚀 LIVPR Environment Setup Guide (Bulletproof Edition)

> **⚠️ CRITICAL ENVIRONMENT WARNING**
> This project contains heavily customized C++ core extensions (DROID-SLAM / Lietorch) that strictly depend on the specific combination of **PyTorch 1.13.1 + CUDA 11.7 + NumPy 1.x**. 
>
> **NEVER run `pip install <package_name>` blindly!** Installing the latest packages will trigger `pip` to automatically upgrade PyTorch to 2.x or NumPy to 2.0, which will instantly destroy the entire C++ compilation environment. Please execute the following steps **strictly line by line**.

## 🛠️ Step 1: Create a Pure Conda Sandbox Environment
We will isolate the C++ compiler (GCC 11) and the CUDA toolchain completely within the Conda environment to avoid conflicts with the host system.

```bash
# 1. Create and activate the base environment
conda create -n livpr python=3.10 -y
conda activate livpr

# 2. Install the underlying build toolchain (GCC & CUDA)
conda install -c conda-forge gcc_linux-64=11.4.0 gxx_linux-64=11.4.0 ninja -y
conda install -c nvidia cuda-toolkit=11.7.1 "cuda-nvcc=11.7.*" "cuda-cccl=11.7.*" -y
```

## 🧱 Step 2: Configure Persistent Env Variables & NVIDIA Bug Patch
To prevent the Conda environment compiler from losing track of dynamic libraries, and to fix a known header file bug in the official NVIDIA CUDA 11.7 package, run the following script. (It will automatically take effect every time you `conda activate livpr`).

```bash
# Create the auto-activate directory
mkdir -p $CONDA_PREFIX/etc/conda/activate.d

# Write environment variables to the startup script
echo 'export CPATH=$CONDA_PREFIX/include:$CONDA_PREFIX/targets/x86_64-linux/include:$CPATH' > $CONDA_PREFIX/etc/conda/activate.d/env_vars.sh
echo 'export LIBRARY_PATH=$CONDA_PREFIX/lib:$CONDA_PREFIX/targets/x86_64-linux/lib:$LIBRARY_PATH' >> $CONDA_PREFIX/etc/conda/activate.d/env_vars.sh
echo 'export LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$CONDA_PREFIX/targets/x86_64-linux/lib:$LD_LIBRARY_PATH' >> $CONDA_PREFIX/etc/conda/activate.d/env_vars.sh
echo 'export CUDA_HOME=$CONDA_PREFIX' >> $CONDA_PREFIX/etc/conda/activate.d/env_vars.sh
echo 'export PATH=$CONDA_PREFIX/bin:$PATH' >> $CONDA_PREFIX/etc/conda/activate.d/env_vars.sh

# Grant execution permissions and apply immediately to the current terminal
chmod +x $CONDA_PREFIX/etc/conda/activate.d/env_vars.sh
source $CONDA_PREFIX/etc/conda/activate.d/env_vars.sh

# [CRITICAL PATCH] Fix the undefined SM_90 header bug in the official NVIDIA CUDA 11.7 package
sed -i '1i #define _NV_IF__NV_TARGET_BOOL_NV_PROVIDES_SM_90(...)' $CONDA_PREFIX/targets/x86_64-linux/include/cuda_bf16.hpp
```

## 📦 Step 3: Install Python Dependencies (Strict Version Lock)
This step includes all third-party libraries required for the project with extreme version constraints to prevent the package manager's "dependency hell" and silent upgrades.

```bash
# 1. The Golden Core: Install the absolutely safe PyTorch version
pip install torch==1.13.1+cu117 torchvision==0.14.1+cu117 --extra-index-url [https://download.pytorch.org/whl/cu117](https://download.pytorch.org/whl/cu117)

# 2. The Blockade Layer: Forcefully restrict modules prone to version conflicts
# - numpy<2: Prevents C++ core _ARRAY_API crashes
# - transformers==4.40.0: Compatible with DepthAnything without requiring PyTorch 2.4+
# - pytorch-lightning<=1.9.5: Prevents silent PyTorch upgrades
# - opencv-python<4.9.0: Keeps compatibility with Numpy 1.x
# - torchmetrics<1.0.0: Prevents silent PyTorch upgrades
pip install "numpy<2" "transformers==4.40.0" "pytorch-lightning<=1.9.5" "opencv-python<4.9.0" "torchmetrics<1.0.0"

# 3. Component Layer: Install models, data loaders, feature extraction, and 3D rendering tools all at once
pip install faiss-cpu scipy matplotlib tensorboard pytorch-metric-learning prettytable h5py timm open3d

# 4. Special Packages: Download pre-compiled or source packages directly to bypass conflicts
# - torch-scatter: Force download the matching .whl, disable local compilation
pip install torch-scatter==2.1.1 -f [https://data.pyg.org/whl/torch-1.13.1+cu117.html](https://data.pyg.org/whl/torch-1.13.1+cu117.html) --no-index
# - CLIP: Use direct zip link to bypass git clone, preventing interference from env variables
pip install [https://github.com/openai/CLIP/archive/main.zip](https://github.com/openai/CLIP/archive/main.zip)
```

## ⚙️ Step 4: Compile C++ Acceleration Cores
Navigate to the project root directory (`~/workspace/livpr`) and compile the two core modules sequentially. As long as the previous environments and patches are configured correctly, this will succeed smoothly.

```bash
# Enable multi-thread compilation acceleration (Adjust based on your CPU cores)
export MAX_JOBS=4  

# 1. Compile Lietorch (Lie Algebra Core)
cd thirdparty/lietorch
rm -rf build/ dist/ *.egg-info  # Crucial: Clear any failed build caches
python setup.py install

# 2. Compile DROID-SLAM Operator Core
cd ../..
rm -rf build/ dist/ *.egg-info
python setup.py install
```

## 🎯 Step 5: Run the Demo
Before running, please ensure you have fixed two minor omissions in the original author's code:
1. **In `demo.py`:** Add the missing `--datapath` argument to argparse: 
   `parser.add_argument("--datapath", type=str, default=".", help="path to dataset")`
2. **In `droid_slam/droid.py`:** Comment out the line (around line 117) attempting to load local weights from an empty path: 
   `# self.clipvpr_encoder.load_state_dict(...)`

Once confirmed, execute the final command to launch the 3D rendering pipeline:

```bash
conda activate livpr
python demo.py --imagedir=data/abandonedfactory --calib=calib/tartan.txt --stride=2 --reconstruction_path=test/abandoned_test2
```