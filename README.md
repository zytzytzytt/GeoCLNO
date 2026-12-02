# GeoCLNO
A_Geometry_Conditioned_Complex_Linear_Neural_Operator_for_Surface_Current_Prediction_of_3_D_PEC_Targets

This repository contains the datasets, trained GeoCLNO checkpoints, and saved test results for the regular and stratified random sampling experiments in Table IV. Both sampling strategies use 120, 150, 180, 240, 360, or 720 training incidences at 1 GHz. The validation and test sets each contain 360 incidences and are shared across all runs.

- `data/` and `splits/` contain the datasets and split definitions.
- `checkpoints/` contains the best checkpoint for each sampling strategy and training-set size.
- `results/` contains the saved per-incidence errors (CSV) and bistatic RCS curves (NPZ).

| Training incidences | 120 | 150 | 180 | 240 | 360 | 720 |
| --- | --- | --- | --- | --- | --- | --- |
| Regular (`structured_step…`) | 030 | 025 | 020 | 015 | 010 | 005 |
| Stratified random (`random_seed42_n…`) | 012 | 015 | 018 | 024 | 036 | 072 |


The datasets and trained GeoCLNO checkpoints for both sampling strategies and all six training-set sizes are available in the GeoCLNO folder on Baidu Netdisk. Link: https://pan.baidu.com/s/1anPNujVWntiIOZXGucUHrw code: ai66
