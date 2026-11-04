# Configuration

The project is configured through a single YAML file passed to `main.py`:

```bash
python main.py conf/yaml/<your_config>.yaml
```

All settings flow through one central class, `PipelineParams` in `conf/configs.py`. **Every top-level YAML key becomes an attribute of `PipelineParams`**, and each nested `*_config` block is forwarded to a dedicated config class.

## Overview: How a YAML file is processed

```
YAML file (e.g. conf/yaml/smoke_test.yaml)
        │
        ▼
main.py ── loads YAML → PipelineParams(config_path=..., **yaml_dict)
        │
        ▼
PipelineParams (conf/configs.py)
   ├── resolves output/checkpoint paths
   ├── dynamically imports dataset class (data_config.name)
   ├── builds sub-configs (data, sampler, model, loss, metrics, trainer)
   └── creates the pipeline object (algorithm × lightning)
```

The YAML file is structured into sections:

| Section | Purpose |
|---|---|
| **Top-level settings** | Experiment identity, algorithm, device, seed, training hyperparameters |
| **`data_config`** | Dataset selection & windowing parameters |
| **`task_sampler_config`** | Task/episode composition |
| **`model_config`** | Model architecture & hyperparameters |
| **`loss_config`** | Loss function selection & parameters |
| **`metrics_config`** | Evaluation metrics |
| **`trainer_config`** | PyTorch Lightning Trainer arguments |
| **Checkpointing & validation** | Save/load behavior, validation frequency |
| **`tune_config`** *(optional)* | Hyperparameter tuning via Optuna |

---

## Top-level settings

| Key | Type / Choices | Description |
|---|---|---|
| `name` | `str` — **mandatory** | Experiment name; used for all output/checkpoint/results folders |
| `algorithm` | `MAML`, `ANIL`, `RL2` | Meta-learning algorithm |
| `lightning` | `bool` | Use the PyTorch Lightning pipeline (expected `true`) |
| `baseline` | `bool` | If `true`: ordinary single-task training instead of meta-training |
| `device` | `cpu`, `cuda`, `cuda:0` | Compute device |
| `seed` | `int` | Global random seed (fallback: `42`), applied via `pl.seed_everything` |
| `logging_level` | `DEBUG` … `CRITICAL` | Log verbosity for the whole pipeline |
| `meta_training_iter` | `int` | Number of meta-training epochs. **If `0`, meta-training is skipped** |
| `meta_lr` | `float` | Outer (meta) learning rate |
| `fast_lr` | `float` or dict | Inner (fast) learning rate; dict allows per-parameter rates |
| `adaptation_steps` | `int` | Number of inner gradient steps per task |
| `first_order` | `bool` | First-order approximation (no second-order gradients) |
| `weight_decay` | `float` | Optimizer weight decay |
| `inner_batch_size` | `int`, optional | Inner-loop batch size |
| `zero_target_threshold` | `float` | Threshold for masking zero targets in the loss |

## Checkpointing & validation settings

| Key | Type | Description |
|---|---|---|
| `checkpoint_to_load` | `str`, optional | Checkpoint filename to load (from `load_dir`); empty = train from scratch |
| `checkpoint_dir` | `str`, optional | Where to **save** checkpoints (default: `<output>/<name>/checkpoints`) |
| `load_dir` | `str`, optional | Where to load checkpoints from (default: `checkpoint_dir`) |
| `keep_checkpoints` | `int` | Maximum number of checkpoints kept |
| `checkpoint_freq` | `int` | Save a checkpoint every N epochs |
| `validate_every` | `int` | Run meta-validation every N epochs |
| `print_meta_val` | `bool` | Print/evaluate meta-validation results |

---

## The `*_config` blocks: `name` + `config` pattern

Every component block follows the same pattern:

| YAML block | Resolved by | `name` selects | Example |
|---|---|---|---|
| `data_config` | `DataConfig` | Dataset, imported as `data.dataset_classes.<name>Dataset` | `PVTimeSeries` |
| `task_sampler_config` | `SamplerConfig` | Task sampler (episode composition) | `PVTimeSeriesV2` |
| `model_config` | `ModelConfig` | Model architecture | `LSTMRegressor` |
| `loss_config` | `LossConfig` | Loss function | `Quantile` |
| `metrics_config` | `MetricsConfig` | Metric set | `Regression` |
| `trainer_config` | `TrainerConfig` | Lightning `Trainer` kwargs (no `name`) | — |

