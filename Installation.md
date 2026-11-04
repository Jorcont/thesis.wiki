<html>
<body>
<!--StartFragment--><html><head></head><body><div class="markdown-content" data-streaming="false"><div class="___19d84u1 f10pi13n f1r86k8u f5ogflp f1hqa2wf f1f09k3d finvdd3 fzkkow9 fcdblym fg706s2 fjik90z f1w1bdu4 f11sunk0 f1irebe5 fid5xbo fwbpcpn f1iv7wbt f1mzsyf7 fyutbn5 f148eans f162olgw fgnseln f1l5cxh9 fnq3wu2 fnr05va fttmrxv fu205op f1hv2nq f1okdef9 fj88u23 fq9wtt f12phcj1 f5hkgv9 f1x6cxtq f2bwx1g f1uymv4a" data-code-theme="dark"><span class="___16nrbx0 f1xg1ack f1xynx9j f10k790i f22iagw f122n59 f9c4gz4 f19gb1f4 fxekbng fy9rknc f1u78bsq f1iii60h f16gbxbe f1drcuhg f1e67bvi f1deotkl f1krrbdw fmb70yw f1spoy8 f11htkyu f1y5u19u f6jrnz2 f1hc5s0a fkrn0sh f1538868 f179hvsh f1wl9k8s f1j7ml58 ffi060y f1fzr1x6 f15w9qf9 f1js41m7 f9vybld fxuihnu f13zj6fq f1mdlcz9 frwkxtg f15yvnhg f6rlhrq f1jc03oj f1x1sb38 f1nwj1ja" data-sticky-code-header="true" style="top: 68px;"><span class="___14wc7nw f22iagw f122n59 fp6vxd f127wd93 f1euv43f f1ktbn1t f13gfj74 f1aehjj5 f1xqy1su">markdown</span></span><pre class="___1qtbs1k fggrhw9 fg9hu40 f1gf6qfs f4ilvpk f15e3vdn fs3wtbo f1jeh2ha fdclmfp f1u8k3ik f1s184ao f1qe2v9y f14q66r7 fkrgjxe fctf1q9 fs77ndm f25vvhj f1vq2nlp f1nbx0wo fjk1q4p f1mc45jt f2v8m6n f1lhk59 f1jqtcy8 fr960em f1j7hpep fvuz5rj fm29v2b fjafev8 fcnx0un f1jcwmhy f1zubqg"><span># Installation and Setup</span>

This page covers everything needed before running your first experiment: setting up the environment and preparing the data.

<span>## Requirements</span>

