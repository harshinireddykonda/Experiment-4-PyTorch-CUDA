
# Experiment 4: Project Repository, Git Workflow and PyTorch–CUDA Development Environment Setup

## Student Details

- **Name:** REDDYKONDA HARSHINI
- **Roll No:** 2510080019
- **Experiment:** 4
- **Subject:** Deep Learning Lab

## Aim

To create and manage a deep learning project repository using Git and GitHub, configure a PyTorch development environment with CUDA support, and perform GPU-based tensor computations.

## Objectives

- Create and manage a project repository using Git and GitHub.
- Understand Git commands such as add, commit, push and pull.
- Configure and verify the PyTorch environment.
- Check CUDA availability and GPU information.
- Perform tensor computations on CPU and GPU.
- Compare CPU and GPU execution time.
- Verify the correctness of CPU and GPU results.

## Tools and Technologies Used

- Python
- PyTorch
- NumPy
- CUDA
- Git
- GitHub
- Kaggle Notebook
- Jupyter Notebook

## Project Structure

```text
Experiment-4-PyTorch-CUDA/
│
├── notebooks/
│   └── Experiment_4_PyTorch_CUDA.ipynb
│
├── dataset/
├── models/
├── results/
│
├── train.py
├── inference.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Implementation

### Part A: Git and GitHub Workflow

1. Installed and verified Git.
2. Created the project directory and required files.
3. Initialized the local Git repository.
4. Added project files using `git add`.
5. Committed changes using `git commit`.
6. Connected the local repository to GitHub.
7. Uploaded the project using `git push`.

### Part B: PyTorch and CUDA Environment

1. Imported PyTorch and NumPy.
2. Checked the PyTorch version.
3. Verified CUDA availability.
4. Retrieved GPU device information.
5. Created tensors on the CPU and GPU.
6. Performed matrix multiplication.
7. Measured CPU and GPU execution times.
8. Calculated GPU speedup.
9. Compared CPU and GPU computation results.
10. Checked GPU memory usage.

## Git Commands Used

```bash
git init
git status
git add .
git commit -m "Complete Deep Learning Experiment 4"
git branch -M main
git remote add origin <YOUR_REPOSITORY_URL>
git push -u origin main
git pull origin main
```

## Performance Evaluation

CPU and GPU matrix multiplication were performed to compare their execution times.

- CPU Execution Time: Add your measured value.
- GPU Execution Time: Add your measured value.
- GPU Speedup: Add your calculated value.
- CPU and GPU Results Match: Add True or False from your output.

Speedup is calculated using:

**Speedup = CPU Execution Time / GPU Execution Time**

## Result

The project repository was created and uploaded to GitHub. PyTorch tensor computations and CPU/GPU performance comparison were implemented using the Kaggle notebook.

## Conclusion

The experiment provided practical understanding of Git and GitHub repository management, PyTorch environment setup, CUDA availability verification, GPU tensor operations, and CPU versus GPU performance evaluation.