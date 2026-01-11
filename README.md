# NVIDIA GPU, CUDA, and cuDNN Installation Guide

A comprehensive guide for setting up NVIDIA GPU support with CUDA, cuDNN, and PyTorch on Windows.

## Prerequisites

- NVIDIA GPU (check compatibility at [NVIDIA's official site](https://developer.nvidia.com/cuda-gpus))
- Windows 10/11 (64-bit)
- Administrator privileges

---

## Installation Steps

### Step 1: Install NVIDIA Graphics Driver

1. Visit [NVIDIA Driver Downloads](https://www.nvidia.com/en-us/drivers/)
2. Select your GPU model and operating system
3. Download and install the latest driver
4. Restart your computer after installation

**Verify Installation:**
- Open Command Prompt and run: `nvidia-smi`
- You should see your GPU information displayed

---

### Step 2: Install Visual Studio C++ Build Tools

CUDA requires Microsoft Visual C++ compiler and build tools.

1. Download [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/)
2. Run the installer and select **"Desktop development with C++"**

#### ✅ Required Components (KEEP CHECKED):

Under the "Desktop development with C++" workload:

**Included (leave as default):**
- ✅ C++ core desktop features

**Optional (manually check these):**
- ✅ MSVC v143 - VS 2022 C++ x64/x86 build tools (Latest)
- ✅ Just-In-Time debugger
- ✅ C++ CMake tools for Windows
- ✅ Windows 11 SDK (10.0.26100.0) or Windows 10 SDK (10.0.xxxxx.0)
  - *Note: Keep only ONE SDK version checked*

#### ❌ Not Required (UNCHECK to save space):

- ❌ C++ ATL for latest build tools
- ❌ C++ MFC for latest build tools
- ❌ C++ Build Insights
- ❌ C++ profiling tools
- ❌ Test Adapter for Boost.Test
- ❌ Test Adapter for Google Test
- ❌ IntelliCode
- ❌ MSVC AddressSanitizer
- ❌ vcpkg package manager
- ❌ GitHub Copilot
- ❌ Incredibuild - Build Acceleration
- ❌ C++/CLI support
- ❌ C++ Clang tools for Windows
- ❌ JavaScript diagnostics
- ❌ Older MSVC versions (v142, v141, v140)
- ❌ Live Share

**Installation Size:** ~6-8 GB (with minimal components) vs ~20+ GB (with all components)

3. Complete the installation (may take 15-30 minutes)
4. Restart your computer if prompted

---

### Step 3: Install Anaconda or Miniconda

Anaconda provides Python environment management, essential for isolating your ML/AI projects.

**Option A: Anaconda (Recommended for beginners)**
- Download from [Anaconda Downloads](https://www.anaconda.com/download/success)
- Full package with many pre-installed libraries (~3 GB)

**Option B: Miniconda (Lightweight)**
- Download from [Miniconda](https://docs.conda.io/en/latest/miniconda.html)
- Minimal installer (~50 MB), install packages as needed

Install with default settings and add Anaconda/Miniconda to your PATH when prompted.

---

### Step 4: Install CUDA Toolkit

**⚠️ IMPORTANT:** Before installing, check PyTorch compatibility!

#### 4.1 Check PyTorch's Supported CUDA Version

1. Visit [PyTorch Get Started](https://pytorch.org/get-started/locally/)
2. Look at the **"Compute Platform"** dropdown
3. Note the latest CUDA version supported (e.g., CUDA 12.4, 12.1, 11.8)

#### 4.2 Download and Install CUDA Toolkit

1. Go to [CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive)
2. Select the CUDA version that matches PyTorch's support
   - Example: If PyTorch supports CUDA 12.4, download CUDA Toolkit 12.4
3. Download the installer for Windows
4. Run the installer:
   - Choose **"Custom"** installation
   - Keep all components selected (Driver, Toolkit, Samples, Documentation)
5. Complete installation

**Default Installation Path:** `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.x`

**Verify Installation:**
```bash
nvcc --version
```

---

### Step 5: Install cuDNN

cuDNN (CUDA Deep Neural Network library) accelerates deep learning frameworks.

#### 5.1 Download cuDNN

1. Visit [cuDNN Archive](https://developer.nvidia.com/rdp/cudnn-archive)
2. **Select the cuDNN version that matches your CUDA version**
   - Example: For CUDA 12.4, download cuDNN 8.x or 9.x for CUDA 12.x
3. You'll need to create/login to an NVIDIA Developer account (free)
4. Download the ZIP file for Windows

#### 5.2 Install cuDNN (Manual File Copy)

1. Extract the downloaded ZIP file
2. You'll see three folders: `bin`, `include`, and `lib`
3. Copy files to your CUDA installation directory:

**Source (extracted cuDNN)** → **Destination (CUDA installation)**

```
cudnn-windows-x86_64-x.x.x\bin\*.dll
→ C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.x\bin\

cudnn-windows-x86_64-x.x.x\include\*.h
→ C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.x\include\

cudnn-windows-x86_64-x.x.x\lib\*.lib
→ C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.x\lib\x64\
```

**Note:** Replace `v12.x` with your actual CUDA version (e.g., `v12.4`, `v11.8`)

---

### Step 6: Install PyTorch

#### 6.1 Create a Conda Environment (Recommended)

```bash
# Create a new environment (replace 'myenv' with your preferred name)
conda create -n myenv python=3.11
conda activate myenv
```

#### 6.2 Install PyTorch

**For Most GPUs (Stable Release):**

Visit [PyTorch Get Started](https://pytorch.org/get-started/locally/) and use the selector to generate your install command.

Example for CUDA 12.4:
```bash
conda install pytorch torchvision torchaudio pytorch-cuda=12.4 -c pytorch -c nvidia
```

**For Very New GPUs (RTX 50-series, etc.):**

If you have a cutting-edge GPU (like RTX 5060 Ti, 5070, 5080, 5090), you may need the nightly build:

```bash
conda install pytorch torchvision torchaudio pytorch-cuda=12.4 -c pytorch-nightly -c nvidia
```

**Why nightly?** 
- New GPUs have newer compute capabilities (e.g., `sm_120` for RTX 50-series)
- Stable PyTorch may not yet support these architectures
- Nightly builds include the latest GPU support

---

### Step 7: Verify Installation

#### 7.1 Check CUDA Availability

Open Python in your conda environment:

```bash
conda activate myenv
python
```

Run this code:

```python
import torch

print("PyTorch version:", torch.__version__)
print("CUDA available:", torch.cuda.is_available())
print("CUDA version:", torch.version.cuda)
print("Number of GPUs:", torch.cuda.device_count())

if torch.cuda.is_available():
    print("GPU Name:", torch.cuda.get_device_name(0))
    print("GPU Compute Capability:", torch.cuda.get_device_capability(0))
```

**Expected Output (Example):**
```
PyTorch version: 2.x.x
CUDA available: True
CUDA version: 12.4
Number of GPUs: 1
GPU Name: NVIDIA GeForce RTX 5060 Ti
GPU Compute Capability: (12, 0)
```

#### 7.2 Test GPU Usage

```python
import torch

device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print('Using device:', device)

# Create a tensor on GPU
if device.type == 'cuda':
    x = torch.rand(3, 3).to(device)
    print("Tensor on GPU:")
    print(x)
    print("GPU computation successful! ✅")
```

**Expected Output:**
```
Using device: cuda
Tensor on GPU:
tensor([[...]])
GPU computation successful! ✅
```

---

## 🔧 Troubleshooting

### Issue: `torch.cuda.is_available()` returns `False`

**Possible causes:**
1. **Driver mismatch:** Update your NVIDIA driver
2. **CUDA version mismatch:** Ensure PyTorch CUDA version matches installed CUDA
3. **cuDNN not found:** Verify cuDNN files were copied correctly
4. **Environment variables:** Add CUDA to PATH:
   ```
   C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.x\bin
   C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.x\libnvvp
   ```

### Issue: GPU compute capability not supported

**Solution:** Install PyTorch nightly build (see Step 6.2)

### Issue: ImportError or DLL load failed

**Solution:** 
- Reinstall Visual Studio C++ Build Tools
- Ensure all cuDNN files were copied
- Install [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)

---

## 📚 Additional Resources

- [NVIDIA CUDA Documentation](https://docs.nvidia.com/cuda/)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [cuDNN Developer Guide](https://docs.nvidia.com/deeplearning/cudnn/)
- [NVIDIA Developer Forums](https://forums.developer.nvidia.com/)

---

## ⚖️ License

This guide is provided as-is for educational purposes. All referenced software and tools are property of their respective owners (NVIDIA, Microsoft, PyTorch Foundation, etc.).

---

**Last Updated:** January 2026  
**Tested On:** Windows 11, CUDA 12.4, PyTorch 2.x
