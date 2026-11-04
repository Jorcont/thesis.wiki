<html>
<body>
<!--StartFragment--><html><head></head><body><div class="markdown-content ___3a8rli0 f12dlbqu f1cpq2nf f157y2hw fbxivh0 f1pril1x fhsi32f" data-streaming="true"><div class="___5t4rhc0 f1se85um f1iv7wbt" data-markdown-paragraph="true">Here's the <strong class="___ansmq00 fhuq1gn">Results and Reproducibility</strong> page in raw markdown:</div><div class="___19d84u1 f10pi13n f1r86k8u f5ogflp f1hqa2wf f1f09k3d finvdd3 fzkkow9 fcdblym fg706s2 fjik90z f1w1bdu4 f11sunk0 f1irebe5 fid5xbo fwbpcpn f1iv7wbt f1mzsyf7 fyutbn5 f148eans f162olgw fgnseln f1l5cxh9 fnq3wu2 fnr05va fttmrxv fu205op f1hv2nq f1okdef9 fj88u23 fq9wtt f12phcj1 f5hkgv9 f1x6cxtq f2bwx1g f1uymv4a" data-code-theme="dark"><span class="___16nrbx0 f1xg1ack f1xynx9j f10k790i f22iagw f122n59 f9c4gz4 f19gb1f4 fxekbng fy9rknc f1u78bsq f1iii60h f16gbxbe f1drcuhg f1e67bvi f1deotkl f1krrbdw fmb70yw f1spoy8 f11htkyu f1y5u19u f6jrnz2 f1hc5s0a fkrn0sh f1538868 f179hvsh f1wl9k8s f1j7ml58 ffi060y f1fzr1x6 f15w9qf9 f1js41m7 f9vybld fxuihnu f13zj6fq f1mdlcz9 frwkxtg f15yvnhg f6rlhrq f1jc03oj f1x1sb38 f1nwj1ja" data-sticky-code-header="true" style="top: 68px;"><span class="___14wc7nw f22iagw f122n59 fp6vxd f127wd93 f1euv43f f1ktbn1t f13gfj74 f1aehjj5 f1xqy1su">markdown</span></span><pre class="___1qtbs1k fggrhw9 fg9hu40 f1gf6qfs f4ilvpk f15e3vdn fs3wtbo f1jeh2ha fdclmfp f1u8k3ik f1s184ao f1qe2v9y f14q66r7 fkrgjxe fctf1q9 fs77ndm f25vvhj f1vq2nlp f1nbx0wo fjk1q4p f1mc45jt f2v8m6n f1lhk59 f1jqtcy8 fr960em f1j7hpep fvuz5rj fm29v2b fjafev8 fcnx0un f1jcwmhy f1zubqg"><span># Results and Reproducibility</span>

This page describes what a run produces, where results are stored, and how to reproduce an experiment.

