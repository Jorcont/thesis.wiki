# Troubleshooting

A collection of known problems and their solutions, grouped by area. Hardware requirements are listed first, since many issues are actually resource problems in disguise.

## Hardware requirements

| Setup | Minimum RAM | Notes |
|---|---|---|
| CPU training / tuning | **120 GB** | Full dataset windowing requires large main memory |
| GPU training | **~10 GB** GPU memory | For the LSTM/TFT regressors with default window sizes; larger `hidden_size` or `max_windows_*` raises this |

If a worker or job dies without a Python traceback, first check whether it was **OOM-killed** (see below).

## Environment and dependency issues

### `ModuleNotFoundError` for a dataset/sampler/loss under `conf/`
The config classes import components **lazily** inside `if self.name == "..."` branches. Stale `__pycache__` or editing a module while workers are running can produce confusing import errors:

```bash
export PYTHONDONTWRITEBYTECODE=1   # job scripts already set this
find . -name "__pycache__" -type d -exec rm -rf {} +
```

### Wrong conda environment
Everything must run inside `meta-netze`:

```bash
conda activate meta-netze
```
On SLURM, `source ~/.bashrc` before `conda activate` — without it, conda may not be initialized in non-interactive shells.

### Torch/CUDA mismatch (`device: cuda` not available)
- Check `torch.cuda.is_available()` in the environment.
- In SLURM, a CPU job with `device: cuda` fails immediately — keep `device` consistent with whether the job requests a GPU.

## Configuration errors

### Scientific notation in YAML parsed as a *string* ⚠️

**Symptom:**
```python
ValueError: `low <= high` must hold, but got (low='1e-5', high='1e-1').
```

**Cause:** YAML 1.1 treats `1e-5` (no decimal point) as the **string** `"1e-5"`, not a float. This silently affects search-space bounds and any numeric config written this way.

**Fix:**
```yaml
low: 1.0e-5     # decimal point → float ✓
high: 1.0e-1
```

### Unknown YAML key silently breaking a sub-config
Sub-config dataclasses are constructed with `SubConfig(**config)`, so **unknown YAML keys raise `TypeError`** in `__post_init__` — check the key name against the corresponding config class (see [Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)). Caveat: `Literal[...]` names (e.g. in `SamplerConfig`) are **not enforced at runtime** by dataclasses — a misspelled `name` only fails later with `Unknown sampler name: ...`.

### `My model/loss name in YAML doesn't work`
Registration is explicit, not automatic. A component only exists if it was added to the config class (sub-config + `Literal` entry + `if` branch) — see [Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes). Datasets are the exception: they're resolved dynamically via the `data.dataset_classes.<name>Dataset` convention.

### Checkpoint config mismatch warning on load
When loading `checkpoint_to_load`, the run's config is compared to the config stored next to the checkpoint. A mismatch means the architecture or windowing changed — the load may still succeed but results are **not comparable**. Fixes: use the original `config_copy.yaml` from the training run (see [Results and Reproducibility](https://github.com/Jorcont/thesis/wiki/Results-and-Reproducibility)).

## Data-path errors

- **`plants_dir` / `excluded_plants_txt` not found:** paths are relative to the working directory (`/mnt/data/kes/data/jdomingo/meta-energy` on the cluster) — `cd` there in the job script before launching.
- **Startup fails with missing `target` in `TimeSeriesDataConfig`:** `data_config.config` must contain the target column name.
- **Changed `excluded_plants.txt`:** this silently changes windowing/splits — treat data and exclusion file as part of the experiment record.

## Memory, CUDA, and worker issues

### Worker killed without traceback (OOM)
**Symptom:** worker log just stops, or dmesg/`sacct` shows `OUT_OF_MEMORY`. Often the CPU minimum (**120 GB**) is not respected, or — for parallel tuning — total `--mem` ÷ workers is too small (e.g. 250 GB / 100 workers = 2.5 GB each).

**Fixes:** reduce workers, request more `--mem`, or reduce `max_windows_train/test` in `data_config`.

### CUDA out of memory during training
- Lower `hidden_size` / `num_layers` / batch size (`N_train`).
- Check for leftover GPU processes: `nvidia-smi`; stale processes from cancelled jobs may still hold memory (`scancel` them, or wait for the scheduler to reap them).

### NaN losses / NaN in health checks
`main.py` prints health-check statistics after meta-testing (NaN counts per k-shot, tasks containing NaN). Common causes:
- Clipped/invalid PV plant data — check whether the plant should go into `excluded_plants.txt`.
- Loss masking around the `zero_target_threshold`.
- Learning rate too high (check tuned `meta_lr`/`fast_lr` bounds).

## SLURM and tuning issues

### Tuning launches N× more trials than expected ⚠️

**Cause:** each worker process calls `study.optimize(n_trials=...)` against the *shared* study, so `n_trials` is **per worker**, not global. 100 workers × `n_trials: 10` = **1000 trials**.

**Fix:** divide your intended total by the number of workers (or implement a global-trial-count loop in the tuner).

### Job fails at study creation (race on the Optuna journal)
Multiple workers starting simultaneously may race on `create_study` on the shared `optuna_journal.log`.

**Mitigations:** the `sleep 5` between worker launches in the job script; increasing the delay; or having one worker create the study first. If the journal is corrupted, delete it and restart the tuning from scratch — but never delete it to "recover" a study you want to **resume**.

### High worker counts are slow, not faster
With `N_WORKERS=100`, each worker gets `SLURM_CPUS_PER_TASK / N_WORKERS` threads. If the dataloader or BLAS needs more than that, per-trial time explodes. Watch per-trial durations in the worker logs (`[trial N] END ... duration=...s`) — if they grow with worker count, reduce workers or increase `cpus-per-task`.

### `DEBUG` logging with 100 workers
`LOG_LEVEL=DEBUG` plus many workers produces enormous logs and noticeable slowdown. Use `INFO` for workers; reserve `DEBUG` for single-process debugging runs.

### Checking a finished/failed job
```bash
squeue -u $USER          # running/pending jobs
sacct -j <JOBID> -l      # how the job ended (State: OOM, TIMEOUT, ...)
tail -f output/logs/<NAME>_<JOBID>.out        # main log
tail -f output/logs/worker_<JOBID>_<i>.log    # tuning worker log
```