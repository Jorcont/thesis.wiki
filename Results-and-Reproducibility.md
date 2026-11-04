<html><head></head><body><p><br></p><h1><span>Results and Reproducibility</span></h1><p><span>This page describes what an experiment produces, where results are stored, and how to reproduce an experiment.</span></p><p><span>For related documentation, see:</span></p><ul><li><p><a href="https://github.com/Jorcont/thesis/wiki/Configuration"><span>Configuration</span></a></p></li><li><p><a href="https://github.com/Jorcont/thesis/wiki/Running-Experiments"><span>Running Experiments</span></a></p></li></ul><div><hr></div><h2><span>1. Output Folder Layout</span></h2><p><span>Every experiment writes its results into a dedicated output directory, determined by the </span><code><span>name</span></code><span> field in the YAML configuration.</span></p><h3><span>Directory Structure</span></h3><pre><code><span>output/&lt;name&gt;/
├── config_copy.yaml
├── checkpoints/
├── results/
└── plots/
    └── job_&lt;JOBID&gt;/</span></code></pre><h3><span>Directory Contents</span></h3>
File or Directory | Description
-- | --
config_copy.yaml | Copy of the YAML configuration used for the experiment
checkpoints/ | Saved model checkpoints
results/ | Evaluation outputs and tuning results, including the Optuna journal
plots/job_<JOBID>/ | Prediction plots and sample-efficiency curves

<p><span>For reliable comparisons, preserve the configuration, data, random seed, software environment, and checkpoint associated with each experiment.</span></p><div><hr></div><h2><span>Related Pages</span></h2><ul><li><p><a href="https://github.com/Jorcont/thesis/wiki/Configuration"><span>Configuration</span></a></p></li><li><p><a href="https://github.com/Jorcont/thesis/wiki/Running-Experiments"><span>Running Experiments</span></a></p></li><li><p><a href="https://github.com/Jorcont/thesis/wiki/Custom-Classes"><span>Custom Classes</span></a></p></li></ul></body></html># Results and Reproducibility

This page describes what an experiment produces, where results are stored, and how to reproduce an experiment.

For related documentation, see:

