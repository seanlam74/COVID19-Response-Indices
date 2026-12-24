# COVID19-Response-Indices

Python notebook accompanying the manuscript **Development and Application of City- and Hospital-Level COVID-19 Response Indices**, submitted to *Healthcare*.

Repository: https://github.com/seanlam74/COVID19-Response-Indices

## Overview

This multicentre methodological study proposes the City Response Index (CRI) and Hospital Response Index (HRI), adapting the Oxford COVID-19 Government Response Tracker (OxCGRT) to local community and hospital operational measures. The study covers nine healthcare institutions across eight cities in six South and Southeast Asian countries, January 2020–December 2021.

The notebook illustrates distribution-based clustering of selected response indicators. It is an exploratory application of the preliminary measurement framework, not a formal validation of either index.

## Repository contents

- `Clustering_Refactor_19072024_shared.ipynb`: Jupyter notebook containing data preparation, feature construction, clustering, candidate cluster evaluation and visualisation.
- `README.md`: methodological documentation and instructions.

The notebook uses the legacy variable name `LRI` for the city-level indicators referred to as CRI in the manuscript.

## Environment

Install the required packages in an isolated Python environment:

```bash
python -m pip install jupyter pandas numpy scipy scikit-learn matplotlib seaborn
jupyter notebook
```

The original analysis environment was previously documented as Python 3.10.0, scikit-learn 1.1.2, pandas 1.5.1, NumPy 1.23.4, SciPy 1.9.3 and Matplotlib 3.7.0. These versions should be confirmed against the original environment; the shared notebook does not itself pin dependencies. In particular, scikit-learn defaults for `n_init` differ across versions.

## Data requirements and private execution

No institutional datasets or expert-adjusted phase assignment files are distributed with the code. The notebook is intended for methodological inspection and execution with independently supplied, appropriately authorised data.

The original input-loading cells expect:

- `LRI_folder_path/Output_nonAdj/LRI_combined.csv`
- `HRI_folder_path/Output_nonAdj/HRI_combined.csv`

Set `LRI_folder_path` and `HRI_folder_path` to local authorised directories before executing these cells, or replace the loading cells with your own local dataframe preparation. Do not commit these directories or data to GitHub.

Both tables require `Name` (institution identifier), `Date`, the indicator columns specified in the notebook, and the original `source_file` column (which is dropped before merging). The original loading code also drops the first CSV column, assuming it is an exported index; check this assumption when adapting the code. Dates are parsed with `dayfirst=True`, and `Year-Month` is derived using `%b-%y`. The two tables are outer-joined on `Name`, `Date` and `Year-Month`. The notebook expects already scored response indicators; it does not implement the full raw ordinal-score normalisation procedure.

Use one observation per institution-month in each input table and ensure the selected scores are numeric and appropriately normalised to 0–100. Check completeness and matching keys before clustering. The notebook does not implement general missing-value imputation; pandas summary operations may skip missing values.

## Selected indicators

The clustering application pools eight CRI and fifteen HRI indicators. The remaining indicators in the full measurement frameworks are not used in this application.

| CRI                                  | HRI                                  |
| ------------------------------------ | ------------------------------------ |
| C5 Public transport closure          | C3 Restrictions on visiting          |
| C6 Stay-at-home requirements         | C4 Restrictions on internal movement |
| C7 Restrictions on internal movement | C5 Perimeter screening               |
| C8 International travel controls     | C6 Active screening                  |
| H1 Public information campaigns      | C7 Visitor controls                  |
| H2 Testing policy                    | M1 Disposition                       |
| H3 Contact tracing                   | M2 Manpower vaccination (one dose)   |
| H8 Protection of elderly people      | M3 Manpower vaccination (two doses)  |
|                                      | M4 Workplace closing                 |
|                                      | H1 Routine instructions              |
|                                      | H2 Testing policy                    |
|                                      | H3 Temperature monitoring            |
|                                      | H4 Splitting surgical teams          |
|                                      | H5 Surgery postponement              |
|                                      | H6 PPE requirements                  |

Use the exact column names in `LRI_selected_columns` and `HRI_selected_columns` in the notebook, including the `_x` and `_y` suffixes generated for testing policy during merging.

## Analytical workflow

1. Prepare and merge the city- and hospital-level data, harmonising institution identifiers.
2. Select the 23 indicators. The notebook explicitly sets selected numeric scores for January 2020 to zero as a baseline assumption.
3. Calculate ten distributional statistics per institution-month: the 20th, 30th, 40th, 50th, 60th, 70th and 80th percentiles, mean, minimum and maximum.
4. Sort by institution and date and construct `Sequence`, the chronological position of each observation within an institution.
5. Cluster each institution separately using the ten distributional statistics plus `Sequence` (11 input features).
6. Evaluate candidate cluster numbers and visualise the resulting metrics and response trajectories.
7. Where authorised contextual phase assignments are available, visualise the separately supplied expert-refined classifications.

### K-means specifications

| Setting               | Exploratory fit              | Candidate evaluation                                   |
| --------------------- | ---------------------------- | ------------------------------------------------------ |
| Scaling               | `StandardScaler`             | `RobustScaler`                                         |
| Number of clusters    | 5                            | 2–9                                                    |
| Random seed           | 42                           | 42                                                     |
| Evaluation metrics    | Not calculated in this stage | Inertia, Calinski–Harabasz, silhouette, Davies–Bouldin |

The candidate evaluation loop calculates metrics rather than automatically selecting a final number of clusters. The manuscript describes inertia and Calinski–Harabasz scores as informing the initial selection. The inclusion of `Sequence` allows temporal proximity to influence distances but does not impose chronological contiguity.

### Context-informed phase refinement

The later notebook sections read separately prepared contextual phase assignments and generate visualisations. These files are not publicly distributed. The relevant cells require locally supplied authorised tables containing institution and date identifiers, distributional statistics, `Cluster` and `Cluster_domain` (or `4_Cluster_domain` for the four-cluster alternative). Replace the original local paths with authorised locations.
## Interpretation and limitations

Distributional statistics retain more information than a single mean score but do not preserve the identity of individual policies. Features may overlap in information content. Formal cluster stability assessments and sensitivity analyses of alternative feature specifications were not undertaken. Contextual refinement involves judgement and is not independent validation. Institution-specific phases are descriptive and are not standardised cross-institutional classifications.

The CRI and HRI are preliminary measurement frameworks. Formal measurement validity, reliability and broader applicability remain to be established. Residential mobility comparisons in the manuscript are exploratory; this clustering notebook does not implement those statistical comparisons.

## Data availability and reproducibility

Institutional datasets and confidential contextual information are not publicly shared because of applicable data governance requirements. The code is provided to facilitate methodological inspection and adaptation using authorised data, not to guarantee independent reproduction of the published numerical results.

## Citation and contact

Please cite the accompanying manuscript, **Development and Application of City- and Hospital-Level COVID-19 Response Indices**, and this repository when referring to the implementation. Publication details can be added when available.

Corresponding author: Sean Shao Wei Lam, Singapore Health Services and Duke-NUS Medical School.

## Licence

Refer to the repository licence, if provided. Public availability of source code does not by itself grant unrestricted reuse rights.
