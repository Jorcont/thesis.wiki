<html><head></head><body><p><br></p><h1><span>Running Experiments</span></h1><p><span>This page describes how to run experiments </span><strong><span>locally</span></strong><span> and on the </span><strong><span>SLURM cluster</span></strong><span>, including single training/evaluation runs and parallel hyperparameter tuning.</span></p><p><span>For information about configuring experiments, see </span><a href="https://github.com/Jorcont/thesis/wiki/Configuration"><span>Configuration</span></a><span>.</span></p><div><hr></div><h2><span>1. Selecting an Experiment Configuration</span></h2><p><span>All experiments are launched through </span><code><span>main.py</span></code><span> using exactly one YAML configuration file:</span></p><pre><code><span>python main.py conf/yaml/&lt;your_config&gt;.yaml</span></code></pre><p><span>Do </span><strong><span>not</span></strong><span> add extra command-line arguments. The algorithm, random seed, device, and hyperparameter tuning settings are controlled through the YAML file.</span></p><h3><span>Common Configuration Patterns</span></h3>
Goal | YAML Settings
-- | --
Full experiment | meta_training_iter: 70 (or the required number of iterations)
Test-only run | meta_training_iter: 0 + checkpoint_to_load: <name>.ckpt
Smoke test | Small meta_training_iter, limit_train_batches: 5–10
Hyperparameter tuning | Add the tune_config block

<p><span>The </span><code><span>config_copy.yaml</span></code><span> file is the authoritative record of the configuration used for the run.</span></p><h3><span>7.3 Hyperparameter Tuning Results</span></h3><p><span>The tuning process stores the best hyperparameters in the experiment's output directory.</span></p><p><span>The Optuna study history is stored in the journal:</span></p><pre><code><span>output/results/tune/optuna_journal.log</span></code></pre><p><span>Previous studies may also be stored in database files in the repository root:</span></p><pre><code><span>optuna_*.db</span></code></pre><p><span>The journal allows interrupted studies to be resumed, provided that it is preserved and the same study configuration is used.</span></p><div><hr></div><h2><span>8. Automatic Post-Processing</span></h2><p><span>After meta-testing, </span><code><span>main.py</span></code><span> automatically runs additional post-processing components.</span></p><h3><span>TFTTester</span></h3><p><span>Generates prediction plots for evaluating forecasting performance.</span></p><h3><span>SampleEfficiencyPlotter</span></h3><p><span>Generates </span><strong><span>k-shot learning curves</span></strong><span> to analyze how model performance changes with the number of adaptation samples.</span></p><h3><span>Error Handling</span></h3><p><span>Both post-processing components are wrapped in </span><code><span>try</span></code><span>/</span><code><span>except</span></code><span> blocks.</span></p><p><span>This means that a plotting failure does not necessarily invalidate the training or evaluation results.</span></p><blockquote><p><span>[!IMPORTANT]</span><br><span>Always inspect the logs for post-processing warnings. A successfully completed training run does not guarantee that all plots were generated.</span></p></blockquote><div><hr></div><h2><span>9. Reproducibility Checklist</span></h2><p><span>Before launching an experiment, verify the following:</span></p><ul><li><span><input></span><div><p><span>The correct Conda environment (</span><code><span>meta-netze</span></code><span>) is activated.</span></p></div></li><li><span><input></span><div><p><span>The intended YAML configuration is selected.</span></p></div></li><li><span><input></span><div><p><span>The experiment has a unique </span><code><span>name</span></code><span>.</span></p></div></li><li><span><input></span><div><p><span>The random seed is configured.</span></p></div></li><li><span><input></span><div><p><span>The correct device (CPU/GPU) is selected.</span></p></div></li><li><span><input></span><div><p><span>The SLURM resource allocation is appropriate.</span></p></div></li><li><span><input></span><div><p><span>The checkpoint path is correct for test-only runs.</span></p></div></li><li><span><input></span><div><p><span>The output and logging directories exist.</span></p></div></li><li><span><input></span><div><p><span>The Optuna journal path is correct for tuning.</span></p></div></li><li><span><input></span><div><p><span>The total number of tuning trials is calculated correctly.</span></p></div></li><li><span><input></span><div><p><span>The journal is preserved when resuming a study.</span></p></div></li><li><span><input></span><div><p><span>The generated </span><code><span>config_copy.yaml</span></code><span> matches the intended configuration.</span></p></div></li></ul><div><hr></div><h2><span>10. Troubleshooting</span></h2><h3><span>Job Remains Pending</span></h3><p><span>Check the SLURM queue:</span></p><pre><code><span>squeue -u $USER</span></code></pre><p><span>Inspect the job details:</span></p><pre><code><span>scontrol show job &lt;JOBID&gt;</span></code></pre><p><span>Possible reasons include insufficient available resources, partition limits, or scheduling priority.</span></p><h3><span>Job Fails Immediately</span></h3><p><span>Check the error log:</span></p><pre><code><span>cat output/logs/&lt;NAME&gt;_&lt;JOBID&gt;.err</span></code></pre><p><span>Verify that:</span></p><ul><li><p><span>The Conda environment exists.</span></p></li><li><p><span>The working directory is correct.</span></p></li><li><p><span>The YAML configuration file exists.</span></p></li><li><p><span>All required dependencies are installed.</span></p></li></ul><h3><span>Worker Runs Out of Memory</span></h3><p><span>Reduce the number of workers or increase the requested memory.</span></p><p><span>For example:</span></p><pre><code><span>#SBATCH --mem=250G</span></code></pre><p><span>Also verify that each worker has sufficient memory for loading its dataset and model.</span></p><h3><span>Optuna Study Does Not Resume</span></h3><p><span>Check that the previous journal file still exists:</span></p><pre><code><span>ls -lh output/results/tune/optuna_journal.log</span></code></pre><p><span>Ensure that the tuning script does not delete the journal before launching workers.</span></p><h3><span>GPU Is Not Available</span></h3><p><span>Check the GPU resources available on the cluster:</span></p><pre><code><span>sinfo -o "%P %G"</span></code></pre><p><span>Verify that the selected partition supports the requested GPU allocation.</span></p><div><hr></div><h2><span>Related Pages</span></h2><ul><li><p><a href="https://github.com/Jorcont/thesis/wiki/Configuration"><span>Configuration</span></a></p></li><li><p><a href="https://github.com/Jorcont/thesis/wiki/Custom-Classes"><span>Custom Classes</span></a></p></li></ul></body></html># Running Experiments

