<html><head></head><body><p><br></p><h1><span>Custom Classes</span></h1><p><span>The pipeline is built from interchangeable components: </span><strong><span>dataset</span></strong><span>, </span><strong><span>task sampler</span></strong><span>, </span><strong><span>model</span></strong><span>, </span><strong><span>loss function</span></strong><span>, and </span><strong><span>metrics</span></strong><span>. Each is selected in the YAML file via its </span><code><span>name</span></code><span> + </span><code><span>config</span></code><span> block (see </span><a href="https://github.com/Jorcont/thesis/wiki/Configuration"><span>Configuration</span></a><span>).</span></p><p><span>This page explains </span><strong><span>how components are registered</span></strong><span> and how to </span><strong><span>add your own</span></strong><span>, using the </span><strong><span>PV forecasting (regression)</span></strong><span> path as the running example.</span></p><div><hr></div><h2><span>1. The Registration Mechanism</span></h2><p><span>There is no auto-discovery or plugin system for most components. Each component type has a </span><strong><span>config class</span></strong><span> in </span><code><span>conf/</span></code><span> with two members:</span></p><ul><li><p><span>A </span><code><span>name</span></code><span> field restricted by </span><code><span>typing.Literal[...]</span></code><span> (the allowed names).</span></p></li><li><p><span>A </span><code><span>__post_init__</span></code><span> method that maps each </span><code><span>name</span></code><span> to a class via </span><code><span>if</span></code><span>/</span><code><span>elif</span></code><span> branches.</span></p></li></ul><h3><span>Example: Model Registration</span></h3><pre><code><span>@dataclass
class ModelConfig:
    name: Literal[
        "LSTMRegressor",
        "TFTRegressor",
        "TCNRegressor",
        ...
    ] = None

    config: dict = field(default_factory=dict)

    def __post_init__(self) -&gt; None:
        if self.name == "LSTMRegressor":
            self.config = LSTMRegressorConfig(**self.config).__dict__
            self.model = LSTMRegressor(**self.config)

        elif self.name == "TFTRegressor":
            ...

        else:
            raise ValueError(f"Unknown model name: {self.name}")</span></code></pre><h3><span>Three Steps to Add a Component</span></h3><p><span>The following steps apply to every config class:</span></p><ol start="1"><li><p><strong><span>Create a sub-config dataclass</span></strong><span>, such as </span><code><span>MyModelConfig</span></code><span>, containing the component's parameters and default values.</span></p></li><li><p><strong><span>Register the name</span></strong><span> by adding it to the </span><code><span>Literal[...]</span></code><span> list of the corresponding config class.</span></p></li><li><p><strong><span>Add an initialization branch</span></strong><span> in </span><code><span>__post_init__</span></code><span> that instantiates your class.</span></p></li></ol><h3><span>Special Case: Dataset Registration</span></h3><p><span>Datasets follow a slightly different convention. They are resolved </span><strong><span>dynamically by name</span></strong><span> in </span><code><span>configs.py</span></code><span>.</span></p><pre><code><span>dataset_class_name = data_config["name"] + "Dataset"

dataset_class = getattr(
    import_module(f"data.dataset_classes.{dataset_class_name}"),
    dataset_class_name,
)</span></code></pre><p><span>For example, a dataset named </span><code><span>MyPV</span></code><span> must be implemented as:</span></p><p><strong><span>File:</span></strong></p><pre><code><span>data/dataset_classes/MyPVDataset.py</span></code></pre><p><strong><span>Class:</span></strong></p><pre><code><span>class MyPVDataset:
    ...</span></code></pre><p><span>No changes to a config class are required for dataset registration.</span></p><div><hr></div><h2><span>2. Overview of Available Components</span></h2><p><span>The following table summarizes the main configuration classes and their PV-relevant implementations.</span></p>
Component | Config File | Config Class | PV-Relevant Names
-- | -- | -- | --
Dataset | conf/data_configs.py | DataConfig | PVTimeSeries, PVTimeSeriesV2
Task Sampler | conf/sampler_configs.py | SamplerConfig | PVTimeSeries → PVTaskSampler, PVTimeSeriesV2 → PVTaskSamplerV2
Model | conf/model_configs.py | ModelConfig | LSTMRegressor, TFTRegressor, TCNRegressor, PF_TFT
Loss | conf/loss_configs.py | LossConfig | Quantile, MSE, L1, TCNMSELoss, TCNHuberLoss
Metrics | conf/metrics_configs.py | MetricsConfig | Regression

<p><strong><span>Exception:</span></strong><span> Datasets are imported dynamically using their names and therefore do not require explicit registration in a configuration class.</span></p><p><span>For further details on configuring experiments, see the </span><a href="https://github.com/Jorcont/thesis/wiki/Configuration"><span>Configuration Wiki</span></a><span>.</span></p></body></html># Custom Classes

