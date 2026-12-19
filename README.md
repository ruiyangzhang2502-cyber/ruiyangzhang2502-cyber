[![Ruiyang Zhang at XJTLU. Under ARMA noise, the parameter error of recursive maximum likelihood falls below that of recursive least squares.](assets/profile.svg)](https://github.com/ruiyangzhang2502-cyber/system-identification-benchmark)

I'm a second-year undergraduate at **Xi'an Jiaotong-Liverpool University**. I study how to estimate a system's behavior from noisy measurements. One question I'm exploring is how quickly an online estimator should forget old observations when the system changes.

## Selected projects

**[System identification under correlated noise](https://github.com/ruiyangzhang2502-cyber/system-identification-benchmark)**<br>
I compared four estimators on the same simulated data. Recursive maximum likelihood had the lowest final parameter error under all three noise models. The chart above shows how it compares with recursive least squares under ARMA noise.

[Technical report](https://github.com/ruiyangzhang2502-cyber/system-identification-benchmark/blob/main/report/report.pdf) · [Parameter trajectories](https://github.com/ruiyangzhang2502-cyber/system-identification-benchmark/blob/main/results/figures/fig4_traj_ARMA.png)

**[Learning to recover sparse signals with LISTA](https://github.com/ruiyangzhang2502-cyber/lista-sparse-coding)**<br>
How much accuracy does each extra layer buy? In my PyTorch experiments, increasing depth from 2 to 16 layers reduced reconstruction error from 0.0061 to 0.0001 and increased inference time about sixfold.

[Accuracy vs. depth](https://github.com/ruiyangzhang2502-cyber/lista-sparse-coding/blob/main/results/figures/depth_vs_generalization.png) · [Inference cost](https://github.com/ruiyangzhang2502-cyber/lista-sparse-coding/blob/main/results/figures/depth_vs_compute.png) · [Model code](https://github.com/ruiyangzhang2502-cyber/lista-sparse-coding/blob/main/src/models/lista.py)

**[Forecasting water quality](https://github.com/ruiyangzhang2502-cyber/water-quality-forecasting)** · **APMCM 2026 First Prize**<br>
Our team used 15 months of treatment plant records to forecast turbidity, estimate how long upstream changes take to affect treated water, and assess daily risk.

[Competition paper](https://github.com/ruiyangzhang2502-cyber/water-quality-forecasting/blob/main/paper/main.pdf)

## More work

- **[Sparse recovery solvers](https://github.com/ruiyangzhang2502-cyber/sparse-recovery-solvers)** · Compare ISTA, FISTA and ADMM at different noise and sparsity levels in a [Jupyter notebook](https://github.com/ruiyangzhang2502-cyber/sparse-recovery-solvers/blob/main/notebooks/experiments.ipynb).
- **[Modeling competitions](https://github.com/ruiyangzhang2502-cyber/competition-projects)** · [Satellite flood mapping](https://github.com/ruiyangzhang2502-cyber/competition-projects/tree/main/apmcm-2026-flood-mapping) · [Herb drying](https://github.com/ruiyangzhang2502-cyber/competition-projects/tree/main/cumcm-2026-herb-drying) · [Rocket landing](https://github.com/ruiyangzhang2502-cyber/competition-projects/tree/main/upc-2026-rocket-recovery)

Questions about an experiment? Open an issue in the project or [get in touch here](https://github.com/ruiyangzhang2502-cyber/ruiyangzhang2502-cyber/issues).