<span>-</span> <span>**Python**</span>: see <span>`environment.yml`</span> for the exact version used in the project
<span>-</span> <span>**PyTorch + CUDA**</span>: versions pinned in the environment files; a GPU is optional but strongly recommended for full training runs (see [<span>Hardware requirements</span>](<span>https://github.com/Jorcont/thesis/wiki/Troubleshooting#hardware-requirements</span>))
<span>-</span> <span>**Hardware**</span>: ~120 GB RAM for CPU runs, ~10 GB GPU memory for GPU runs
<span>-</span> <span>**SLURM cluster**</span> (optional): for long training runs and parallel tuning

The exact package versions are pinned in <span>**two files in the repository root**</span> — install these <span>**before running anything**</span>:

| File | Use it when… |
|---|---|
| <span>`environment.yml`</span> | <span>**Recommended**</span> — creates a complete conda environment (<span>`meta-netze`</span>) with all pinned versions |
| <span>`requirements.txt`</span> | You already have a Python environment and only need the pip packages |

<span>## Conda setup (recommended)</span>

<span>```bash

### 1. Clone the repository

git clone &lt;repo-url&gt;
cd meta-energy</span></pre></div><h3>2. Create the environment from the pinned spec<a href="https://fhgenie.fraunhofer.de/#2-create-the-environment-from-the-pinned-spec" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1cl_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a"></a></h3>
<p>conda env create -f environment.yml</p><h3>3. Activate it<a href="https://fhgenie.fraunhofer.de/#3-activate-it" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1cm_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a"></a></h3>
<p>conda activate meta-netze</p><h3>4. Verify the installation<a href="https://fhgenie.fraunhofer.de/#4-verify-the-installation" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1cn_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a"></a></h3>
<div class="___5t4rhc0 f1se85um f1iv7wbt" data-markdown-paragraph="true">python -c "import torch; print(torch.<strong class="___ansmq00 fhuq1gn">version</strong>, torch.cuda.is_available())"</div>
<div class="___19d84u1 f10pi13n f1r86k8u f5ogflp f1hqa2wf f1f09k3d finvdd3 fzkkow9 fcdblym fg706s2 fjik90z f1w1bdu4 f11sunk0 f1irebe5 fid5xbo fwbpcpn f1iv7wbt f1mzsyf7 fyutbn5 f148eans f162olgw fgnseln f1l5cxh9 fnq3wu2 fnr05va fttmrxv fu205op f1hv2nq f1okdef9 fj88u23 fq9wtt f12phcj1 f5hkgv9 f1x6cxtq f2bwx1g f1uymv4a" data-code-theme="dark"><span class="___sb56uu0 f10pi13n f1xynx9j f10k790i f22iagw f122n59 f9c4gz4 f19gb1f4 fxekbng fy9rknc f1u78bsq f1iii60h f16gbxbe f1drcuhg f1e67bvi f11htkyu f1y5u19u f6jrnz2 f19g0ac"><span class="___14wc7nw f22iagw f122n59 fp6vxd f127wd93 f1euv43f f1ktbn1t f13gfj74 f1aehjj5 f1xqy1su">plaintext</span></span><pre class="___1qtbs1k fggrhw9 fg9hu40 f1gf6qfs f4ilvpk f15e3vdn fs3wtbo f1jeh2ha fdclmfp f1u8k3ik f1s184ao f1qe2v9y f14q66r7 fkrgjxe fctf1q9 fs77ndm f25vvhj f1vq2nlp f1nbx0wo fjk1q4p f1mc45jt f2v8m6n f1lhk59 f1jqtcy8 fr960em f1j7hpep fvuz5rj fm29v2b fjafev8 fcnx0un f1jcwmhy f1zubqg">## Pip alternative

```bash
python -m venv .venv &amp;&amp; source .venv/bin/activate
pip install -r requirements.txt</pre></div>
<h2>Data preparation ⚠️<a href="https://fhgenie.fraunhofer.de/#data-preparation-%EF%B8%8F" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1cq_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a"></a></h2>
<blockquote>
<div class="___5t4rhc0 f1se85um f1iv7wbt" data-markdown-paragraph="true"><strong class="___ansmq00 fhuq1gn">The PV datasets are not included in this repository and cannot be shared.</strong> They were provided by third parties under licenses that do not permit redistribution. Results can therefore not be reproduced from this repository alone — you must obtain access to equivalent PV plant data yourself.</div>
</blockquote>
<h3>Expected data format<a href="https://fhgenie.fraunhofer.de/#expected-data-format" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1cr_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a"></a></h3>
<div class="___5t4rhc0 f1se85um f1iv7wbt" data-markdown-paragraph="true">Place the raw data in <code class="___1ha5h5j f1j5etw3 fg9hu40 f1gf6qfs fbf6j8u ff3glw6 f14gzgio">data/PV_data/</code> (path configurable via <code class="___1ha5h5j f1j5etw3 fg9hu40 f1gf6qfs fbf6j8u ff3glw6 f14gzgio">data_config.config.plants_dir</code>). The pipeline expects:</div>

























<div class="___zy1p6k0 f10pi13n f13qh94s f9i815r fze5puf fzlox6s" style="--tableActionsWidth: 68px; --tableActionsHeight: 30px; --tableActionsTop: 2.727273941040039px; --tableStickyTop: 68px;"><div class="___snwzmx0 f1oy3dpc f1sil6mw" data-table-scroller="true">
Property | Requirement
-- | --
File format | One .parquet file per PV plant in plants_dir
Rows | One row per timestamp, 15-minute resolution
Index | Timestamp index (the index column of each parquet file)
Columns | Features + the power target; see data/dataset_classes/PVTimeSeriesDatasetV2.py (FEATURE_COLS) for the exact expected columns

</div></div>
<div class="___19d84u1 f10pi13n f1r86k8u f5ogflp f1hqa2wf f1f09k3d finvdd3 fzkkow9 fcdblym fg706s2 fjik90z f1w1bdu4 f11sunk0 f1irebe5 fid5xbo fwbpcpn f1iv7wbt f1mzsyf7 fyutbn5 f148eans f162olgw fgnseln f1l5cxh9 fnq3wu2 fnr05va fttmrxv fu205op f1hv2nq f1okdef9 fj88u23 fq9wtt f12phcj1 f5hkgv9 f1x6cxtq f2bwx1g f1uymv4a" data-code-theme="dark"><span class="___sb56uu0 f10pi13n f1xynx9j f10k790i f22iagw f122n59 f9c4gz4 f19gb1f4 fxekbng fy9rknc f1u78bsq f1iii60h f16gbxbe f1drcuhg f1e67bvi f11htkyu f1y5u19u f6jrnz2 f19g0ac"><span class="___14wc7nw f22iagw f122n59 fp6vxd f127wd93 f1euv43f f1ktbn1t f13gfj74 f1aehjj5 f1xqy1su">plaintext</span></span><pre class="___1qtbs1k fggrhw9 fg9hu40 f1gf6qfs f4ilvpk f15e3vdn fs3wtbo f1jeh2ha fdclmfp f1u8k3ik f1s184ao f1qe2v9y f14q66r7 fkrgjxe fctf1q9 fs77ndm f25vvhj f1vq2nlp f1nbx0wo fjk1q4p f1mc45jt f2v8m6n f1lhk59 f1jqtcy8 fr960em f1j7hpep fvuz5rj fm29v2b fjafev8 fcnx0un f1jcwmhy f1zubqg">data/PV_data/
├── plant_A.parquet
├── plant_B.parquet
└── ...</pre></div>
<h3>Data sanity steps<a href="https://fhgenie.fraunhofer.de/#data-sanity-steps" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1d0_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a"></a></h3>
<ul>
<li><strong class="___ansmq00 fhuq1gn">Excluded plants:</strong> the pipeline reads an exclusion list (<code class="___1ha5h5j f1j5etw3 fg9hu40 f1gf6qfs fbf6j8u ff3glw6 f14gzgio">data_config.config.excluded_plants_txt</code>, produced by the NaN audit) so plants with corrupt/missing data are skipped. If you bring your own data, re-run the exclusion audit first.</li>
<li><strong class="___ansmq00 fhuq1gn">Missing columns / different naming</strong> will fail at dataset construction — compare your parquet columns against <code class="___1ha5h5j f1j5etw3 fg9hu40 f1gf6qfs fbf6j8u ff3glw6 f14gzgio">FEATURE_COLS</code> in <code class="___1ha5h5j f1j5etw3 fg9hu40 f1gf6qfs fbf6j8u ff3glw6 f14gzgio">PVTimeSeriesDatasetV2</code>.</li>
<li>After placing the data, run a <strong class="___ansmq00 fhuq1gn">smoke test</strong> (see below) to confirm the whole pipeline can read it.</li>
</ul>
<h2>First run (smoke test)<a href="https://fhgenie.fraunhofer.de/#first-run-smoke-test" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1d1_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a"></a></h2>
<p>Verify the installation and data with a fast CPU run before any real experiment:</p>
<div class="___19d84u1 f10pi13n f1r86k8u f5ogflp f1hqa2wf f1f09k3d finvdd3 fzkkow9 fcdblym fg706s2 fjik90z f1w1bdu4 f11sunk0 f1irebe5 fid5xbo fwbpcpn f1iv7wbt f1mzsyf7 fyutbn5 f148eans f162olgw fgnseln f1l5cxh9 fnq3wu2 fnr05va fttmrxv fu205op f1hv2nq f1okdef9 fj88u23 fq9wtt f12phcj1 f5hkgv9 f1x6cxtq f2bwx1g f1uymv4a" data-code-theme="dark"><span class="___sb56uu0 f10pi13n f1xynx9j f10k790i f22iagw f122n59 f9c4gz4 f19gb1f4 fxekbng fy9rknc f1u78bsq f1iii60h f16gbxbe f1drcuhg f1e67bvi f11htkyu f1y5u19u f6jrnz2 f19g0ac"><span class="___14wc7nw f22iagw f122n59 fp6vxd f127wd93 f1euv43f f1ktbn1t f13gfj74 f1aehjj5 f1xqy1su">bash</span></span><pre class="___1qtbs1k fggrhw9 fg9hu40 f1gf6qfs f4ilvpk f15e3vdn fs3wtbo f1jeh2ha fdclmfp f1u8k3ik f1s184ao f1qe2v9y f14q66r7 fkrgjxe fctf1q9 fs77ndm f25vvhj f1vq2nlp f1nbx0wo fjk1q4p f1mc45jt f2v8m6n f1lhk59 f1jqtcy8 fr960em f1j7hpep fvuz5rj fm29v2b fjafev8 fcnx0un f1jcwmhy f1zubqg"><span>### Use a smoke-test config (small limit_train_batches, few iterations)</span>

python main.py conf/yaml/smoke_test.yaml</pre></div>
<p>What a successful smoke test shows:</p>
<ol class="___qyobqu0 f7axq6s fuocvw4 fwj8ruv ftbzfza f1i9cgdd f10yhhzq fh487dq">
<li><span data-list-number="true" aria-hidden="true">1. </span>The resolved config printed immediately after startup</li>
<li><span data-list-number="true" aria-hidden="true">2. </span>Dataset statistics loaded from <code class="___1ha5h5j f1j5etw3 fg9hu40 f1gf6qfs fbf6j8u ff3glw6 f14gzgio">data/PV_data/</code></li>
<li><span data-list-number="true" aria-hidden="true">3. </span>A few training iterations without NaN losses</li>
<li><span data-list-number="true" aria-hidden="true">4. </span>Plots written to <code class="___1ha5h5j f1j5etw3 fg9hu40 f1gf6qfs fbf6j8u ff3glw6 f14gzgio">output/&lt;smoke_name&gt;/plots/</code></li>
</ol>
<div class="___5t4rhc0 f1se85um f1iv7wbt" data-markdown-paragraph="true">If anything fails here, see <a href="https://github.com/Jorcont/thesis/wiki/Troubleshooting" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1d4_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a">Troubleshooting</a> — most startup failures are environment, data-path, or YAML-syntax issues.</div>
<h2>Next steps<a href="https://fhgenie.fraunhofer.de/#next-steps" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1d5_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a"></a></h2>
<ul>
<li>Understand what happens during a run: <a href="https://github.com/Jorcont/thesis/wiki/Code-Workflow" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1d6_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a">Code Workflow</a></li>
<li>Configure your own experiment: <a href="https://github.com/Jorcont/thesis/wiki/Configuration" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1d7_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a">Configuration</a></li>
<li>Run on the cluster: <a href="https://github.com/Jorcont/thesis/wiki/Running-Experiments" rel="noopener noreferrer" aria-labelledby="tooltip-_r_1d8_" tabindex="0" class="fui-Link ___1fq7916 f2hkw1w f3rmtva f1ewtqcl fyind8e f1k6fduh f1w7gpdv fk6fouc fjoy568 figsok6 f1s184ao f1mk8lai fnbmjn9 f1o700av f1iuv45f f1cmlufx f9n3di6 f1ids18y f1tx3yz7 f1deo86v f1eh06m1 f1iescvh fhgqx19 f1olyrje f1p93eir f1nev41a">Running Experiments</a></li>
</ul>
<code class="___1ha5h5j f1j5etw3 fg9hu40 f1gf6qfs fbf6j8u ff3glw6 f14gzgio"></code><div class="___5t4rhc0 f1se85um f1iv7wbt" data-markdown-paragraph="true">Everything inside the outer code block is ready to paste into the wiki page named <code class="___1ha5h5j f1j5etw3 fg9hu40 f1gf6qfs fbf6j8u ff3glw6 f14gzgio">Installation and Setup</code>. Don't forget to replace <code class="___1ha5h5j f1j5etw3 fg9hu40 f1gf6qfs fbf6j8u ff3glw6 f14gzgio">&lt;repo-url&gt;</code> with your actual repository URL.</div></div></body></html><!--EndFragment-->
</body>
</html>markdown# Installation and Setup

This page covers everything needed before running your first experiment: setting up the environment and preparing the data.

## Requirements

- **Python**: see `environment.yml` for the exact version used in the project
- **PyTorch + CUDA**: versions pinned in the environment files; a GPU is optional but strongly recommended for full training runs (see [Hardware requirements](https://github.com/Jorcont/thesis/wiki/Troubleshooting#hardware-requirements))
- **Hardware**: ~120 GB RAM for CPU runs, ~10 GB GPU memory for GPU runs
- **SLURM cluster** (optional): for long training runs and parallel tuning

The exact package versions are pinned in **two files in the repository root** — install these **before running anything**:

| File | Use it when… |
|---|---|
| `environment.yml` | **Recommended** — creates a complete conda environment (`meta-netze`) with all pinned versions |
| `requirements.txt` | You already have a Python environment and only need the pip packages |

## Conda setup (recommended)

```bash

### 1. Clone the repository

git clone <repo-url>
cd meta-energy2. Create the environment from the pinned spec
conda env create -f environment.yml3. Activate it
conda activate meta-netze4. Verify the installation
python -c "import torch; print(torch.version, torch.cuda.is_available())"
plaintext## Pip alternative

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
Data preparation ⚠️

The PV datasets are not included in this repository and cannot be shared. They were provided by third parties under licenses that do not permit redistribution. Results can therefore not be reproduced from this repository alone — you must obtain access to equivalent PV plant data yourself.

Expected data format
Place the raw data in data/PV_data/ (path configurable via data_config.config.plants_dir). The pipeline expects:

























PropertyRequirementFile formatOne .parquet file per PV plant in plants_dirRowsOne row per timestamp, 15-minute resolutionIndexTimestamp index (the index column of each parquet file)ColumnsFeatures + the power target; see data/dataset_classes/PVTimeSeriesDatasetV2.py (FEATURE_COLS) for the exact expected columns
plaintextdata/PV_data/
├── plant_A.parquet
├── plant_B.parquet
└── ...
Data sanity steps

Excluded plants: the pipeline reads an exclusion list (data_config.config.excluded_plants_txt, produced by the NaN audit) so plants with corrupt/missing data are skipped. If you bring your own data, re-run the exclusion audit first.
Missing columns / different naming will fail at dataset construction — compare your parquet columns against FEATURE_COLS in PVTimeSeriesDatasetV2.
After placing the data, run a smoke test (see below) to confirm the whole pipeline can read it.

First run (smoke test)
Verify the installation and data with a fast CPU run before any real experiment:
bash### Use a smoke-test config (small limit_train_batches, few iterations)

python main.py conf/yaml/smoke_test.yaml
What a successful smoke test shows:

1. The resolved config printed immediately after startup
2. Dataset statistics loaded from data/PV_data/
3. A few training iterations without NaN losses
4. Plots written to output/<smoke_name>/plots/

If anything fails here, see [Troubleshooting](https://github.com/Jorcont/thesis/wiki/Troubleshooting) — most startup failures are environment, data-path, or YAML-syntax issues.
Next steps

Understand what happens during a run: [Code Workflow](https://github.com/Jorcont/thesis/wiki/Code-Workflow)
Configure your own experiment: [Configuration](https://github.com/Jorcont/thesis/wiki/Configuration)
Run on the cluster: [Running Experiments](https://github.com/Jorcont/thesis/wiki/Running-Experiments)

Everything inside the outer code block is ready to paste into the wiki page named Installation and Setup. Don't forget to replace <repo-url> with your actual repository URL.