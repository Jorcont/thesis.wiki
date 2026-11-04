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