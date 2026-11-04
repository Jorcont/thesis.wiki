# Code Workflow

This page walks through what happens when you launch `python main.py <config.yaml>` — from loading the config to training, adaptation, evaluation, and plots.

The three central pieces:

| Piece | Location | Role |
|---|---|---|
| Entry point | `main.py` | Loads YAML, seeds, starts pipeline, runs post-processing |
| Central config | `conf/configs.py` (`PipelineParams`) | Parses YAML, builds all components |
| Pipeline | `algorithms/LightningPipeline.py` | Orchestrates meta-training, tuning, meta-testing |

## End-to-end flow

```
main.py
  ├─ load YAML → PipelineParams (configs.py)
  │     ├─ resolve output paths, clone config_copy.yaml
  │     ├─ dynamic import: data.dataset_classes.<name>Dataset
  │     ├─ build sampler, model, loss, metrics, trainer
  │     └─ create LightningPipeline
  ├─ pl.seed_everything(seed)                       # reproducibility
  ├─ pipeline.meta_training()                       # skipped if meta_training_iter: 0
  │     └─ trainer.fit(module, train/val dataloaders)
  ├─ pipeline.meta_testing()                        # k-shot evaluation → results_cache
  ├─ dataset profiling                              # per-split stats
  └─ plots & health checks (TFTTester, SampleEfficiencyPlotter)
```

## Step 1: Config loading (`main.py` → `PipelineParams`)

`main.py` expects **exactly one argument** — the YAML file — and nothing else:

```python
config = yaml.safe_load(open(conf_file))
config = PipelineParams(config_path=conf_file, **config)
config.print_config()          # full resolved config printed immediately
```

- Every top-level YAML key becomes an attribute of `PipelineParams`; `*_config` blocks are dispatched to the component config classes (see [Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)).
- The YAML is **cloned** into `output/<name>/config_copy.yaml` right away — the authoritative record of the run.
- The component classes (dataset, sampler, model, loss, metrics) are created **in a fixed order**, because later configs may read earlier ones via the `ConfigBase` singleton (see [Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes)).

## Step 2: Which pipeline runs? (`create_pipeline`)

`PipelineParams.create_pipeline()` selects the orchestration class:

| Setting | Pipeline | Meaning |
|---|---|---|
| `lightning: true` *(recommended)* | `LightningPipeline` | PyTorch Lightning-based training |
| `lightning: false` | `GradientBasedPipeline` / `ANILPipeline` | Legacy non-Lightning path |

And `create_module()` selects the **Lightning module** — the training logic — by `algorithm`:

| `algorithm` | Module | Inner/outer split |
|---|---|---|
| `MAML` | `LightningMAMLModule` | All parameters adapted in the inner loop |
| `ANIL` | `LightningANILModule` | Only `model.head` adapted; `model.features` frozen |
| `RL2` | `LightningRL2Module` | Recurrence-based meta-learning |

If `baseline: true`, the selected module is **wrapped** so that ordinary single-task training replaces meta-training (used for the non-metalearn comparison experiments).

## Step 3: Data loading and task sampling

Two components cooperate:

1. **Dataset class** (`data/dataset_classes/<name>Dataset`) — knows how to read one PV plant into support/query **windows** (`look_back_steps` → `look_ahead_steps`). For the PV use case: `PVTimeSeriesDatasetV2`.
2. **Task sampler** (`samplers/PVTaskSamplerV2`) — composes **episodes**: it samples `N_train`/`N_val`/`N_test` tasks (plants) per episode and splits plants into meta-train/val/test according to `splits`.

The sampler provides the dataloaders that the Trainer consumes:

```python
pipeline.task_sampler.train_dataloader()   # meta-training episodes
pipeline.task_sampler.val_dataloader()     # meta-validation
```

One Lightning epoch = one pass over the episode dataset; `trainer_config.limit_train_batches` caps episodes per epoch (speed knob).

## Step 4: Meta-training (`meta_training`)

If `meta_training_iter > 0`, the pipeline runs `trainer.fit(...)` with:

| Trainer key | Derived from |
|---|---|
| `max_epochs` | `meta_training_iter` |
| `check_val_every_n_epoch` | `validate_every` |
| `accelerator` | `device` |
| checkpointing | `checkpoint_freq`, `keep_checkpoints`, `checkpoint_dir` |

Each training step = one meta-episode:

```
for each task in episode:
    inner loop:  adapt on support set (fast_lr, adaptation_steps)
                 → ANIL adapts only the head, MAML adapts everything
outer loop:      meta-update on query loss (meta_lr)
```

If a `tune_config` block is present, `meta_training` first runs **hyperparameter tuning** (Optuna): each trial builds a fresh module + trainer, trains for `num_tune_epochs`, reads `val_loss`, and the best params are saved and applied before the real training starts (see [Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)).

## Step 5: Meta-testing (`meta_testing`)

Evaluation follows the **k-shot protocol** central to the thesis:

```
for each test task (unseen PV plant):
    zero-shot:  predict without any support data      → zero_shot_loss
    for k in k_shot schedule:
        inner-adapt with k support samples
        evaluate on query set                          → test_loss(k)
        store entry in module.results_cache
```

The `results_cache` is a list-of-lists (per task, per k) holding losses (`zero_shot_loss_masked`, `test_loss_masked`) and metrics (`mae`, `mse`, ...). It feeds all downstream evaluation.

## Step 6: Post-processing (back in `main.py`)

After the pipeline finishes, `main.py` runs — each step is **wrapped in try/except** (a plotting failure never kills the run):

1. **Dataset profiling** — per-split window statistics.
2. **Health checks** — printed statistics over `results_cache`: NaN counts per k-shot, entries per task, and whether adaptation beats zero-shot on average.
3. **TFTTester** — per-task prediction plots → `output/<name>/plots/job_<JOBID>/`.
4. **SampleEfficiencyPlotter** — performance vs. k-shot curves (the thesis' central figure), reading windowing info from `data_config`.

Details on outputs: [Results and Reproducibility](https://github.com/Jorcont/thesis/wiki/Results-and-Reproducibility).

## Where to hook in your own experiment

| You want to change… | Go to | See |
|---|---|---|
| the data / windowing | `data/dataset_classes/`, `conf/data_configs.py` | [Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes) |
| task/episode composition | `samplers/`, `conf/sampler_configs.py` | [Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes) |
| the model architecture | `models/RegressionModels.py`, `conf/model_configs.py` | [Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes) |
| loss / masking behavior | `losses/`, `conf/loss_configs.py` | [Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes) |
| the meta-algorithm itself | `algorithms/Lightning*Module.py` | — |
| evaluation plots | `evaluation/` | — |