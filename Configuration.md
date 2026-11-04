# Configuration
The project is configured through a single YAML file passed to main.py:

python main.py conf/yaml/<your_config>.yaml

All settings flow through one central class, PipelineParams in conf/configs.py. Every top-level YAML key becomes an attribute of PipelineParams, and each nested *_config block is forwarded to a dedicated config class.

## Overview: How a YAML file is processed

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


The YAML file is structured into sections:
Section	Purpose
Top-level settings	Experiment identity, algorithm, device, seed, training hyperparameters
data_config	Dataset selection & windowing parameters
task_sampler_config	Task/episode composition (N-way splits, workers)
model_config	Model architecture & hyperparameters
loss_config	Loss function selection & parameters
metrics_config	Evaluation metrics
trainer_config	PyTorch Lightning Trainer arguments
Checkpointing & validation	Save/load behavior, validation frequency
tune_config (optional)	Hyperparameter tuning via Optuna


Top level settings

Key	Type / Choices	Description
name	str — mandatory	Experiment name; used for all output/checkpoint/results folders
algorithm	MAML, ANIL, RL2	Meta-learning algorithm
lightning	bool	Use the PyTorch Lightning pipeline (expected true)
baseline	bool	If true: ordinary single-task training instead of meta-training
device	cpu, cuda, cuda:0	Compute device
seed	int	Global random seed (fallback: 42), applied via pl.seed_everything
logging_level	DEBUG, INFO, WARNING, ERROR, CRITICAL	Log verbosity for the whole pipeline
meta_training_iter	int	Number of meta-training epochs. If 0, meta-training is skipped (test-only runs)
meta_lr	float	Outer (meta) learning rate
fast_lr	float or dict	Inner (fast) learning rate; dict allows per-parameter rates
adaptation_steps	int	Number of inner gradient steps per task
first_order	bool	First-order approximation (no second-order gradients)
weight_decay	float	Optimizer weight decay
inner_batch_size	int, optional	Inner-loop batch size
zero_target_threshold	float	Threshold for masking zero targets in the loss
grad_log_every_n_steps	int	Gradient-norm logging frequency
log_grad_histograms	bool	Enable gradient histogram logging

Checkpointing and validation settings

Key	Type	Description
checkpoint_to_load	str, optional	Checkpoint filename to load (resolved relative to load_dir); empty = train from scratch
checkpoint_dir	str, optional	Where to save checkpoints (default: <output>/<name>/checkpoints)
load_dir	str, optional	Where to load checkpoints from (default: checkpoint_dir)
keep_checkpoints	int	Maximum number of checkpoints kept
checkpoint_freq	int	Save a checkpoint every N epochs
validate_every	int	Run meta-validation every N epochs
print_meta_val	bool	Print/evaluate meta-validation results

data_config --- dataset and windowing

Key	Description
plants_dir	Directory containing the PV plant data
excluded_plants_txt	File listing plants excluded (e.g. via NaN audit)
look_back_steps	Input window length (288 = 3 days @ 15 min)
look_ahead_steps	Forecast horizon (96 = 1 day @ 15 min)
window_stride	Step between consecutive windows
gap	Gap between support and query window
max_windows_train / max_windows_test	Cap on windows per plant
train_ratio	Train share of the data (remainder split into val/test)
theta_support / theta_query	Support/query filtering thresholds
random_sampling	Random vs. sequential window sampling