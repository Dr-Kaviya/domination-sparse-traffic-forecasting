# Domination-Based Sparse Traffic Forecasting (LargeST-CA)

Code, sensor-selection masks, and evaluation results for domination-based sparse sensor placement and spatio-temporal traffic forecasting on the **LargeST-CA** benchmark (2017–2021, 8,600 sensors, 8,293 valid nodes).

---

## Repository Structure

* **`notebooks/`** (or root) — All 20 Jupyter notebooks organized by workflow stage below.
* **`selection/`** — MILP domination sets and matched-budget baseline sensor masks (`.npy`).
* **`results/`** — Evaluation summaries, ablation tables (`.csv`), and figure exports (`.pdf`).

---

## Notebook Index

### 1. Preprocessing & Graph Construction
* `01_largest_2017_2021_preprocessing.ipynb` — Main LargeST-CA 2017–2021 preprocessing pipeline.
* `01_build_graphs.ipynb` — Constructs road (`G_road`), residual correlation (`G_corr`), hybrid (`G_hybrid`), and reconstruction error (`G_eps`) graphs.
* `01_persistence_baseline.ipynb` — Persistence baseline checks on processed data.
* `02_persistence_paper_protocol.ipynb` — Reproduction of the Historical Last (HL) baseline under the LargeST paper protocol (2019 raw data).

### 2. Sensor Selection & Mathematical Verification
* `02_select_sensors.ipynb` — MILP formulations (`scipy.optimize.milp`) for Dominating Set (DS), *k*-tuple DS, Total DS, and matched-budget baselines.
* `domination_mask_minds.ipynb` — Min-DS mask generation.
* `step2_generate_masks.ipynb` — Generates sensor masks across methods and budgets.
* `export_domination_sensors.ipynb` — Exports selected domination sensor sets for mapping and analysis.
* `verify_math.ipynb` — Mathematical verification checks.

### 3. Model Training
* `02_model_training.ipynb` — Trains `COVIDAwareNLinearRevIN` and `SparseSTGNN`.
* `02_train_nlinear_revin.ipynb` — NLinear + RevIN baseline training.
* `03_train_sparse_e3.ipynb` — Sparse E3 model training.
* `03_train_sparse_stgnn.ipynb` — Sparse STGNN model training.
* `03b_train_lstm.ipynb` — LSTM baseline training.
* `03d_train_stgcn.ipynb` — STGCN baseline training.
* `03e_train_gwnet.ipynb` — Graph WaveNet baseline training.
* `03f_train_stgode.ipynb` — STGODE baseline training.

### 4. Evaluation, Ablations & Fault Tolerance
* `04_final_evaluation_comparison.ipynb` — Final multi-model evaluation comparison.
* `04_q1_ablations.ipynb` — Ablation experiments.
* `05_all_models_evaluation_comparison.ipynb` — Full comparison across all trained models.

---

## Data & Large Files
Large preprocessed arrays (`traffic_15min.npy`, `adj.npy`, `G_*.npz`), raw `.h5` files (`ca_his_raw_2019.h5`), and heavy PyTorch checkpoints (`.pt`) exceed GitHub's file-size limit and are hosted externally.

Files will be uploaded...

