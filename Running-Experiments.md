Here's the Running Experiments page in raw markdown, tailored to your setup (paths, conda env, and SLURM conventions from your scripts):markdown# Running Experiments

This page describes how to run experiments locally and on the SLURM cluster — for single training/evaluation runs as well as parallel hyperparameter tuning.

For how experiments are configured, see [Configuration](https://github.com/Jorcont/thesis/wiki/Configuration).

## Selecting an experiment configuration

All runs are launched through `main.py` with exactly one YAML config file:

```bash
python main.py conf/yaml/<your_config>.yaml
```

Do **not** add extra arguments — everything (algorithm, seed, device, tuning) is controlled by the YAML file. Useful config patterns:

| Goal | YAML settings |
|---|---|
| Full experiment | `meta_training_iter: 70` (or whatever you need) |
| Test-only run (from checkpoint) | `meta_training_iter: 0` + `checkpoint_to_load: <name>.ckpt` |
| Smoke test | Small `meta_training_iter`, `limit_train_batches: ~5–10` |
| Hyperparameter tuning | Add the `tune_config` block (see below) |

Each run creates its own output folder `<output>/<name>/` containing checkpoints, a copy of the used config (`config_copy.yaml`), logs and plots — **choose a unique `name` per experiment**.

## Local execution

```bash
conda activate meta-netze
cd /mnt/data/kes/data/jdomingo/meta-energyCPU quick check
python main.py conf/yaml/smoke_test.yamlMonitor logging level (overrides the YAML logging_level)
LOG_LEVEL=INFO python main.py conf/yaml/my_experiment.yaml
plaintextA local run is recommended before submitting to the cluster:
1. Set `limit_train_batches` / `limit_val_batches` to a small number for a smoke test.
2. Watch the console output — the resolved config is printed right after loading, so mismatches between YAML and code surface immediately.

## SLURM job submission

### Basic structure of a job script

Jobs run on the `kes` partition under `/mnt/data/kes/data/jdomingo/meta-energy`:

```bash
### !/bin/bash
### SBATCH --job-name=<NAME>
### SBATCH --partition=kes
### SBATCH --output=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/<NAME>_%j.out
### SBATCH --error=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/<NAME>_%j.err
### SBATCH --time=24:00:00
### SBATCH --mem=64G
### SBATCH --cpus-per-task=8
### SBATCH --gres=gpu:1          # remove for CPU-only jobssource ~/.bashrc
conda activate meta-netze
cd /mnt/data/kes/data/jdomingo/meta-energypython main.py conf/yaml/<your_config>.yaml
plaintext```bash

### Submit / monitor / cancel

sbatch scripts/<your_job>.sh
squeue -u $USER
tail -f output/logs/<NAME>_<JOBID>.out
scancel <JOBID>
Example: single GPU experiment
bash### !/bin/bash
### SBATCH --job-name=pv_anil_lstm
### SBATCH --partition=kes
### SBATCH --output=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/pv_anil_lstm_%j.out
### SBATCH --error=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/pv_anil_lstm_%j.err
### SBATCH --time=24:00:00
### SBATCH --mem=64G
### SBATCH --cpus-per-task=8
### SBATCH --gres=gpu:1source ~/.bashrc
conda activate meta-netze
cd /mnt/data/kes/data/jdomingo/meta-energy
export LOG_LEVEL=INFOpython main.py conf/yaml/pv_timeseries_lstm_anil.yaml
plaintext### Example: parallel Optuna tuning (many CPU workers)

Hyperparameter tuning runs **many parallel worker processes** that share one Optuna study through a journal file.

⚠️ **Important:** in this setup, `tune_config.n_trials` is interpreted **per worker process**. If you launch `N_WORKERS` processes and each runs `n_trials: 10`, you get `N_WORKERS × 10` trials in total. Set the values accordingly.

```bash
### !/bin/bash
### SBATCH --job-name=tune_pv_lstm
### SBATCH --partition=kes
### SBATCH --output=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/tune_pv_lstm_%j.out
### SBATCH --error=/mnt/data/kes/data/jdomingo/meta-energy/output/logs/tune_pv_lstm_%j.err
### SBATCH --time=08:00:00
### SBATCH --mem=250G
### SBATCH --cpus-per-task=100source ~/.bashrc
conda activate meta-netze
cd /mnt/data/kes/data/jdomingo/meta-energyN_WORKERS=100
export OMP_NUM_THREADS=((SLURMCPUSPERTASK/NWORKERS))exportMKLNUMTHREADS=(( SLURM_CPUS_PER_TASK / N_WORKERS ))
export MKL_NUM_THREADS=((SLURMC​PUSP​ERT​ASK/NW​ORKERS))exportMKLN​UMT​HREADS=OMP_NUM_THREADS
export LOG_LEVEL=INFOrm -f output//results/tune/optuna_journal.logfor i in (seq0(seq 0 (seq0((N_WORKERS - 1))); do
python3 main.py conf/yaml/tune_pv_lstm.yaml 
> output/logs/worker_{SLURM_JOB_ID}_{i}.log 2>&1 &
sleep 5   # avoid race on shared study creation
done
wait
echo "All workers finished: $(date)"
plaintextKey points:

- **Shared study:** all workers write trials to the same `optuna_journal.log`; Optuna coordinates via the journal storage.
- **Thread budget:** each worker gets `SLURM_CPUS_PER_TASK / N_WORKERS` CPU threads (100 workers × 1 thread here).
- **Fresh study:** the `rm -f` deletes the journal so the tuning starts clean — remove this line to **resume** an interrupted tuning run.
- **Memory:** total `--mem` is shared by all workers (250 GB ÷ 100 workers = 2.5 GB each). Increase if workers get OOM-killed.
- **Worker logs:** each worker writes its own `output/logs/worker_<JOBID>_<i>.log`.

### Resource guidelines

| Run type | Suggested resources |
|---|---|
| Smoke test (CPU) | `--mem=16G`, `--cpus-per-task=4`, no GPU |
| Single experiment (GPU) | `--gres=gpu:1`, `--mem=64G`, `--cpus-per-task=8` |
| Tuning, ~100 CPU workers | `--cpus-per-task=100`, `--mem=250G`, no GPU |
| Tuning, GPU workers | 1 GPU per worker process, few workers (adjust `N_WORKERS`) |

## Monitoring and results

- **Console/log:** the run prints the resolved config, health checks of the results cache (NaN statistics, zero-shot vs. adapted comparison), and per-trial tuning logs.
- **Per-run folder:** `output/<name>/` — `config_copy.yaml` (authoritative record), `checkpoints/`, `results/`, `plots/job_<JOBID>/`.
- **Tuning results:** best parameters are saved to the run folder by the tuner; Optuna study data lives in the journal file (resumable) plus the `optuna_*.db` files in the repo root for past studies.
- **Post-processing:** `main.py` automatically runs `TFTTester` (prediction plots) and `SampleEfficiencyPlotter` (k-shot curves) after meta-testing. These are wrapped in try/except — a plotting failure does not invalidate the run, but check the logs for the warning messages.Three things to confirm/adjust before committing:
1. 
The n_trials per-worker caveat — that's how the code behaves as written (each process runs optimize(n_trials=...) against the shared study). If you plan to implement the global-budget loop I suggested earlier, update this section.

2. 
Paths — I used /mnt/data/kes/data/jdomingo/meta-energy and output/<name>/results/tune/... based on your smoke-test script; verify the tune journal path matches your current config template.

3. 
GPU jobs — I assumed --gres=gpu:1 is valid on the kes partition; check with sinfo or a cluster admin how GPUs are requested there.

Want the Results and Reproducibility page next (output folder layout, config_copy.yaml, seeds, checkpoint handling)?