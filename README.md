# Class-Conditional Generative Modelling for Expensive Feature Acquisition on NSL-KDD

**Start by reading the [complete experimental report (PDF)](reports/phase2_phase3_report.pdf).** It explains the research problem, methodology, mathematical foundations, and experimental results step by step. The [editable LaTeX report](reports/phase2_phase3_report.tex) is also available.

## Research overview

This study learns the conditional joint distribution of expensive network-connection features given inexpensive predictors and the known binary attack outcome. It evaluates five conditional generative architectures and seven baselines on the pooled NSL-KDD dataset.

- **Phase 2:** Class-conditional generation and probabilistic calibration.
- **Phase 3:** Inexpensive-feature selection, 5% and 10% attack-prevalence scenarios, and a 2,000-connection expensive-feature measurement budget.
- **Further exploration:** Exhaustive sequential addition of `flag`, `service`, and `src_bytes`, using ROC-AUC as the evaluation measure.

The final lightweight experiment completed 175 neural generator combinations and 245 baseline combinations across five repeated holdouts. Each stochastic generator was evaluated with 100 joint draws per held-out connection. Predictive comparisons use inexpensive features or inexpensive features plus actual measured expensive features.

## Repository contents

| Location | Description |
| --- | --- |
| [`reports/`](reports/) | Complete PDF research report and LaTeX source |
| [`NSL-KDD99/`](NSL-KDD99/) | Original NSL-KDD dataset files |
| [`experiments/`](experiments/) | Experiment configurations, split manifests, checkpoints, metrics, plots, and separate smoke-test artifacts |
| [Final experiment results](experiments/phase2_phase3_notebook/final_lightweight_9bdb1df17306c3fa/) | Verified results for the completed final run |
| [Completion status](experiments/phase2_phase3_notebook/final_lightweight_9bdb1df17306c3fa/completion_status.csv) | Status and runtime for all 420 final combinations |
| [Further exploration results](experiments/phase2_phase3_notebook/final_lightweight_9bdb1df17306c3fa/further_exploration/b520edaffea82f8d/) | Per-split and aggregated AUC results for every addition order |

The large `all_metrics_long.csv` aggregate tables are provided as lossless `.csv.gz` files. Pandas can read these compressed files directly with `read_csv`. The per-model metrics, saved checkpoints, and detailed experiment results are also included. Local editor settings and temporary files are excluded.

## Explore the implementation

The notebook contains the complete experimental implementation, mathematical explanations, configuration, execution outputs, and interpretation. The final results were produced using a CUDA-enabled Python 3.10 environment with PyTorch 2.6.0, and the notebook supports resume from compatible saved checkpoints.

You can explore the code by opening [phase2_phase3_experiments.ipynb](phase2_phase3_experiments.ipynb).
