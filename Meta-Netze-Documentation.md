# Meta-Netze Documentation

Welcome to the documentation for the research code accompanying the master's thesis:

**Meta-Learning for Rapid Deployment of PV Power Forecasting Models. A sample efficiency study**

The project investigates gradient-based meta-learning for adapting photovoltaic (PV) power forecasting models to new sites using limited local data.

This wiki explains how to install the project, configure experiments, extend its components, and run experiments locally or on a SLURM cluster.

## Contents

1. [Installation](https://github.com/Jorcont/thesis/wiki/Installation)
   - Requirements
   - Conda environment and dependencies
   - PyTorch and CUDA setup

2. [Getting Started](https://github.com/Jorcont/thesis/wiki/Getting-Started)
   - Repository structure
   - Required datasets and paths
   - Running a first experiment

3. [Code Workflow](https://github.com/Jorcont/thesis/wiki/Code-Workflow)
   - Entry point and configuration loading
   - Data loading and task sampling
   - Model and algorithm initialization
   - Training, adaptation, and evaluation

4. [Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)
   - [Main YAML configuration](https://github.com/Jorcont/thesis/wiki/Configuration#main-yaml-configuration)
   - [Mapping YAML settings to Python classes](https://github.com/Jorcont/thesis/wiki/Configuration#mapping-yaml-settings-to-python-classes)
   - [Tasks and task samplers](https://github.com/Jorcont/thesis/wiki/Configuration#tasks-and-task-samplers)
   - [Models and loss functions](https://github.com/Jorcont/thesis/wiki/Configuration#models-and-loss-functions)
   - [Algorithms and experiment settings](https://github.com/Jorcont/thesis/wiki/Configuration#algorithms-and-experiment-settings)

5. [Custom Classes](https://github.com/Jorcont/thesis/wiki/Custom-Classes)
   - Implementing custom tasks and task samplers
   - Adding models and loss functions
   - Making custom components selectable through YAML
   - Required interfaces and compatibility constraints

6. [Running Experiments](https://github.com/Jorcont/thesis/wiki/Running-Experiments)
   - Selecting an experiment configuration
   - Local execution
   - [SLURM job submission](https://github.com/Jorcont/thesis/wiki/SLURM-Job-Submission)

7. [Results and Reproducibility](https://github.com/Jorcont/thesis/wiki/Results-and-Reproducibility)
   - Output files and evaluation metrics
   - Logs and saved models
   - Reproducing an experiment

8. [Troubleshooting](https://github.com/Jorcont/thesis/wiki/Troubleshooting)
   - Environment and dependency issues
   - Configuration and data-path errors
   - Memory, CUDA, and SLURM issues