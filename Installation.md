
<html><head></head><body><p><br></p><h1><span>Introduction and setup</span></h1><p><span>The pipeline is built from interchangeable components: </span><strong><span>dataset</span></strong><span>, </span><strong><span>task sampler</span></strong><span>, </span><strong><span>model</span></strong><span>, </span><strong><span>loss function</span></strong><span>, and </span><strong><span>metrics</span></strong><span>. Each is selected in the YAML file via its </span><code><span>name</span></code><span> + </span><code><span>config</span></code><span> block (see </span><a href="https://github.com/Jorcont/thesis/wiki/Configuration"><span>Configuration</span></a><span>).</span></p><p><span>This page explains </span><strong><span>how components are registered</span></strong><span> and how to </span><strong><span>add your own</span></strong><span>, using the </span><strong><span>PV forecasting (regression)</span></strong><span> path as the running example.</span></p><div><hr></div><h2><span>1. The Registration Mechanism</span></h2><p><span>There is no auto-discovery or plugin system for most components. Each component type has a </span><strong><span>config class</span></strong><span> in </span><code><span>conf/</span></code><span> with two members:</span></p><ul><li><p><span>A </span><code><span>name</span></code><span> field restricted by </span><code><span>typing.Literal[...]</span></code><span> (the allowed names).</span></p></li><li><p><span>A </span><code><span>__post_init__</span></code><span> method that maps each </span><code><span>name</span></code><span> to a class via </span><code><span>if</span></code><span>/</span><code><span>elif</span></code><span> branches.</span></p></li></ul><h3><span>Example: Model Registration</span></h3><pre><code><span>@dataclass
</body></html># Installation and Setup

This page covers everything needed before running your first experiment, including setting up the software environment, installing dependencies, preparing the PV datasets, and verifying the installation.

---

## 1. Requirements

Before installing the project, ensure that your system meets the following requirements.

### Software Requirements

| Component | Requirement |
|---|---|
| Python | See `environment.yml` for the exact version |
| PyTorch | Version specified in the environment files |
| CUDA | Required for GPU acceleration (NVIDIA) |
| Conda | Recommended for environment management |
| SLURM | Optional, for cluster execution and parallel tuning |

### Hardware Requirements

| Resource | Recommended Specification |
|---|---|
| CPU RAM | Approximately 120 GB for CPU-based experiments |
| GPU Memory | Approximately 10 GB for GPU-based experiments |
| GPU | Optional but strongly recommended for full training runs |
| Cluster | SLURM-compatible cluster for large experiments |

> [!NOTE]
> GPU acceleration is optional. The pipeline can run on CPUs, but full training experiments may require significantly more time and memory.

