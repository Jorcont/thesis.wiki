# Custom Classes

The pipeline is built from interchangeable components: **dataset**, **task sampler**, **model**, **loss function**, and **metrics**. Each is selected in the YAML file via its `name` + `config` block (see [Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)).

This page explains **how components are registered** and how to **add your own** — with the **PV forecasting (regression)** path as the running example.

## The registration mechanism

There is no auto-discovery or plugin system. Each component type has a **config class** in `conf/` with two members:

- a `name` field restricted by `typing.Literal[...]` (the allowed names),
- a `__post_init__` that maps each `name` to a class via `if`/`elif` branches.

```python
@dataclass
class ModelConfig:
    name: Literal["LSTMRegressor", "TFTRegressor", "TCNRegressor", ...] = None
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


**Three steps to add a component** (same for every config class):

1. Write a sub-config dataclass (e.g. `MyModelConfig`) holding its parameters with defaults.
2. Add the name to the `Literal[...]` list of the config class.
3. Add an `if self.name == "..."` branch in `__post_init__` that instantiates your class.

Datasets follow a slightly different convention: they are resolved **dynamically by name** in `configs.py`:

```python
dataset_class_name = data_config["name"] + "Dataset"
dataset_class = getattr(
    import_module(f"data.dataset_classes.{dataset_class_name}"),
    dataset_class_name,
)

So a dataset named MyPV must live in data/dataset_classes/MyPVDataset.py as class MyPVDataset. No changes to any config class are needed.

Overview of available components
Dataset
Config class: conf/data_configs.py (DataConfig)
PV-relevant names: PVTimeSeries, PVTimeSeriesV2
Task sampler
Config class: conf/sampler_configs.py (SamplerConfig)
PV-relevant names: PVTimeSeries → PVTaskSampler, PVTimeSeriesV2 → PVTaskSamplerV2
Model
Config class: conf/model_configs.py (ModelConfig)
PV-relevant names: LSTMRegressor, TFTRegressor, TCNRegressor, PF_TFT
Loss
Config class: conf/loss_configs.py (LossConfig)
PV-relevant names: Quantile, MSE, L1, TCNMSELoss, TCNHuberLoss
Metrics
Config class: conf/metrics_configs.py (MetricsConfig)
PV-relevant names: Regression



---

So a dataset named MyPV must live in data/dataset_classes/MyPVDataset.py as class MyPVDataset. No changes to any config class are needed.
Overview of available components
Dataset
Config class: conf/data_configs.py (DataConfig)
PV-relevant names: PVTimeSeries, PVTimeSeriesV2
Task sampler
Config class: conf/sampler_configs.py (SamplerConfig)
PV-relevant names: PVTimeSeries → PVTaskSampler, PVTimeSeriesV2 → PVTaskSamplerV2
Model
Config class: conf/model_configs.py (ModelConfig)
PV-relevant names: LSTMRegressor, TFTRegressor, TCNRegressor, PF_TFT
Loss
Config class: conf/loss_configs.py (LossConfig)
PV-relevant names: Quantile, MSE, L1, TCNMSELoss, TCNHuberLoss
Metrics
Config class: conf/metrics_configs.py (MetricsConfig)
PV-relevant names: Regression
⚠️ Names such as PEARLSAC, ProtoPNet, ContextQFunction (models) and RLDataset, ImageDataset, AudioDataset (data) come from the generic meta-learning framework this project was built on. They are not relevant for PV forecasting.
The PV regression path
A typical experiment wires these components together:



data_config:
  name: PVTimeSeries
task_sampler_config:
  name: PVTimeSeriesV2      # PVTaskSamplerV2
model_config:
  name: LSTMRegressor       # or TFTRegressor / PF_TFT
loss_config:
  name: Quantile
metrics_config:
  name: Regression
Models
All regression models follow the same I/O contract and an ANIL-compatible two-part split:



Input : [B, look_back,  input_size]
Output: [B, look_ahead, output_size]
self.features: body (encoder/feature extractor), frozen in the ANIL inner loop
self.head: output projection, adapted in the ANIL inner loop
forward(x): head(features(x)), used by MAML and for inference
Available models:

LSTMRegressor: LSTM encoder–decoder body + linear head. The decoder gets zero inputs; the hidden state carries all context.
TFTRegressor: VSN → LSTM encoder → cross-attention → GRN body + MLP head. Lightweight TFT reimplementation, MAML/ANIL-compatible. hidden_size must be divisible by num_heads.
TCNRegressor: non-causal dilated TCN body + interpolate-to-horizon head. kernel_size must be odd (symmetric padding). Warns if the receptive field is smaller than look_back.
PF_TFT: pytorch_forecasting TFT wrapped in PlainTFT. Instantiated via from_dataset() from a minimal schema defined in PF_TFTConfig. Expects dict inputs (PF format) instead of tensors.
Implementation checklist for a new regression model:
1. Subclass nn.Module; accept a single config dict in __init__ (the config class passes the asdict(...) output).
2. Expose self.features (body) and self.head (output layer) for ANIL compatibility.
3. forward must return [B, look_ahead, output_size].
4. Register it in ModelConfig (sub-config + Literal entry + if branch).
Losses
LossConfig builds a loss_fn object that the Lightning modules call. The PV-relevant loss chain is:


QuantileLoss(quantiles, median_only, peak_alpha)   # pinball loss with peak weighting
        └── wrapped in PVRegressionLoss            # clamps, sorts quantiles, masks
PVRegressionLoss.calculate_loss(model, X, y) is the interface used by the meta-learning modules. It runs the forward pass, clamps predictions, enforces quantile monotonicity (q0.1 ≤ q0.5 ≤ q0.9), and returns (loss, preds).
Non-Quantile losses (e.g. MSE) are automatically wrapped in PVRegressionLoss, so they can be swapped in without touching the modules.
To add a new loss: write the nn.Module, create a *LossConfig dataclass for its parameters, and add a branch in LossConfig.__post_init__.
Task samplers
Samplers decide how tasks (PV plants/episodes) are sampled and split into meta-train/val/test. The parameters shared by all samplers live in SupervisedLearningSamplerConfig:
N_train / N_val / N_test: tasks per episode (val/test: -1 = all available)
splits: train/val/test ratio, either a list or a dict of per-dataset splits; must sum to 1
num_workers: DataLoader workers
dataset_class: injected automatically from data_config
A new sampler is registered in SamplerConfig.__post_init__. The name in YAML selects the sampler class, and its config dict is validated by SupervisedLearningSamplerConfig.
Global config access: ConfigBase singleton
Some sub-configs need information created earlier in the pipeline (e.g. TFTConfig reads the dataset to infer input features). For this, config classes inheriting from ConfigBase store their last created instance as a singleton:


PipelineState/ConfigBase.get_config()   # returns the last instance of that config class
⚠️ This relies on configs.py instantiating sub-configs in the correct order (data → sampler → model → loss). If a component calls SomeConfig.get_config() before that config exists, it gets None.
Worked example: adding a GRURegressor
1. Model class in models/RegressionModels.py:


class GRURegressor(nn.Module):
    def __init__(self, config: dict):
        super().__init__()
        gru = nn.GRU(input_size=config["input_size"],
                     hidden_size=config["hidden_size"], batch_first=True)
        self.features = gru                  # body → frozen in ANIL
        self.fc = nn.Linear(config["hidden_size"], config["output_size"])
        self.head = self.fc                  # head → adapted in ANIL
        self.look_ahead = config["look_ahead"]


def forward(self, x):                    # [B, look_back, input_size]
    out, _ = self.features(x)
    return self.head(out[:, -self.look_ahead:, :])


**2. Sub-config** in `conf/model_configs.py`:

```python
@dataclass
class GRURegressorConfig:
    input_size: int = 13
    hidden_size: int = 64
    output_size: int = 1
    look_ahead: int = 96
3. Register in ModelConfig:


name: Literal[..., "GRURegressor", ...]
...
elif self.name == "GRURegressor":
    from models.RegressionModels import GRURegressor
    from dataclasses import asdict
    self.config = asdict(GRURegressorConfig(**self.config))
    self.model = GRURegressor(self.config)
4. Use it in the YAML:


model_config:
  name: GRURegressor
  config:
    hidden_size: 128
Parameters not listed in config fall back to the sub-config defaults. YAML keys that don't exist in the sub-config raise a TypeError, which acts as a typo check.