The pipeline is built from interchangeable components: **dataset**, **task sampler**, **model**, **loss function**, and **metrics**. Each is selected in the YAML file via its `name` + `config` block (see [[Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)](https://github.com/Jorcont/thesis/wiki/Configuration)).

This page explains **how components are registered** and how to **add your own**, using the **PV forecasting (regression)** path as the running example.

---

## 1. The Registration Mechanism

There is no auto-discovery or plugin system for most components. Each component type has a **config class** in `conf/` with two members:

- A `name` field restricted by `typing.Literal[...]` (the allowed names).
- A `__post_init__` method that maps each `name` to a class via `if`/`elif` branches.

### Example: Model Registration

```python
@dataclass
class ModelConfig:
    name: Literal[
        "LSTMRegressor",
        "TFTRegressor",
        "TCNRegressor",
        ...
    ] = None

    config: dict = field(default_factory=dict)

    def __post_init__(self) -> None:
        if self.name == "LSTMRegressor":
            self.config = LSTMRegressorConfig(**self.config).__dict__
            self.model = LSTMRegressor(**self.config)

        elif self.name == "TFTRegressor":
            ...

        else:
            raise ValueError(f"Unknown model name: {self.name}")
```

### Three Steps to Add a Component

The following steps apply to every config class:

1. **Create a sub-config dataclass**, such as `MyModelConfig`, containing the component's parameters and default values.
2. **Register the name** by adding it to the `Literal[...]` list of the corresponding config class.
3. **Add an initialization branch** in `__post_init__` that instantiates your class.

### Special Case: Dataset Registration

Datasets follow a slightly different convention. They are resolved **dynamically by name** in `configs.py`.

```python
dataset_class_name = data_config["name"] + "Dataset"

dataset_class = getattr(
    import_module(f"data.dataset_classes.{dataset_class_name}"),
    dataset_class_name,
)
```

For example, a dataset named `MyPV` must be implemented as:

**File:**
```text
data/dataset_classes/MyPVDataset.py
```

**Class:**
```python
class MyPVDataset:
    ...
```

No changes to a config class are required for dataset registration.

---

## 2. Overview of Available Components

The following table summarizes the main configuration classes and their PV-relevant implementations.

| Component | Config File | Config Class | PV-Relevant Names |
|---|---|---|---|
| Dataset | `conf/data_configs.py` | `DataConfig` | `PVTimeSeries`, `PVTimeSeriesV2` |
| Task Sampler | `conf/sampler_configs.py` | `SamplerConfig` | `PVTimeSeries` → `PVTaskSampler`, `PVTimeSeriesV2` → `PVTaskSamplerV2` |
| Model | `conf/model_configs.py` | `ModelConfig` | `LSTMRegressor`, `TFTRegressor`, `TCNRegressor`, `PF_TFT` |
| Loss | `conf/loss_configs.py` | `LossConfig` | `Quantile`, `MSE`, `L1`, `TCNMSELoss`, `TCNHuberLoss` |
| Metrics | `conf/metrics_configs.py` | `MetricsConfig` | `Regression` |

> [!WARNING]
> Names such as `PEARLSAC`, `ProtoPNet`, and `ContextQFunction` (models), as well as `RLDataset`, `ImageDataset`, and `AudioDataset` (data), originate from the generic meta-learning framework on which this project was built. They are not relevant to PV forecasting.

---

## 3. The PV Regression Path

A typical PV forecasting experiment connects the components through the YAML configuration.

### Example Configuration

```yaml
data_config:
  name: PVTimeSeries

task_sampler_config:
  name: PVTimeSeriesV2  # PVTaskSamplerV2

model_config:
  name: LSTMRegressor   # or TFTRegressor / PF_TFT

loss_config:
  name: Quantile

metrics_config:
  name: Regression
```

Each component is initialized according to its configuration class.

The resulting pipeline consists of:

1. **Dataset:** Loads and prepares PV time-series data.
2. **Task sampler:** Constructs and splits tasks for meta-learning.
3. **Model:** Generates PV forecasts.
4. **Loss function:** Computes the training objective.
5. **Metrics:** Evaluates regression performance.

---

## 4. Models

All regression models follow the same input/output contract and use an **ANIL-compatible two-part architecture**.

### Input and Output Shapes

```text
Input:  [B, look_back, input_size]

Output: [B, look_ahead, output_size]
```

Where:

- `B`: Batch size.
- `look_back`: Number of historical time steps.
- `input_size`: Number of input features.
- `look_ahead`: Number of forecast time steps.
- `output_size`: Number of predicted features.

### Model Architecture

Each model exposes two main components:

| Attribute | Description | ANIL Behavior |
|---|---|---|
| `self.features` | Body (encoder or feature extractor) | Frozen during the ANIL inner loop |
| `self.head` | Output projection layer | Adapted during the ANIL inner loop |
| `forward(x)` | Computes `head(features(x))` | Used by MAML and inference |

### Available Regression Models

#### 4.1 LSTMRegressor

An LSTM encoder–decoder architecture with a linear output head.

- **Body:** LSTM encoder–decoder.
- **Head:** Linear projection.
- **Decoder input:** Zero-valued inputs.
- **Context:** The hidden state carries information from the input sequence.

#### 4.2 TFTRegressor

A lightweight Temporal Fusion Transformer implementation designed for compatibility with MAML and ANIL.

**Architecture:**

```text
Variable Selection Network (VSN)
            ↓
       LSTM Encoder
            ↓
      Cross-Attention
            ↓
Gated Residual Network (GRN)
            ↓
         MLP Head
            ↓
        Prediction
```

**Important constraint:**

```python
hidden_size % num_heads == 0
```

The `hidden_size` must be divisible by `num_heads`.

#### 4.3 TCNRegressor

A Temporal Convolutional Network with dilated convolutions.

- **Body:** Non-causal dilated TCN.
- **Head:** Interpolation to the forecast horizon.
- **Padding:** Symmetric padding.
- **Kernel constraint:** `kernel_size` must be odd.

The model also warns when its receptive field is smaller than `look_back`.

#### 4.4 PF_TFT

A wrapper around the `pytorch_forecasting` Temporal Fusion Transformer.

- Uses the `PlainTFT` wrapper.
- Instantiated using `from_dataset()`.
- Uses a minimal dataset schema defined in `PF_TFTConfig`.
- Expects dictionary inputs in PyTorch Forecasting format instead of standard tensors.

### Checklist: Adding a New Regression Model

1. Subclass `nn.Module`.
2. Accept a single configuration dictionary in `__init__`.
3. Expose `self.features` and `self.head` for ANIL compatibility.
4. Ensure `forward()` returns:

   ```text
   [B, look_ahead, output_size]
   ```

5. Register the model in `ModelConfig` by adding:
   - A sub-config dataclass.
   - A `Literal` entry.
   - An initialization branch in `__post_init__`.

---

## 5. Loss Functions

`LossConfig` constructs a `loss_fn` object that is used by the Lightning modules.

### PV Regression Loss Chain

The PV forecasting pipeline uses the following loss structure:

```text
QuantileLoss
    │
    ├── Quantiles
    ├── Median-only option
    └── Peak weighting (peak_alpha)
    │
    ▼
PVRegressionLoss
    │
    ├── Clamp predictions
    ├── Sort quantiles
    └── Apply masks
```

### QuantileLoss

```python
QuantileLoss(
    quantiles,
    median_only,
    peak_alpha
)
```

This implements the **pinball loss**, optionally including peak weighting.

### PVRegressionLoss

The interface used by the meta-learning modules is:

```python
PVRegressionLoss.calculate_loss(model, X, y)
```

This method:

1. Runs the model's forward pass.
2. Clamps predictions.
3. Enforces quantile monotonicity.
4. Applies the required masks.
5. Returns the loss and predictions.

**Quantile monotonicity:**

```text
q0.1 ≤ q0.5 ≤ q0.9
```

**Return values:**

```python
(loss, preds)
```

### Other Loss Functions

Non-quantile losses, such as `MSE`, are automatically wrapped in `PVRegressionLoss`.

This allows losses to be exchanged without modifying the Lightning modules.

### Adding a New Loss Function

1. Implement the loss as an `nn.Module`.
2. Create a corresponding `*LossConfig` dataclass.
3. Add the loss name to `LossConfig`.
4. Add an initialization branch in `LossConfig.__post_init__`.

---

## 6. Task Samplers

Task samplers determine how tasks, such as PV plants or forecasting episodes, are selected and divided into meta-training, validation, and testing.

The shared sampler parameters are defined in:

```python
SupervisedLearningSamplerConfig
```

### Common Parameters

| Parameter | Description |
|---|---|
| `N_train` | Number of training tasks per episode |
| `N_val` | Number of validation tasks per episode |
| `N_test` | Number of testing tasks per episode |
| `splits` | Train/validation/test split ratios |
| `num_workers` | Number of DataLoader workers |
| `dataset_class` | Dataset class injected automatically from `data_config` |

### Special Values

For validation and testing:

```python
N_val = -1
N_test = -1
```

A value of `-1` indicates that all available tasks should be used.

### Dataset Splits

The `splits` parameter can be defined as:

- A list containing train/validation/test ratios.
- A dictionary specifying splits for individual datasets.

The split ratios must sum to:

```python
sum(splits) == 1
```

### Adding a New Task Sampler

A new sampler must be registered in:

```python
SamplerConfig.__post_init__()
```

The YAML `name` selects the sampler implementation, while its `config` dictionary is validated using `SupervisedLearningSamplerConfig`.

---

## 7. Global Configuration Access: ConfigBase Singleton

Some sub-configurations require information created earlier in the pipeline.

For example, `TFTConfig` may need to access the dataset to infer the number of input features.

To support this, configuration classes inheriting from `ConfigBase` store their most recently created instance as a singleton.

### Accessing a Configuration

```python
PipelineState.get_config()
```

or:

```python
ConfigBase.get_config()
```

These methods return the most recently created instance of the corresponding configuration class.

### Configuration Initialization Order

The pipeline relies on `configs.py` initializing components in the correct order:

```text
Data
  ↓
Sampler
  ↓
Model
  ↓
Loss
```

> [!CAUTION]
> If a component calls `SomeConfig.get_config()` before the corresponding configuration instance has been created, the method returns `None`.
>
> Therefore, the initialization order in `configs.py` must be preserved.

---

## 8. Worked Example: Adding a GRURegressor

This example demonstrates how to add a new GRU-based regression model to the pipeline.

The implementation requires four steps:

1. Implement the model.
2. Create its sub-configuration.
3. Register it in `ModelConfig`.
4. Select it in YAML.

### Step 1: Implement the Model

**File:** `models/RegressionModels.py`

```python
import torch
import torch.nn as nn


class GRURegressor(nn.Module):
    def __init__(self, config: dict):
        super().__init__()

        self.features = nn.GRU(
            input_size=config["input_size"],
            hidden_size=config["hidden_size"],
            batch_first=True
        )

        self.fc = nn.Linear(
            config["hidden_size"],
            config["output_size"]
        )

        self.head = self.fc
        self.look_ahead = config["look_ahead"]

    def forward(self, x):
        # x: [B, look_back, input_size]

        out, _ = self.features(x)

        # out: [B, look_back, hidden_size]
        out = out[:, -self.look_ahead:, :]

        return self.head(out)
```

**Architecture:**

```text
Input Sequence
      │
      ▼
  GRU Encoder
  (self.features)
      │
      ▼
Last look_ahead Steps
      │
      ▼
  Linear Head
  (self.head)
      │
      ▼
   Prediction
```

The `self.features` attribute contains the GRU encoder, while `self.head` contains the linear projection.

This separation supports ANIL adaptation.

> [!NOTE]
> This example assumes `look_back >= look_ahead`. If the forecast horizon is longer than the input sequence, the implementation must be modified to generate the required number of future steps.

### Step 2: Create the Sub-Configuration

**File:** `conf/model_configs.py`

```python
from dataclasses import dataclass


@dataclass
class GRURegressorConfig:
    input_size: int = 13
    hidden_size: int = 64
    output_size: int = 1
    look_ahead: int = 96
```

The dataclass defines the model's configurable parameters and their default values.

### Step 3: Register the Model

**File:** `conf/model_configs.py`

First, add the model name to the `Literal` declaration:

```python
name: Literal[
    ...,
    "GRURegressor",
    ...
]
```

Then add the initialization branch to `ModelConfig.__post_init__`:

```python
elif self.name == "GRURegressor":
    from models.RegressionModels import GRURegressor
    from dataclasses import asdict

    self.config = asdict(
        GRURegressorConfig(**self.config)
    )

    self.model = GRURegressor(self.config)
```

This branch:

1. Imports the model implementation.
2. Validates the supplied configuration using `GRURegressorConfig`.
3. Converts the dataclass to a dictionary.
4. Instantiates `GRURegressor`.

### Step 4: Use the Model in YAML

```yaml
model_config:
  name: GRURegressor
  config:
    hidden_size: 128
```

The pipeline will instantiate the GRU model with:

```python
{
    "input_size": 13,
    "hidden_size": 128,
    "output_size": 1,
    "look_ahead": 96
}
```

Parameters omitted from YAML use the defaults defined in `GRURegressorConfig`.

If YAML contains an unknown parameter, the dataclass initialization raises a `TypeError`.

This provides a basic mechanism for detecting configuration typos.

---

## 9. Summary

The pipeline uses a configuration-based architecture that makes it possible to exchange datasets, samplers, models, losses, and metrics without modifying the main training workflow.

The general extension procedure is:

| Step | Action |
|---|---|
| 1 | Implement the new component |
| 2 | Create a configuration dataclass |
| 3 | Add the component name to the corresponding `Literal` |
| 4 | Register the component in `__post_init__` |
| 5 | Select the component in YAML |

**Exception:** Datasets are imported dynamically using their names and therefore do not require explicit registration in a configuration class.

For further details on configuring experiments, see the [[Configuration Wiki](https://github.com/Jorcont/thesis/wiki/Configuration)](https://github.com/Jorcont/thesis/wiki/Configuration).