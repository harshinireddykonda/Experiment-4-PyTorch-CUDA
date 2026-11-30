# Experiment 4: Project Repository, Git Workflow and PyTorch–CUDA Development Environment Setup

## Student Details

- **Name:** REDDYKONDA HARSHINI
- **Roll Number:** 2510080019
- **Experiment Number:** 4
- **Subject:** Deep Learning Lab

---

## 1. Aim

To create and manage a deep learning project repository using Git and GitHub, configure a PyTorch development environment with CUDA support, and perform GPU-based tensor computations to compare CPU and GPU performance.

## 2. Objectives

- To understand project repository management using Git and GitHub.
- To perform Git operations such as initialization, staging, committing, pushing and pulling.
- To configure and verify the PyTorch development environment.
- To check CUDA availability and identify the GPU device.
- To perform tensor operations using CPU and GPU.
- To measure CPU and GPU execution times.
- To calculate GPU speedup.
- To verify the correctness of CPU and GPU computation results.
- To monitor GPU memory usage.

## 3. Tools and Technologies Used

| Component | Technology |
|---|---|
| Programming Language | Python 3.13.16 |
| Deep Learning Framework | PyTorch 2.11.0+cu130 |
| Numerical Library | NumPy 2.1.3 |
| GPU Computing | CUDA 13.0 |
| GPU Device | NVIDIA Tesla T4 |
| Version Control | Git |
| Repository Hosting | GitHub |
| Development Environment | Kaggle Notebook |
| Operating System | Windows / Kaggle Linux Environment |

## 4. Project Repository Structure

```text
Experiment-4-PyTorch-CUDA/
│
├── dataset/
│
├── models/
│
├── notebooks/
│   └── Experiment_4_PyTorch_CUDA.ipynb
│
├── results/
│
├── train.py
├── inference.py
├── requirements.txt
├── README.md
└── .gitignore
```

### Description of Files and Directories

- **dataset/** – Stores dataset files used for deep learning experiments.
- **models/** – Stores model-related files.
- **notebooks/** – Contains the Kaggle experiment notebook.
- **results/** – Stores experiment outputs and results.
- **train.py** – Python file for model training.
- **inference.py** – Python file for model inference.
- **requirements.txt** – Contains project dependencies.
- **README.md** – Provides project documentation.
- **.gitignore** – Specifies files and folders that Git should ignore.

## 5. Part A: Git and GitHub Repository Management

Git was used to manage the project repository and GitHub was used to host the project online.

### Git Commands Used

**Initialize the repository:**
```bash
git init
```

**Check repository status:**
```bash
git status
```

**Add project files:**
```bash
git add .
```

**Commit changes:**
```bash
git commit -m "Complete Deep Learning Experiment 4"
```

**Rename the branch:**
```bash
git branch -M main
```

**Connect the GitHub repository:**
```bash
git remote add origin https://github.com/harshinireddykonda/Experiment-4-PyTorch-CUDA.git
```

**Push files to GitHub:**
```bash
git push -u origin main
```

**Pull the latest changes:**
```bash
git pull origin main
```

### GitHub Repository

**Repository Link:**  
https://github.com/harshinireddykonda/Experiment-4-PyTorch-CUDA

## 6. Part B: PyTorch and CUDA Environment Setup

PyTorch was used to perform tensor computations. CUDA availability was checked to verify GPU access.

### Environment Verification Output

```text
PyTorch Version: 2.11.0+cu130
CUDA Available: True
GPU Name: Tesla T4
CUDA Version: 13.0
```

The NVIDIA Tesla T4 GPU was successfully detected by PyTorch.

### CPU Tensor Computation

A matrix multiplication operation was performed using CPU tensors.

**Matrix size:** 1000 × 1000

```text
CPU computation completed.
CPU Result Shape: torch.Size([1000, 1000])
```

### GPU Tensor Computation

The same matrix multiplication operation was performed using GPU tensors.

```text
GPU computation completed.
GPU Result Shape: torch.Size([1000, 1000])
```

### CPU and GPU Result Verification

The `torch.allclose()` function was used to compare the CPU and GPU computation results.

```python
result_check = torch.allclose(
    C_cpu,
    C_gpu.cpu(),
    rtol=1e-3,
    atol=1e-3
)

print("CPU and GPU Results Match:", result_check)
```

**Output:**
```text
CPU and GPU Results Match: True
```

This confirms that the CPU and GPU computations produced numerically matching results within the specified tolerance.

## 7. Performance Evaluation

CPU and GPU execution times were measured for matrix multiplication using PyTorch.

### Execution Time Results

| Parameter | Measured Value |
|---|---:|
| CPU Execution Time | 0.07564878 seconds |
| GPU Execution Time | 0.00598717 seconds |
| GPU Speedup | 12.64× |
| CPU and GPU Results Match | True |

### Speedup Calculation

The speedup is calculated using:

**Speedup = CPU Execution Time / GPU Execution Time**

Substituting the measured values:

**Speedup = 0.07564878463745117 / 0.0059871673583984375**

**Speedup = 12.6352 ≈ 12.64×**

### Performance Analysis

- CPU execution took approximately 0.07565 seconds.
- GPU execution took approximately 0.00599 seconds.
- The GPU completed the measured computation approximately 12.64 times faster than the CPU.
- Both CPU and GPU computation results matched successfully.

The experiment demonstrates the performance advantage of GPU-based parallel computation for this matrix multiplication workload.

## 8. GPU Memory Usage

GPU memory usage was checked using PyTorch CUDA memory functions.

**Output:**

```text
GPU Name: Tesla T4
Allocated GPU Memory: 56.55517578125 MB
Reserved GPU Memory: 68.0 MB
```

### Memory Analysis

- **Allocated GPU Memory:** 56.56 MB
- **Reserved GPU Memory:** 68.00 MB

Allocated memory represents memory currently occupied by PyTorch tensors, while reserved memory represents memory managed by PyTorch's caching allocator.

## 9. Software Version Details

The following software versions were verified during the experiment.

| Component | Version |
|---|---|
| Python | 3.13.16 |
| PyTorch | 2.11.0+cu130 |
| NumPy | 2.1.3 |
| CUDA | 13.0 |
| GPU | NVIDIA Tesla T4 |

The `requirements.txt` file was also generated successfully.

## 10. Result

The Deep Learning Experiment 4 was successfully completed.

A project repository was created and uploaded to GitHub using Git. The PyTorch environment was configured and CUDA availability was verified successfully. Matrix multiplication was performed on both CPU and GPU using PyTorch.

The CPU execution time was 0.07564878 seconds, whereas the GPU execution time was 0.00598717 seconds. A GPU speedup of approximately 12.64× was achieved. The CPU and GPU computation results were verified and matched successfully.

## 11. Conclusion

This experiment provided practical knowledge of Git and GitHub repository management and PyTorch-based GPU computing. CUDA was successfully detected, and tensor computations were performed on both CPU and GPU.

The performance comparison demonstrated that the NVIDIA Tesla T4 GPU completed the tested matrix multiplication workload approximately 12.64 times faster than the CPU. The matching computation results confirmed the correctness of the operations within the selected numerical tolerance.

Thus, the objectives of project repository management, CUDA environment verification, GPU computation, and CPU-GPU performance comparison were successfully achieved.

---

**GitHub Repository:**  
https://github.com/harshinireddykonda/Experiment-4-PyTorch-CUDA

**Experiment Notebook:**  
https://github.com/harshinireddykonda/Experiment-4-PyTorch-CUDA/blob/main/notebooks/Experiment_4_PyTorch_CUDA.ipynb