For experiment configuration see [<span>Configuration</span>](<span>https://github.com/Jorcont/thesis/wiki/Configuration</span>); for running experiments see [<span>Running Experiments</span>](<span>https://github.com/Jorcont/thesis/wiki/Running-Experiments</span>).

<span>## Output folder layout</span>

Every run writes into its own folder, determined by the <span>`name`</span> in the YAML:

<span>```
output/&lt;name&gt;/
├── config_copy.yaml      # copy of the YAML used for this run (authoritative record)
├── checkpoints/          # model checkpoints (oldest pruned, keeps `keep_checkpoints`)
├── results/              # evaluation outputs, tuning results (incl. optuna_journal.log)
└── plots/
    └── job_&lt;JOBID&gt;/      # prediction plots + sample-efficiency curves (job ID or "local")
```</span>

Notes:

<span>-</span> <span>`config_copy.yaml`</span> is created automatically at startup — even if you later edit the original YAML in <span>`conf/yaml/`</span>, the copy records what the run actually used.
<span>-</span> Plot folders are namespaced by SLURM job ID (<span>`job_&lt;JOBID&gt;`</span>), so re-runs with the same <span>`name`</span> do not overwrite earlier plots. Local runs use <span>`job_local`</span>.
<span>-</span> <span>**Reusing a `name` mixes results of different runs.**</span> Use a distinct <span>`name`</span> per experiment (a good convention: <span>`&lt;dataset&gt;_&lt;model&gt;_&lt;algorithm&gt;_&lt;setting&gt;_seed&lt;seed&gt;`</span>, e.g. <span>`pv_timeseries_lstm_v2_best_anil_metalearn_seed25`</span>).

<span>## Checkpoints</span>

Checkpoint behavior is controlled at the <span>**top level**</span> of the YAML (not inside <span>`trainer_config`</span>):

| Setting | Effect |
|---|---|
| <span>`checkpoint_freq`</span> | Save a checkpoint every N epochs |
| <span>`keep_checkpoints`</span> | How many recent checkpoints to keep (older ones are pruned) |
| <span>`checkpoint_dir`</span> | Override save location (default: <span>`output/&lt;name&gt;/checkpoints`</span>) |
| <span>`load_dir`</span> | Base folder for loading (default: <span>`checkpoint_dir`</span>) |
| <span>`checkpoint_to_load`</span> | Checkpoint <span>**filename**</span> — resolved as <span>`load_dir / checkpoint_to_load`</span> |

Typical patterns:

<span>```yaml

### Train from scratch, save checkpoints regularly

meta_training_iter: 70
checkpoint_freq: 5
keep_checkpoints: 3</span></pre></div><h3>Test-only: skip training, load a trained checkpoint<a href="https://fhgenie.fraunhofer.de/#test-only-skip-training-load-a-trained-checkpoint" rel="noopener noreferrer" aria-labelledby="tooltip-_r_r0_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a"></a></h3>
<p>meta_training_iter: 0
checkpoint_to_load: pv_anil_lstm_epoch=65.ckpt</p>
<div class="___19d84u1 f10pi13n f1r86k8u f5ogflp f1hqa2wf f1f09k3d finvdd3 fzkkow9 fcdblym fg706s2 fjik90z f1w1bdu4 f11sunk0 f1irebe5 fid5xbo fwbpcpn f1iv7wbt f1mzsyf7 fyutbn5 f148eans f162olgw fgnseln f1l5cxh9 fnq3wu2 fnr05va fttmrxv fu205op f1hv2nq f1okdef9 fj88u23 fq9wtt f12phcj1 f5hkgv9 f1x6cxtq f2bwx1g f1uymv4a" data-code-theme="dark"><span class="___16nrbx0 f1xg1ack f1xynx9j f10k790i f22iagw f122n59 f9c4gz4 f19gb1f4 fxekbng fy9rknc f1u78bsq f1iii60h f16gbxbe f1drcuhg f1e67bvi f1deotkl f1krrbdw fmb70yw f1spoy8 f11htkyu f1y5u19u f6jrnz2 f1hc5s0a fkrn0sh f1538868 f179hvsh f1wl9k8s f1j7ml58 ffi060y f1fzr1x6 f15w9qf9 f1js41m7 f9vybld fxuihnu f13zj6fq f1mdlcz9 frwkxtg f15yvnhg f6rlhrq f1jc03oj f1x1sb38 f1nwj1ja" data-sticky-code-header="true" style="top: 68px;"><span class="___14wc7nw f22iagw f122n59 fp6vxd f127wd93 f1euv43f f1ktbn1t f13gfj74 f1aehjj5 f1xqy1su">plaintext</span></span><pre class="___1qtbs1k fggrhw9 fg9hu40 f1gf6qfs f4ilvpk f15e3vdn fs3wtbo f1jeh2ha fdclmfp f1u8k3ik f1s184ao f1qe2v9y f14q66r7 fkrgjxe fctf1q9 fs77ndm f25vvhj f1vq2nlp f1nbx0wo fjk1q4p f1mc45jt f2v8m6n f1lhk59 f1jqtcy8 fr960em f1j7hpep fvuz5rj fm29v2b fjafev8 fcnx0un f1jcwmhy f1zubqg">### Consistency check on loading

When a checkpoint is loaded, the run's `config_copy.yaml` is compared against the config copy stored next to the checkpoint (`check_other_config`). If the two configs disagree, you get a warning — the model will still load, but results may not be comparable. **Treat that warning seriously**: it usually means the architecture or data windowing changed between training and testing.

## Logs and console output

A run prints (in order):

1. **The resolved config** — immediately after loading; verify this first if anything behaves unexpectedly.
2. **Seed verification** — the seed used (`seed` from YAML, fallback 42) and confirmation that torch/NumPy/Python RNGs were seeded.
3. **Training progress** — meta-training/-validation losses (frequency via `validate_every`, verbosity via `logging_level` / `LOG_LEVEL` env var).
4. **Health checks** (after meta-testing) — statistics over the results cache: number of tasks, per-k-shot entries, NaN counts in masked losses, and whether **adaptation beats zero-shot** on average. Use these to spot evaluation bugs early.
5. **Elapsed time** and a job-finished marker.

On SLURM, stdout/stderr land in the `#SBATCH --output/--error` files; tuning workers write individual `worker_&lt;JOBID&gt;_&lt;i&gt;.log` files.

## Evaluation metrics

Metrics are defined by `metrics_config` (see [Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)). For the PV regression use case (`Regression`), the pipeline reports:

| Token | Meaning |
|---|---|
| `losses` | Task loss (e.g. quantile/pinball) per k-shot |
| `mae`, `mse`, `rmse` | Point-forecast errors per k-shot |
| zero-shot vs. adapted | Loss before vs. after inner-loop adaptation — the quantity of interest for the sample-efficiency study |

Results are also cached in the module's `results_cache` and used by the automatic plotters:

- **`SampleEfficiencyPlotter`** — performance vs. number of support samples (k-shot curves), the central figure of the thesis.
- **`TFTTester`** — per-task prediction plots (forecast vs. ground truth).

Both run automatically at the end of `main.py` and are wrapped in try/except: a plotting failure is logged but does not invalidate the computed metrics.

For cross-experiment comparisons, the repo provides aggregation scripts at the root (e.g. `aggregate_results.py`, `aggregate_results_trafo.py`), which collect run outputs into summary CSVs (e.g. `aggregate_performance_mae.csv`).

## Reproducing an experiment

1. **Locate the run:** find `output/&lt;name&gt;/config_copy.yaml` of the original run.
2. **Re-create the config:** copy it into `conf/yaml/` (or point `main.py` directly at the copy).
3. **Respect the seed:** the seed is stored in the config copy; leaving it unchanged gives the same task sampling, initialization and training order (`pl.seed_everything(seed, workers=True)`).
4. **Respect the environment:** use the same environment (`environment.yml` / `requirements.txt`); GPU vs. CPU and PyTorch/CUDA versions can cause small numeric differences.
5. **Run it:**
   ```bash
   python main.py output/&lt;run_name&gt;/config_copy.yaml</pre></div>
<h5>Sources of non-determinism<a href="https://fhgenie.fraunhofer.de/#sources-of-non-determinism" rel="noopener noreferrer" aria-labelledby="tooltip-_r_r3_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a"></a></h5>

















<div class="___zy1p6k0 f10pi13n f13qh94s f9i815r fze5puf fzlox6s" style="--tableActionsWidth: 68px; --tableActionsHeight: 30px; --tableActionsTop: 2.727273941040039px; --tableStickyTop: 68px;"><div class="___snwzmx0 f1oy3dpc f1sil6mw" data-table-scroller="true">
Source | Mitigation
-- | --
CUDA nondeterministic kernels | Set CUBLAS_WORKSPACE_CONFIG=:4096:8; small GPU-vs-GPU differences may remain
External data changing on disk (data/PV_data/) | Keep the input data frozen per experiment; excluded_plants.txt changes windowing

</div></div></div></body></html><!--EndFragment-->
</body>
</html>