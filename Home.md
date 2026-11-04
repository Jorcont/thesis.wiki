Welcome to the thesis wiki!

SLURM job submission.

#!/bin/bash
#SBATCH --job-name=<your_favourite_name>
#SBATCH --partition=<determine_partition>
#SBATCH --output=/path_to_your_directory/<job_name>_%j.out
#SBATCH --error=/path_to_your_directory/<job_name>_%j.err
#SBATCH --time=20-20:00:00
#SBATCH --mem=250G
#SBATCH --cpus-per-task=100
#SBATCH --gres=gpu # to speed up the training
#SBATCH --mail-user=<your_email@host.com>
#SBATCH --mail-type=END,FAIL # Send email when job ends or finishes

echo "=========================================="
echo "Job ID:    $SLURM_JOB_ID"
echo "Job Name:  $SLURM_JOB_NAME"
echo "Node:      $SLURM_NODELIST"
echo "Start:     $(date)"
echo "=========================================="

source ~/.bashrc
conda activate meta-netze

project_dir=/mnt/data/kes/data/jdomingo/meta-netze
cd "$project_dir"

# --- Cache cleanup (avoid stale bytecode conflicts) ---
echo "Clearing __pycache__..."
find . -type d -name __pycache__ -exec rm -rf {} + 2>/dev/null
find . -name "*.pyc" -delete 2>/dev/null
export PYTHONDONTWRITEBYTECODE=1
# ------------------------------------------------------

export PYTORCH_ALLOC_CONF=expandable_segments:True
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True

export LOG_LEVEL=DEBUG

echo "Python:  $(python3 --version)"
echo "PyTorch: $(python3 -c 'import torch; print(torch.__version__)')"
echo "CUDA:    $(python3 -c 'import torch; print(torch.cuda.is_available())')"

echo "Starting training..."
DIAG_BANDS=1 python3 main.py conf/yaml/best_config_lstm_maml_baseline_testing.yaml

echo "=========================================="
echo "Done:   $(date)"
echo "Output: $project_dir/output"
echo "=========================================="