For additional information, see [[Hardware Requirements](https://github.com/Jorcont/thesis/wiki/Troubleshooting#hardware-requirements)](https://github.com/Jorcont/thesis/wiki/Troubleshooting#hardware-requirements).

### Dependency Files

The repository contains two dependency specification files.

| File | Purpose |
|---|---|
| `environment.yml` | **Recommended.** Creates the complete Conda environment with the project's specified dependencies |
| `requirements.txt` | Installs Python packages into an existing environment using pip |

The recommended Conda environment is named:

```text
meta-netze
```

---

## 2. Conda Setup (Recommended)

Using Conda is the recommended installation method because it provides a consistent environment for running and reproducing experiments.

### Step 1: Clone the Repository

Clone the project repository:

```bash
git clone https://github.com/Jorcont/thesis.git
```

Navigate to the project directory:

```bash
cd thesis
```

### Step 2: Create the Conda Environment

Create the environment using the dependency specification:

```bash
conda env create -f environment.yml
```

Conda will install the dependencies defined in `environment.yml`.

### Step 3: Activate the Environment

Activate the environment:

```bash
conda activate meta-netze
```

The terminal should now indicate that the `meta-netze` environment is active.

### Step 4: Verify the Installation

Check that PyTorch is installed correctly:

```bash
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

Example output:

```text
2.x.x True
```

The first value represents the installed PyTorch version.

The second value indicates whether CUDA is available:

- `True`: PyTorch can access a CUDA-compatible GPU.
- `False`: CUDA is unavailable, and execution will use the CPU unless another supported accelerator is configured.

> [!IMPORTANT]
> A `False` result does not necessarily indicate a failed installation. It is expected on systems without a compatible GPU.

---

## 3. Pip Alternative

If Conda is unavailable or you prefer to use an existing Python installation, the project dependencies can also be installed using pip.

### Step 1: Create a Virtual Environment

```bash
python -m venv meta-netze
```

### Step 2: Activate the Environment

On Linux or macOS:

```bash
source meta-netze/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Verify the Installation

```bash
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

> [!NOTE]
> The pip installation may not reproduce every system-level dependency specified in `environment.yml`. Conda is recommended when reproducing the original experimental environment.

---

## 4. Data Preparation

> [!WARNING]
> **The PV datasets are not included in this repository and cannot be shared.**
>
> The datasets were provided by third parties under licenses that do not permit redistribution.
>
> Consequently, the experimental results cannot be reproduced using this repository alone. Users must obtain access to equivalent PV plant data independently.

### 4.1 Expected Data Location

By default, the pipeline expects the PV datasets in:

```text
data/PV_data/
```

The location can be changed through the YAML configuration parameter:

```yaml
data_config:
  config:
    plants_dir: data/PV_data/
```

### 4.2 Expected Data Format

The pipeline expects one Parquet file per PV plant.

| Property | Requirement |
|---|---|
| File format | `.parquet` |
| File organization | One file per PV plant |
| Temporal resolution | 15 minutes |
| Rows | One row per timestamp |
| Index | Timestamp index |
| Columns | Input features and the power target |

The exact required feature columns are defined in:

```text
data/dataset_classes/PVTimeSeriesDatasetV2.py
```

Specifically, refer to:

```python
FEATURE_COLS
```

### 4.3 Example Directory Structure

```text
data/
└── PV_data/
    ├── plant_A.parquet
    ├── plant_B.parquet
    ├── plant_C.parquet
    └── ...
```

Each file represents the time-series data for an individual PV plant.

### 4.4 Data Compatibility

Before running an experiment, ensure that:

1. The files use the expected Parquet format.
2. Each file contains a timestamp index.
3. The temporal resolution matches the expected 15-minute intervals.
4. The required feature columns are present.
5. The target variable is available.
6. The column names match those expected by the dataset implementation.

> [!IMPORTANT]
> Missing columns or incompatible column names can cause dataset initialization to fail.
>
> Compare the columns in your Parquet files against `FEATURE_COLS` in `PVTimeSeriesDatasetV2.py` and the ones in the .yaml file.

---

## 5. Data Validation and Excluded Plants

The pipeline uses an exclusion list to prevent PV plants containing corrupt or missing data from being included in experiments.

### 5.1 Excluded Plants

The exclusion list is configured through:

```text
data_config.config.excluded_plants_txt
```

This parameter points to a text file containing plants that should be excluded.

The exclusion list is generated by the dataset's NaN audit process.

Plants identified as unsuitable because of missing or corrupt data are skipped during dataset construction.

### 5.2 Using Your Own Dataset

If you replace the original PV dataset with your own data:

1. Place the Parquet files in the configured `plants_dir`.
2. Verify that the required columns are available.
3. Run the NaN audit on the new dataset.
4. Generate or update the excluded-plants list.
5. Verify that the YAML configuration references the correct exclusion file.
6. Run a smoke test before starting full training.

> [!CAUTION]
> An exclusion list generated from a different dataset may not be appropriate for your data. Re-run the audit whenever the underlying PV dataset changes.

### 5.3 Data Validation Checklist

Before running an experiment, verify the following:

- [ ] The PV data directory exists.
- [ ] Each PV plant has its own `.parquet` file.
- [ ] The timestamp index is correctly formatted.
- [ ] The expected 15-minute resolution is present.
- [ ] All required feature columns exist.
- [ ] The power target column is available.
- [ ] The NaN audit has been performed.
- [ ] The excluded-plants list is up to date.
- [ ] The YAML configuration points to the correct data directory.

---

## 6. First Run: Smoke Test

Before starting a full training experiment, run a small CPU-based smoke test.

A smoke test verifies that the environment, dataset, configuration, and training pipeline work together.

### 6.1 Activate the Environment

```bash
conda activate meta-netze
```

Navigate to the repository directory.

### 6.2 Select a Smoke-Test Configuration

Use a YAML configuration with:

- A small number of training iterations.
- A limited number of training batches.
- A limited number of validation batches.
- CPU execution.

For example, a smoke-test configuration may use:

```yaml
meta_training_iter: 2
device: "cpu"
trainer_config:
  limit_train_batches: 5
  limit_val_batches: 5
```

> [!NOTE]
> The example illustrates the intended smoke-test settings. Check the project's configuration schema for the exact placement of these parameters.

### 6.3 Execute the Smoke Test

Run:

```bash
python main.py conf/yaml/smoke_test.yaml
```

### 6.4 Expected Behavior

A successful smoke test should demonstrate the following.

**1. Configuration Loading**

The resolved configuration is printed immediately after startup.

This confirms that the YAML file was loaded and parsed.

**2. Dataset Initialization**

Dataset statistics are successfully loaded from:

```text
data/PV_data/
```

**3. Training Execution**

The pipeline completes a small number of training iterations without errors or NaN losses.

**4. Output Generation**

The experiment generates output files in:

```text
output/<smoke_name>/
```

Prediction plots and other visualizations, when produced by the configured test, are stored under:

```text
output/<smoke_name>/plots/
```

### 6.5 Expected Output Structure

```text
output/
└── <smoke_name>/
    ├── config_copy.yaml
    ├── checkpoints/
    ├── results/
    └── plots/
```

The exact contents depend on which training, evaluation, and plotting stages are enabled.

---

## 7. Troubleshooting Installation Problems

If the smoke test fails, check the following common issues.

### 7.1 Conda Environment Not Found

If the environment cannot be activated:

```bash
conda activate meta-netze
```

Check the available environments:

```bash
conda env list
```

If `meta-netze` is missing, create it:

```bash
conda env create -f environment.yml
```

### 7.2 PyTorch Import Error

If PyTorch cannot be imported:

```bash
python -c "import torch"
```

Verify that the correct environment is active:

```bash
which python
```

Then check the installed packages:

```bash
pip list
```

### 7.3 CUDA Not Available

Check CUDA availability:

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

On systems with NVIDIA GPUs, inspect the GPU:

```bash
nvidia-smi
```

If CUDA is unavailable, verify that the installed PyTorch build, NVIDIA driver, and GPU are compatible.

### 7.4 Dataset Directory Not Found

Verify that the configured directory exists:

```bash
ls data/PV_data/
```

If the directory differs from the default, update:

```yaml
data_config:
  config:
    plants_dir: /path/to/your/PV_data/
```

### 7.5 Missing Feature Columns

If dataset initialization fails because of missing columns, inspect the expected feature names in:

```text
data/dataset_classes/PVTimeSeriesDatasetV2.py
```

Compare the Parquet columns against:

```python
FEATURE_COLS
```

### 7.6 YAML Configuration Errors

If the experiment fails during configuration loading:

- Check the YAML indentation.
- Verify the configuration parameter names.
- Confirm that the selected component names are supported.
- Check that the supplied parameters match the corresponding configuration dataclasses.

For more information, see [[Troubleshooting](https://github.com/Jorcont/thesis/wiki/Troubleshooting)](https://github.com/Jorcont/thesis/wiki/Troubleshooting).

---

## 8. Installation Checklist

Before starting a full experiment, confirm that:

- [ ] The repository has been cloned.
- [ ] The correct Python environment has been created.
- [ ] The `meta-netze` environment is activated.
- [ ] PyTorch imports successfully.
- [ ] CUDA availability has been checked.
- [ ] All required dependencies are installed.
- [ ] The PV datasets are available.
- [ ] The dataset directory is correctly configured.
- [ ] The expected Parquet columns are present.
- [ ] The NaN audit and plant exclusion process are complete.
- [ ] A smoke test has been executed successfully.
- [ ] The expected output directory has been created.
- [ ] The logs contain no critical errors.

---

## 9. Next Steps

After completing the installation and successfully running a smoke test, continue with the following documentation:

| Page | Description |
|---|---|
| [[Code Workflow](https://github.com/Jorcont/thesis/wiki/Code-Workflow)](https://github.com/Jorcont/thesis/wiki/Code-Workflow) | Understand how the pipeline executes an experiment |
| [[Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)](https://github.com/Jorcont/thesis/wiki/Configuration) | Learn how to configure datasets, models, training algorithms, and evaluation |
| [[Running Experiments](https://github.com/Jorcont/thesis/wiki/Running-Experiments)](https://github.com/Jorcont/thesis/wiki/Running-Experiments) | Run experiments locally or submit jobs to SLURM |
| [[Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes)](https://github.com/Jorcont/thesis/wiki/Custom-Classes) | Extend the pipeline with new components |
| [[Results and Reproducibility](https://github.com/Jorcont/thesis/wiki/Results-and-Reproducibility)](https://github.com/Jorcont/thesis/wiki/Results-and-Reproducibility) | Understand experiment outputs, checkpoints, metrics, and reproducibility |