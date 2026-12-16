# SAMP paper rerun results (2026-12-12)

This repository contains the logs, metrics, and configuration records from the 58-job SAMP paper rerun. All 58 jobs completed successfully. The completion record is [`results/complete.json`](results/complete.json), and each job directory has a `success.json`.

The experiment used code commit `6f64d808eb32f5413e319f86b651f28da8679b9e`. The original output directory on the server is `/home/chenmengjia/samp-paper-rerun-20261212`. See [`results/environment.json`](results/environment.json) and [`results/plan.json`](results/plan.json) for the recorded environment and job plan.

Results are grouped under `results/attacks`, `commit`, `fig3`, `fig4`, `g1`, `msm`, `sensitivity`, `tag_s9`, and `threshold`. Within each job, `result.json` and CSV files contain machine-readable measurements where produced; `console.log` and other log files contain execution details.

This copy includes `.json`, `.csv`, `.log`, and `.txt` files outside `state`, `crypto`, and `checkpoints` directories (313 files). Model checkpoints, cryptographic intermediate state, generated keys, and other binary artifacts remain on the server. They are not needed to inspect the reported measurements.

Code: ZigmaGroup/SAMP, tag tkde-r1 (4c90f55). This rerun used commit 6f64d80; experiment_code_6f64d80_to_84f3a28.patch lists the experiment-code changes from 6f64d80 to 84f3a28, on which the tag is based.