```yaml
data_config:
  name: PVTimeSeries      # ← which component class to use
  config:                 # ← parameters passed to that class
    look_back_steps: 288
    look_ahead_steps: 96
```

**To add a new component**, implement the class in the corresponding package following the naming convention, and it becomes selectable via `name` (see [Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes)).

### `data_config` — dataset & windowing

| Key | Description |
|---|---|
| `plants_dir` | Directory containing the PV plant data |
| `excluded_plants_txt` | File listing plants excluded (e.g. via NaN audit) |
| `look_back_steps` | Input window length (288 = 3 days @ 15 min) |
| `look_ahead_steps` | Forecast horizon (96 = 1 day @ 15 min) |
| `window_stride` | Step between consecutive windows |
| `gap` | Gap between support and query window |
| `max_windows_train` / `max_windows_test` | Cap on windows per plant |
| `train_ratio` | Train share of the data |
| `theta_support` / `theta_query` | Support/query filtering thresholds |
| `random_sampling` | Random vs. sequential window sampling |

### `task_sampler_config` — task composition

| Key | Description |
|---|---|
| `N_train` / `N_val` / `N_test` | Number of tasks per train/val/test episode |
| `splits` | Ratio split, e.g. `[0.8, 0.1, 0.1]` |
| `num_workers` | DataLoader workers |

### `model_config` — architecture

Keys depend on the selected model. For `LSTMRegressor`:

| Key | Description |
|---|---|
| `hidden_size` | LSTM hidden dimension |
| `num_layers` | Number of LSTM layers |
| `input_size` | Number of input features per timestep |
| `output_size` | Output dimension (e.g. number of quantiles) |
| `dropout` | Dropout rate |
| `look_ahead` | Forecast horizon (must match `look_ahead_steps`) |

### `loss_config`

For `Quantile` loss:

| Key | Description |
|---|---|
| `quantiles` | List of quantile levels, e.g. `[0.1, 0.5, 0.9]` |
| `median_only` | Use only the median (point forecast) |

### `metrics_config`

| Key | Description |
|---|---|
| `metric_keys` | Metrics computed, e.g. `losses`, `mae`, `mse`, `rmse` |
| `sample_efficiency` | Evaluate performance per k-shot |
| `generalization` | Evaluate cross-task generalization |
| `print_results` | Print metric tables to console |

### `trainer_config` — Lightning Trainer

Accepts standard **PyTorch Lightning `Trainer` arguments**. Some are set automatically and should **not** be set here:

| Key | Description | Set manually? |
|---|---|---|
| `accelerator` | Device accelerator | ❌ derived from `device` |
| `max_epochs` | Training epochs | ❌ derived from `meta_training_iter` |
| `check_val_every_n_epoch` | Validation frequency | ❌ derived from `validate_every` |
| `devices` | Number of devices | ✅ |
| `limit_train_batches` | Cap training batches per epoch | ✅ |
| `limit_val_batches` / `limit_test_batches` | Cap val/test batches | ✅ |
| `num_sanity_val_steps` | Sanity-check steps before training | ✅ |

---

## Where configurations are set up: `conf/configs.py`

`PipelineParams` is a dataclass and the **single source of truth** for the experiment. In `__post_init__` it:

1. Configures logging per `logging_level`
2. Resolves output paths and **clones the used YAML** to `<output>/<name>/config_copy.yaml` for reproducibility
3. Dynamically imports the dataset class from `data_config.name`
4. Instantiates all sub-configs → builds `sampler`, `model`, `metrics`
5. If `lightning: true`: builds the Lightning trainer, selects the module class by `algorithm` (wrapped in baseline mode if `baseline: true`), loads `checkpoint_to_load` if given
6. Creates the pipeline object (`LightningPipeline`)

> ⚠️ **Avoid modifying `configs.py` directly.** New components should be added through the `conf/*_configs.py` files (see [Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes)).

## Tips & pitfalls

- **`meta_training_iter: 0`** → meta-training is skipped; useful for test-only runs with `checkpoint_to_load`.
- **`name` must be unique** — outputs are written to `<output>/<name>/`.
- **YAML numbers:** write floats in scientific notation as `1.0e-5` (with decimal point) — `1e-5` is parsed as a *string*.
- The `config_copy.yaml` in the output folder is the authoritative record of a run's settings.