- [[Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)](https://github.com/Jorcont/thesis/wiki/Configuration)
- [[Running Experiments](https://github.com/Jorcont/thesis/wiki/Running-Experiments)](https://github.com/Jorcont/thesis/wiki/Running-Experiments)

---

## 1. Output Folder Layout

Every experiment writes its results into a dedicated output directory, determined by the `name` field in the YAML configuration.

### Directory Structure

```text
output/<name>/
├── config_copy.yaml
├── checkpoints/
├── results/
└── plots/
    └── job_<JOBID>/
```

### Directory Contents

| File or Directory | Description |
|---|---|
| `config_copy.yaml` | Copy of the YAML configuration used for the experiment |
| `checkpoints/` | Saved model checkpoints |
| `results/` | Evaluation outputs and tuning results, including the Optuna journal |
| `plots/job_<JOBID>/` | Prediction plots and sample-efficiency curves |

### Important Notes

**Configuration Copy**

The `config_copy.yaml` file is created automatically at startup.

Even if the original YAML file in `conf/yaml/` is modified later, the configuration copy preserves the settings used for the run.

This file serves as the **authoritative record of the experiment configuration**.

**Plot Organization**

Plot directories are organized by SLURM job ID:

```text
plots/job_<JOBID>/
```

For local experiments, the directory is:

```text
plots/job_local/
```

This allows experiments using the same name to retain plots from different SLURM jobs.

**Experiment Naming**

> [!WARNING]
> Reusing an experiment `name` can mix results from different runs. Always use a unique name for each experiment.

A recommended naming convention is:

```text
<dataset>_<model>_<algorithm>_<setting>_seed<seed>
```

For example:

```text
pv_timeseries_lstm_v2_best_anil_metalearn_seed25
```

---

## 2. Checkpoints

Checkpoint behavior is controlled through parameters defined at the **top level of the YAML configuration**, not inside `trainer_config`.

### Checkpoint Configuration Parameters

| Parameter | Description |
|---|---|
| `checkpoint_freq` | Save a checkpoint every N epochs |
| `keep_checkpoints` | Number of recent checkpoints to retain |
| `checkpoint_dir` | Override the default checkpoint save directory |
| `load_dir` | Base directory used when loading checkpoints |
| `checkpoint_to_load` | Filename of the checkpoint to load |

### Default Checkpoint Directory

```text
output/<name>/checkpoints/
```

Unless explicitly overridden, `checkpoint_dir` points to this location.

The `load_dir` defaults to `checkpoint_dir`.

A checkpoint is resolved using:

```python
checkpoint_path = load_dir / checkpoint_to_load
```

### 2.1 Training from Scratch

To train a model and save checkpoints regularly:

```yaml
meta_training_iter: 70

checkpoint_freq: 5

keep_checkpoints: 3
```

This configuration:

1. Runs 70 meta-training iterations.
2. Saves a checkpoint every five epochs.
3. Keeps the three most recent checkpoints.
4. Removes older checkpoints according to the pruning policy.

### 2.2 Test-Only Evaluation

To skip training and evaluate an existing checkpoint:

```yaml
meta_training_iter: 0

checkpoint_to_load: pv_anil_lstm_epoch=65.ckpt
```

Setting:

```yaml
meta_training_iter: 0
```

disables meta-training.

The specified checkpoint is loaded for evaluation.

> [!IMPORTANT]
> `checkpoint_to_load` expects a checkpoint filename. The complete path is constructed using `load_dir`.

### 2.3 Checkpoint Configuration Consistency

When loading a checkpoint, the pipeline compares the current run's `config_copy.yaml` with the configuration copy stored alongside the checkpoint.

This comparison is performed through:

```python
check_other_config()
```

If the configurations differ, the pipeline generates a warning.

The checkpoint may still load successfully, but the results might not be directly comparable.

Configuration mismatches can indicate changes in:

- Model architecture.
- Input feature dimensions.
- Forecast horizon.
- Historical input window.
- Dataset preprocessing.
- Training or evaluation settings.

> [!CAUTION]
> Treat configuration mismatch warnings seriously, particularly when comparing experiments. Changes to architecture or data windowing can invalidate direct comparisons between training and testing results.

---

## 3. Logs and Console Output

During execution, the pipeline prints information about configuration, initialization, training, evaluation, and completion.

### 3.1 Resolved Configuration

Immediately after loading the YAML file, the pipeline prints the resolved configuration.

This should be the first place to check if an experiment behaves unexpectedly.

Verify that:

- The correct model is selected.
- The intended dataset is loaded.
- The training algorithm is correct.
- The random seed matches the experiment.
- The expected hyperparameters are being used.

### 3.2 Random Seed Verification

The pipeline reports the random seed used for the experiment.

The seed is obtained from:

```yaml
seed: 42
```

If no seed is specified, the default value is:

```python
seed = 42
```

The pipeline initializes the random number generators for:

- PyTorch.
- NumPy.
- Python.

The initialization uses:

```python
pl.seed_everything(seed, workers=True)
```

### 3.3 Training Progress

Training logs include:

- Meta-training losses.
- Meta-validation losses.
- Training progress.
- Validation results.

The validation frequency is controlled by:

```yaml
validate_every: 5
```

The logging verbosity is controlled by the YAML parameter:

```yaml
logging_level: INFO
```

Alternatively, the logging level can be overridden through an environment variable:

```bash
LOG_LEVEL=INFO python main.py conf/yaml/my_experiment.yaml
```

### 3.4 Evaluation Health Checks

After meta-testing, the pipeline performs health checks on the results cache.

These checks include:

1. Number of evaluated tasks.
2. Number of entries for each k-shot setting.
3. NaN counts in masked losses.
4. Zero-shot versus adapted model performance.

The zero-shot versus adapted comparison helps determine whether inner-loop adaptation improves performance on average.

> [!NOTE]
> These health checks are useful for detecting evaluation problems, such as invalid loss values, missing task results, or ineffective adaptation.

### 3.5 Experiment Completion

At the end of execution, the pipeline reports:

- Total elapsed time.
- Job completion status.

### SLURM Log Files

For cluster experiments, standard output and error messages are written to the files specified by:

```bash
#SBATCH --output=<output_file>
#SBATCH --error=<error_file>
```

For parallel hyperparameter tuning, individual workers write separate logs:

```text
worker_<JOBID>_<i>.log
```

---

## 4. Evaluation Metrics

Evaluation metrics are selected through `metrics_config`.

For configuration details, see [[Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)](https://github.com/Jorcont/thesis/wiki/Configuration).

For PV forecasting, the pipeline uses the `Regression` metrics configuration.

### Available Metrics

| Metric | Description |
|---|---|
| `losses` | Task loss, such as quantile or pinball loss, for each k-shot setting |
| `mae` | Mean Absolute Error |
| `mse` | Mean Squared Error |
| `rmse` | Root Mean Squared Error |
| Zero-shot vs. adapted | Comparison of performance before and after inner-loop adaptation |

### 4.1 Mean Absolute Error (MAE)

MAE measures the average absolute difference between predictions and ground-truth values.

$$
\mathrm{MAE} = \frac{1}{N}\sum_{i=1}^{N}|y_i-\hat{y}_i|
$$

Lower MAE indicates better prediction accuracy.

### 4.2 Mean Squared Error (MSE)

MSE measures the average squared prediction error.

$$
\mathrm{MSE} = \frac{1}{N}\sum_{i=1}^{N}(y_i-\hat{y}_i)^2
$$

Because errors are squared, larger prediction errors receive greater penalties.

### 4.3 Root Mean Squared Error (RMSE)

RMSE is the square root of MSE.

$$
\mathrm{RMSE} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(y_i-\hat{y}_i)^2}
$$

RMSE has the same units as the target variable.

### 4.4 Zero-Shot vs. Adapted Performance

One of the main objectives of the meta-learning experiments is to measure how model performance changes after adapting to a new task.

**Zero-shot performance** refers to the model's performance before inner-loop adaptation.

**Adapted performance** refers to performance after using support samples from the target task.

For a k-shot experiment:

```text
Zero-shot prediction
        ↓
Evaluate initial performance
        ↓
Adapt using k support samples
        ↓
Evaluate adapted performance
        ↓
Compare results
```

This comparison is central to the sample-efficiency analysis.

---

## 5. Results Cache and Automatic Plotting

Evaluation results are stored in the Lightning module's:

```python
results_cache
```

The cache contains the results required for downstream analysis and visualization.

Two plotting components are executed automatically at the end of `main.py`.

### 5.1 SampleEfficiencyPlotter

The `SampleEfficiencyPlotter` generates **k-shot learning curves**.

These plots show how model performance changes as the number of available support samples increases.

Typical comparisons include:

- Zero-shot performance.
- Performance after adaptation with different numbers of samples.
- Sample-efficiency differences between models.
- Sample-efficiency differences between meta-learning algorithms.

These curves are a central result of the thesis.

### 5.2 TFTTester

The `TFTTester` generates prediction plots for individual tasks.

These plots compare:

- Ground-truth PV generation.
- Model predictions.

They provide a visual assessment of forecasting behavior.

### 5.3 Plotting Error Handling

Both plotting components are wrapped in `try`/`except` blocks.

Therefore, plotting failures are logged without necessarily invalidating the computed evaluation metrics.

> [!IMPORTANT]
> Always inspect the logs after an experiment finishes. Successful training and evaluation do not guarantee that all plots were generated.

---

## 6. Cross-Experiment Result Aggregation

The repository includes scripts for aggregating results across multiple experiments.

Examples include:

```text
aggregate_results.py
aggregate_results_trafo.py
```

These scripts collect evaluation outputs from different runs and generate summary files.

For example:

```text
aggregate_performance_mae.csv
```

Aggregated results can be used to compare:

- Different forecasting models.
- Meta-learning algorithms.
- Hyperparameter configurations.
- Random seeds.
- Different k-shot adaptation settings.

### Example Comparison

| Experiment | Model | Algorithm | Seed | Evaluation Metric |
|---|---|---|---|---|
| Experiment A | LSTM | ANIL | 25 | MAE |
| Experiment B | LSTM | MAML | 25 | MAE |
| Experiment C | TFT | ANIL | 25 | MAE |

The actual metric values are obtained from the aggregated result files.

---

## 7. Reproducing an Experiment

To reproduce an experiment, use the original configuration, random seed, and software environment.

### Step 1: Locate the Original Run

Find the experiment's output directory:

```text
output/<name>/
```

Locate the saved configuration:

```text
output/<name>/config_copy.yaml
```

This file contains the settings used by the original experiment.

### Step 2: Restore the Configuration

You can copy the configuration into:

```text
conf/yaml/
```

Alternatively, `main.py` can be pointed directly to the saved configuration.

### Step 3: Preserve the Random Seed

Keep the original seed unchanged.

For example:

```yaml
seed: 25
```

The pipeline initializes random number generators using:

```python
pl.seed_everything(seed, workers=True)
```

This helps reproduce:

- Task sampling.
- Model initialization.
- Training order.

### Step 4: Restore the Software Environment

Use the same environment and dependency versions as the original experiment.

The repository provides dependency specifications through:

```text
environment.yml
requirements.txt
```

Differences in software versions can affect numerical results.

Particularly relevant dependencies include:

- Python.
- PyTorch.
- PyTorch Lightning.
- CUDA.
- NumPy.

GPU and CPU execution can also produce slightly different numerical results.

### Step 5: Run the Experiment

Execute the saved configuration directly:

```bash
python main.py output/<run_name>/config_copy.yaml
```

Alternatively, execute a copied configuration from `conf/yaml/`:

```bash
python main.py conf/yaml/<your_config>.yaml
```

> [!WARNING]
> If the saved configuration contains the original experiment name, rerunning it may write results into the same output directory. Use a separate output location or experiment name when necessary to preserve the original results.

---

## 8. Sources of Non-Determinism

Using the same random seed improves reproducibility but does not always guarantee identical results.

Several factors can introduce numerical differences.

| Source | Possible Effect | Mitigation |
|---|---|---|
| CUDA nondeterministic kernels | Small numerical differences between GPU executions | Configure deterministic CUDA behavior where supported |
| Different PyTorch/CUDA versions | Changes in numerical operations | Preserve software versions |
| CPU vs. GPU execution | Differences in floating-point calculations | Use consistent hardware where possible |
| External data modifications | Changes in task construction or model inputs | Freeze the input dataset |
| Changes to `excluded_plants.txt` | Changes in available plants and data windowing | Preserve the original exclusion list |

### 8.1 CUDA Determinism

For CUDA-based experiments, the following environment variable can help support deterministic behavior:

```bash
export CUBLAS_WORKSPACE_CONFIG=:4096:8
```

This should be set before launching the Python process.

For example:

```bash
export CUBLAS_WORKSPACE_CONFIG=:4096:8

python main.py conf/yaml/my_experiment.yaml
```

> [!NOTE]
> Setting `CUBLAS_WORKSPACE_CONFIG` alone does not guarantee complete determinism. Some GPU operations may still produce small numerical differences.

### 8.2 Dataset Consistency

The input data must remain unchanged when reproducing experiments.

For PV forecasting, the relevant data directory is:

```text
data/PV_data/
```

Changes to the data can affect:

- Available PV plants.
- Time-series windows.
- Training and testing samples.
- Task sampling.
- Evaluation results.

The file:

```text
excluded_plants.txt
```

also influences dataset construction.

Preserve its contents when reproducing experiments.

---

## 9. Reproducibility Checklist

Before rerunning or comparing experiments, verify the following:

- [ ] The original `config_copy.yaml` is available.
- [ ] The correct model and algorithm are selected.
- [ ] The same random seed is used.
- [ ] The original dataset is available and unchanged.
- [ ] The contents of `excluded_plants.txt` are preserved.
- [ ] The same preprocessing and windowing settings are used.
- [ ] The original dependency versions are available.
- [ ] The same checkpoint is loaded for test-only evaluation.
- [ ] Checkpoint configuration warnings have been reviewed.
- [ ] The output directory does not overwrite important previous results.
- [ ] Evaluation metrics are generated successfully.
- [ ] Sample-efficiency plots are generated.
- [ ] Prediction plots are generated.
- [ ] The logs contain no unexplained NaN values or evaluation errors.

---

## 10. Summary

The pipeline provides several mechanisms to support experiment tracking and reproducibility.

| Mechanism | Purpose |
|---|---|
| `config_copy.yaml` | Preserves the configuration used for a run |
| Random seed | Controls random initialization and sampling |
| Checkpoints | Saves model states for later evaluation |
| `results_cache` | Stores evaluation results for analysis |
| `SampleEfficiencyPlotter` | Generates k-shot performance curves |
| `TFTTester` | Generates prediction plots |
| Aggregation scripts | Combine results from multiple experiments |
| SLURM logs | Record execution details and errors |
| Optuna journal | Stores hyperparameter optimization history |

For reliable comparisons, preserve the configuration, data, random seed, software environment, and checkpoint associated with each experiment.

---

## Related Pages

- [[Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)](https://github.com/Jorcont/thesis/wiki/Configuration)
- [[Running Experiments](https://github.com/Jorcont/thesis/wiki/Running-Experiments)](https://github.com/Jorcont/thesis/wiki/Running-Experiments)
- [[Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes)](https://github.com/Jorcont/thesis/wiki/Custom-Classes)