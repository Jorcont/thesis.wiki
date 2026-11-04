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
```python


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