This page describes how to run experiments **locally** and on the **SLURM cluster**, including single training/evaluation runs and parallel hyperparameter tuning.

For information about configuring experiments, see [[Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)](https://github.com/Jorcont/thesis/wiki/Configuration).

---

## 1. Selecting an Experiment Configuration

All experiments are launched through `main.py` using exactly one YAML configuration file:

```bash
python main.py conf/yaml/<your_config>.yaml
```

Do **not** add extra command-line arguments. The algorithm, random seed, device, and hyperparameter tuning settings are controlled through the YAML file.

### Common Configuration Patterns

| Goal | YAML Settings |
|---|---|
| Full experiment | `meta_training_iter: 70` (or the required number of iterations) |
| Test-only run | `meta_training_iter: 0` + `checkpoint_to_load: <name>.ckpt` |
| Smoke test | Small `meta_training_iter`, `limit_train_batches: 5–10` |
| Hyperparameter tuning | Add the `tune_config` block |

Each experiment creates its own output directory:

```text
<output>/<name>/
```

This directory contains:

- Model checkpoints.
- A copy of the configuration (`config_copy.yaml`).
- Training and evaluation logs.
- Results and plots.

> [!IMPORTANT]
> Use a unique `name` for each experiment to avoid mixing results from different runs.

---

## 2. Local Execution

Before running an experiment, activate the Conda environment and navigate to the project directory.

### Activate the Environment

```bash
conda activate meta-netze

cd /mnt/data/kes/data/jdomingo/meta-energy
```

### Run a CPU Smoke Test

```bash
python main.py conf/yaml/smoke_test.yaml
```

### Override the Logging Level

The `LOG_LEVEL` environment variable overrides the `logging_level` defined in YAML.

```bash
LOG_LEVEL=INFO python main.py conf/yaml/my_experiment.yaml
```

### Recommended Local Validation

Before submitting a long-running experiment to SLURM:

1. Set `limit_train_batches` and `limit_val_batches` to small values.
2. Run the experiment locally using a smoke-test configuration.
3. Check the console output for errors.
4. Verify that the resolved configuration matches the intended YAML settings.
5. Confirm that the expected output directory is created.

The resolved configuration is printed immediately after loading, allowing configuration mismatches to be identified early.

---

## 3. SLURM Job Submission

Experiments on the cluster run on the `kes` partition.

**Project directory:**

```text
/mnt/data/kes/data/jdomingo/meta-energy
```

### 3.1 Basic SLURM Job Script

Create a Bash script in the `scripts/` directory.

For example:

```text
scripts/run_experiment.sh
```

Use the following template:

```bash
#!/bin/bash
#SBATCH --job-name=<NAME>
#SBATCH --partition=kes
#SBATCH --output=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/<NAME>_%j.out
#SBATCH --error=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/<NAME>_%j.err
#SBATCH --time=24:00:00
#SBATCH --mem=64G
#SBATCH --cpus-per-task=8
#SBATCH --gres=gpu:1

source ~/.bashrc

conda activate meta-netze

cd /mnt/data/kes/data/jdomingo/meta-energy

python main.py conf/yaml/<your_config>.yaml
```

> [!NOTE]
> Remove `#SBATCH --gres=gpu:1` for CPU-only experiments. GPU allocation syntax must be supported by the selected cluster partition.

### 3.2 Submit, Monitor, and Cancel Jobs

**Submit a job:**

```bash
sbatch scripts/<your_job>.sh
```

**List your running and pending jobs:**

```bash
squeue -u $USER
```

**Monitor the job output:**

```bash
tail -f output/logs/<NAME>_<JOBID>.out
```

**Cancel a job:**

```bash
scancel <JOBID>
```

The `%j` placeholder in the SLURM output path is automatically replaced by the job ID.

---

## 4. Example: Single GPU Experiment

The following example runs an ANIL experiment with an LSTM regression model.

**File:** `scripts/pv_anil_lstm.sh`

```bash
#!/bin/bash
#SBATCH --job-name=pv_anil_lstm
#SBATCH --partition=kes
#SBATCH --output=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/pv_anil_lstm_%j.out
#SBATCH --error=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/pv_anil_lstm_%j.err
#SBATCH --time=24:00:00
#SBATCH --mem=64G
#SBATCH --cpus-per-task=8
#SBATCH --gres=gpu:1

source ~/.bashrc

conda activate meta-netze

cd /mnt/data/kes/data/jdomingo/meta-energy

export LOG_LEVEL=INFO

python main.py conf/yaml/pv_timeseries_lstm_anil.yaml
```

### Submit the Experiment

```bash
sbatch scripts/pv_anil_lstm.sh
```

### Monitor the Experiment

```bash
squeue -u $USER
```

The job's standard output and error logs are written to:

```text
output/logs/pv_anil_lstm_<JOBID>.out
output/logs/pv_anil_lstm_<JOBID>.err
```

---

## 5. Parallel Hyperparameter Tuning with Optuna

Hyperparameter tuning can be performed using multiple parallel worker processes.

Each worker runs an experiment through `main.py`, while all workers share a single **Optuna study** using journal storage.

### 5.1 Understanding the Trial Budget

> [!IMPORTANT]
> In the current implementation, `tune_config.n_trials` is interpreted **per worker process**, not as a global trial budget.

For example:

```yaml
tune_config:
  n_trials: 10
```

If 100 workers are launched:

```text
N_WORKERS = 100

n_trials = 10

Total trials = 100 × 10 = 1000
```

The total number of trials is therefore:

```text
Total trials = N_WORKERS × n_trials
```

Choose the number of workers and trials accordingly.

### 5.2 Example: Parallel CPU Tuning

The following script launches 100 CPU worker processes.

**File:** `scripts/tune_pv_lstm.sh`

```bash
#!/bin/bash
#SBATCH --job-name=tune_pv_lstm
#SBATCH --partition=kes
#SBATCH --output=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/tune_pv_lstm_%j.out
#SBATCH --error=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/tune_pv_lstm_%j.err
#SBATCH --time=08:00:00
#SBATCH --mem=250G
#SBATCH --cpus-per-task=100

source ~/.bashrc

conda activate meta-netze

cd /mnt/data/kes/data/jdomingo/meta-energy

# Number of parallel workers
N_WORKERS=100

# Limit CPU threads per worker
THREADS_PER_WORKER=$((SLURM_CPUS_PER_TASK / N_WORKERS))

export OMP_NUM_THREADS=$THREADS_PER_WORKER
export MKL_NUM_THREADS=$THREADS_PER_WORKER

# Logging level
export LOG_LEVEL=INFO

# Remove the previous Optuna journal for a fresh study
rm -f output/results/tune/optuna_journal.log

# Launch workers
for i in $(seq 0 $((N_WORKERS - 1))); do

    python3 main.py conf/yaml/tune_pv_lstm.yaml \
        > output/logs/worker_${SLURM_JOB_ID}_${i}.log 2>&1 &

    # Avoid simultaneous study initialization
    sleep 5

done

# Wait for all workers
wait

echo "All workers finished: $(date)"
```

### 5.3 Submit the Tuning Job

```bash
sbatch scripts/tune_pv_lstm.sh
```

### 5.4 Key Considerations

#### Shared Optuna Study

All workers write their trials to the same journal file:

```text
output/results/tune/optuna_journal.log
```

Optuna coordinates access to the shared study through journal storage.

The journal path must match the path configured in the tuning implementation.

#### CPU Thread Allocation

The total number of requested CPUs is divided among the worker processes.

```bash
THREADS_PER_WORKER=$((SLURM_CPUS_PER_TASK / N_WORKERS))
```

For example:

```text
SLURM_CPUS_PER_TASK = 100

N_WORKERS = 100

THREADS_PER_WORKER = 1
```

The following environment variables limit the number of threads used by numerical libraries:

```bash
export OMP_NUM_THREADS=$THREADS_PER_WORKER
export MKL_NUM_THREADS=$THREADS_PER_WORKER
```

This helps prevent CPU oversubscription.

#### Starting a Fresh Study

The command:

```bash
rm -f output/results/tune/optuna_journal.log
```

deletes the existing journal before tuning begins.

This creates a fresh study, assuming the configured study storage uses that journal.

> [!WARNING]
> Remove this command if you want to resume an interrupted tuning run.
>
> Deleting the journal removes the previously recorded study history stored in that file.

#### Memory Allocation

The total memory allocation is shared among all workers.

For example:

```text
Total memory: 250 GB

Workers: 100

Average memory budget per worker: 2.5 GB
```

If workers are terminated because of out-of-memory errors, increase the memory allocation or reduce the number of parallel workers.

#### Worker Logs

Each worker writes its output to a separate file:

```text
output/logs/worker_<JOBID>_<i>.log
```

For example:

```text
output/logs/worker_123456_0.log
output/logs/worker_123456_1.log
output/logs/worker_123456_2.log
```

To monitor a worker:

```bash
tail -f output/logs/worker_<JOBID>_0.log
```

> [!NOTE]
> The `sleep 5` delay staggers worker startup to reduce simultaneous study initialization. With 100 workers, launching all workers takes approximately 500 seconds. This delay should be considered when setting the SLURM time limit.

---

## 6. Resource Guidelines

The following table provides suggested resource allocations for different experiment types.

| Run Type | CPUs | Memory | GPU | Notes |
|---|---:|---:|---|---|
| CPU smoke test | 4 | 16 GB | None | Quick validation |
| Single GPU experiment | 8 | 64 GB | 1 | Standard training/evaluation |
| Parallel CPU tuning | 100 | 250 GB | None | Approximately 100 workers |
| GPU-based tuning | Depends on workers | Depends on model | Typically 1 per worker | Reduce parallel workers according to available GPUs |

### Example: CPU Smoke Test

```bash
#SBATCH --mem=16G
#SBATCH --cpus-per-task=4
```

### Example: Single GPU Experiment

```bash
#SBATCH --mem=64G
#SBATCH --cpus-per-task=8
#SBATCH --gres=gpu:1
```

### Example: Parallel CPU Tuning

```bash
#SBATCH --mem=250G
#SBATCH --cpus-per-task=100
```

> [!TIP]
> Request resources according to the actual requirements of the experiment. Excessive resource requests can increase queue waiting times.

---

## 7. Monitoring and Results

The pipeline generates logs, checkpoints, evaluation results, and plots.

### 7.1 Console and Log Output

During execution, the pipeline prints information such as:

- The resolved experiment configuration.
- Results-cache health checks.
- NaN statistics.
- Zero-shot versus adapted model comparisons.
- Hyperparameter tuning progress.
- Per-trial tuning logs.

These outputs can be inspected through the SLURM logs or local console.

### 7.2 Per-Experiment Output Directory

Each experiment writes its results to:

```text
output/<name>/
```

A typical directory structure is:

```text
output/
└── <name>/
    ├── config_copy.yaml
    ├── checkpoints/
    ├── results/
    └── plots/
        └── job_<JOBID>/
```

| File or Directory | Description |
|---|---|
| `config_copy.yaml` | Copy of the configuration used for the experiment |
| `checkpoints/` | Saved model checkpoints |
| `results/` | Training and evaluation results |
| `plots/job_<JOBID>/` | Plots associated with a particular job |

The `config_copy.yaml` file is the authoritative record of the configuration used for the run.

### 7.3 Hyperparameter Tuning Results

The tuning process stores the best hyperparameters in the experiment's output directory.

The Optuna study history is stored in the journal:

```text
output/results/tune/optuna_journal.log
```

Previous studies may also be stored in database files in the repository root:

```text
optuna_*.db
```

The journal allows interrupted studies to be resumed, provided that it is preserved and the same study configuration is used.

---

## 8. Automatic Post-Processing

After meta-testing, `main.py` automatically runs additional post-processing components.

### TFTTester

Generates prediction plots for evaluating forecasting performance.

### SampleEfficiencyPlotter

Generates **k-shot learning curves** to analyze how model performance changes with the number of adaptation samples.

### Error Handling

Both post-processing components are wrapped in `try`/`except` blocks.

This means that a plotting failure does not necessarily invalidate the training or evaluation results.

> [!IMPORTANT]
> Always inspect the logs for post-processing warnings. A successfully completed training run does not guarantee that all plots were generated.

---

## 9. Reproducibility Checklist

Before launching an experiment, verify the following:

- [ ] The correct Conda environment (`meta-netze`) is activated.
- [ ] The intended YAML configuration is selected.
- [ ] The experiment has a unique `name`.
- [ ] The random seed is configured.
- [ ] The correct device (CPU/GPU) is selected.
- [ ] The SLURM resource allocation is appropriate.
- [ ] The checkpoint path is correct for test-only runs.
- [ ] The output and logging directories exist.
- [ ] The Optuna journal path is correct for tuning.
- [ ] The total number of tuning trials is calculated correctly.
- [ ] The journal is preserved when resuming a study.
- [ ] The generated `config_copy.yaml` matches the intended configuration.

---

## 10. Troubleshooting

### Job Remains Pending

Check the SLURM queue:

```bash
squeue -u $USER
```

Inspect the job details:

```bash
scontrol show job <JOBID>
```

Possible reasons include insufficient available resources, partition limits, or scheduling priority.

### Job Fails Immediately

Check the error log:

```bash
cat output/logs/<NAME>_<JOBID>.err
```

Verify that:

- The Conda environment exists.
- The working directory is correct.
- The YAML configuration file exists.
- All required dependencies are installed.

### Worker Runs Out of Memory

Reduce the number of workers or increase the requested memory.

For example:

```bash
#SBATCH --mem=250G
```

Also verify that each worker has sufficient memory for loading its dataset and model.

### Optuna Study Does Not Resume

Check that the previous journal file still exists:

```bash
ls -lh output/results/tune/optuna_journal.log
```

Ensure that the tuning script does not delete the journal before launching workers.

### GPU Is Not Available

Check the GPU resources available on the cluster:

```bash
sinfo -o "%P %G"
```

Verify that the selected partition supports the requested GPU allocation.

---

## Related Pages

- [[Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)](https://github.com/Jorcont/thesis/wiki/Configuration)
- [[Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes)](https://github.com/Jorcont/thesis/wiki/Custom-Classes)