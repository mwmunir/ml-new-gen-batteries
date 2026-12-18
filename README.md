# ML concept for battery aging tests: code and results

Machine Learning project, Winter 2026. This folder contains the code and the results behind the concept report. The report itself is a separate PDF.

## How to run

1. Install Python 3.13 (tested with 3.13.5). No GPU is needed.
2. Create an environment and install the packages:

   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

   On Linux, activate with `source .venv/bin/activate` instead.
3. Put the data into the folder `data` (see below).
4. Start JupyterLab with `jupyter lab` and run the notebooks **in this order**, each one from top to bottom:

| Notebook | Phase | What it does | Run time |
|---|---|---|---|
| `01_data.ipynb` | 1 | loads and checks the data, calculates the lifetime of every cell | about 3 min |
| `02_features.ipynb` | 2 | four features from the first 30 cycles, two simple baselines | under 1 min |
| `03_models.ipynb` | 3 | ridge regression, comparison with the other models of the course, validation | about 1.5 min |
| `04_experiments.ipynb` | 4, 5 | experiments E1 to E4: number of tests, sensor accuracy, sensors, lithium data | about 8 to 11 min |
| `05_requirements.ipynb` | 6 | requirements for the test rig, rule for replacing tests, plan for year one | about 2 min |

Each notebook needs the result files of the notebooks before it. All five together take about 15 to 18 minutes on a laptop.

Tested on 18.12.2026: all five notebooks ran without errors in a new environment that was installed only from `requirements.txt`, and gave exactly the same results and figures.

## Data

Source: BatteryLife, processed data, version 11, on Zenodo: https://zenodo.org/records/19688272 (licence CC BY 4.0).

Download these four files into the folder `data`:

| File | Content | What to do |
|---|---|---|
| `NA-ion.zip` (0.3 GB) | sodium-ion cells, our stand-in for the new battery | keep it zipped |
| `MATR.zip` (4.9 GB) | lithium-ion cells | keep it zipped |
| `Life labels.zip` | published lifetimes | unpack it, so that `data/Life labels/` exists |
| `READMEs.zip` | description of the datasets | unpack it (only for reading, the code does not need it) |

## Results

All tables are saved in `results`, all figures in `figures`.

| File | Made by | Content |
|---|---|---|
| `results/cycles.csv` | 01 | one row per cycle: capacity, charging speed, temperature, resistance |
| `results/cells.csv` | 01 | one row per cell: lifetime, published lifetime, status |
| `results/early_curves.npz` | 01 | discharge curves of the first 50 cycles |
| `results/features_20.csv`, `_30.csv`, `_50.csv` | 02 | the four features after 20, 30 or 50 cycles (30 is the main one) |
| `results/model_comparison.csv` | 03 | error of the four main models |
| `results/prediction_range.csv` | 03 | how wide the 90 % range of one prediction is |
| `results/early_cycles_check.csv` | 03 | 20, 30 or 50 early cycles? |
| `results/label_cleaning_check.csv` | 03 | published against cleaned lifetimes |
| `results/course_models.csv` | 03 | all regression models of the course |
| `results/model_differences.csv` | 03 | which differences between models are real (bootstrap) |
| `results/e1_number_of_cells.csv` | 04 | E1: error against the number of tested cells |
| `results/e2_sensor_errors.csv` | 04 | E2: random error, calibration error and drift |
| `results/e2_lifetime_shift.csv` | 04 | E2: how a calibration error changes the measured lifetime |
| `results/e2_voltage_resolution.csv` | 04 | E2: voltage resolution |
| `results/e2_sampling.csv` | 04 | E2: voltage points per discharge |
| `results/e3_measurements.csv` | 04 | E3: one measurement left out (124 lithium cells) |
| `results/e3_all_lithium.csv` | 04 | E3: the same check with all 169 lithium cells |
| `results/e4_lithium_data.csv` | 04 | E4: does lithium data help? |
| `results/rig_requirements.csv` | 05 | requirements for the test rig |
| `results/year_one_simulation.csv` | 05 | test effort saved in year one |

| Figure | Content |
|---|---|
| `fig1_capacity.png` | how the cells age: sodium almost linear, lithium with a late drop |
| `fig2_features.png` | each feature against the lifetime (sodium) |
| `fig3_predictions.png` | predicted against real lifetime (ridge) |
| `fig4_number_of_tests.png` | E1: error against the number of tests |
| `fig5_sensor_errors.png` | E2: error against the size of the sensor error |
| `fig6_measurements.png` | E3: error when one measurement is left out |
| `fig7_lithium_data.png` | E4: sodium only against sodium plus lithium |
| `fig8_year_one.png` | test effort saved and error of the replaced tests in year one |

## Other files

| File | Content |
|---|---|
| `phases.txt` | work plan and status of every phase |
| `assumptions.md` | all assumptions, with reasons |
| `ai_log.md` | every prompt to an AI tool, for the appendix of the report |
| `email_to_professor.txt` | open questions about the submission |
| `requirements.txt` | Python packages with exact versions |

## Sources

The data and two ideas come from other people's work. All of these belong in the reference list of the report. The dataset READMEs (`data/READMEs/MATR_README.md` and `data/READMEs/NA-ion_README.md`) ask for the first three papers.

| Source | What this project uses from it |
|---|---|
| Tan, R. et al. (2025). BatteryLife: A Comprehensive Dataset and Benchmark for Battery Life Prediction. KDD 2025. arXiv:2502.18807 | the sodium (NA-ion) data; the finding that lithium data did not help (E4) |
| Severson, K. A. et al. (2019). Data-driven prediction of battery cycle life before capacity degradation. Nature Energy 4, 383–391. https://doi.org/10.1038/s41560-019-0356-8 | part of the lithium (MATR) data; the idea behind the feature `curve_change` |
| Attia, P. M. et al. (2020). Closed-loop optimization of fast-charging protocols for batteries with machine learning. Nature 578, 397–402. https://doi.org/10.1038/s41586-020-1994-5 | part of the lithium (MATR) data |
| BatteryLife processed data, version 11. Zenodo, record 19688272. Licence CC BY 4.0 | the data files. We recalculated the lifetimes ourselves (`01_data.ipynb`, sections 3 to 5); the licence asks us to say so |
| Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research 12, 2825–2830 | all models and the cross-validation |

The code was written for this project and not copied from other projects. `ai_log.md` lists which parts were written with an AI tool.
