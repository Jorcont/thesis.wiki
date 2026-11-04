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