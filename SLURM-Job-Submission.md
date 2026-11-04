# SLURM Job Submission

SLURM runs experiments as scheduled batch jobs. The submission script requests compute resources, activates the Python environment, and launches the selected YAML configuration.

## Prerequisites

Before submitting a job:

- Make the repository available on the cluster.
- Create the `meta-netze` Conda environment and install the dependencies.
- Make the required datasets accessible from the compute nodes.
- Update the data paths and experiment settings in the YAML configuration.

Submit jobs from the **repository root**.

## 1. Create the Script and Log Directories

```bash
mkdir -p scripts output/logs
```

The log directory must exist **before submission**, because SLURM opens its log files before executing the script.

## 2. Create the Submission Script

Save the following as `scripts/run_experiment.slurm`:

```bash
### !/bin/bash
### SBATCH --job-name=pv_forecasting
### SBATCH --partition=YOUR_PARTITION
### SBATCH --nodes=1
### SBATCH --ntasks=1
### SBATCH --cpus-per-task=4
### SBATCH --mem=32G
### SBATCH --time=04:00:00
### SBATCH --gres=gpu:1
### SBATCH --output=output/logs/%x_%j.out
### SBATCH --error=output/logs/%x_%j.err