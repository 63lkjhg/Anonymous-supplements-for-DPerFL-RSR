# DPerFL-RSR: Supplementary Materials and Reproducibility Guide

This repository accompanies *DPerFL-RSR: Mining Clusters and Sparse Features in Decentralized Personalized Federated Learning*.

## 1. Repository contents

- [sup.pdf](sup.pdf) contains the algorithmic derivations, theoretical proofs, and additional synthetic experiments.
- [ref.bib](ref.bib) contains the bibliography.
- The ZIP archives in `archives/` contain the R implementations, prepared data, saved experimental results, and plotting scripts. Extract them into the same destination directory to obtain the structure below.
- [assets/acs_state_network.png](assets/acs_state_network.png) shows the state-level graph used in the ACS experiment.

```text
final version/
  1.synthetic data/
    1.1 comparison/
    1.2 connection ratio/
    1.3 parameter/
    1.4 noise/
  2.real data/
    2.1 Communities and Crime/
    2.2 ACS/
    2.3 Ames/
    2.4 California Housing/
    realdata_comparisons.R
    realdata_comparisons.csv
  template/
```

Each real-data directory contains `data/`, `func_for_centralized/`, `results/`, preprocessing and graph scripts, six method/penalty scripts, and `realdata_results_original_75.xlsx`. The two workbook sheets, `temp` and `original`, provide the formatted and numerical summaries. The original SCAD baseline filename is `PerFL-RSR_SCAD .R`, including the space before `.R`.

### Download and extraction

The files are distributed as independent ZIP archives, each smaller than 25 MiB. Download all archives for the complete collection, or all archives listed for a selected experiment. The ACS data files and California train--test splits are packaged separately from their experiment scripts.

| Experiment or component | Archives |
| --- | --- |
| Synthetic experiments: comparison, connection ratio, parameters, and noise | [01_synthetic.zip](archives/01_synthetic.zip) |
| Communities and Crime | [02_communities_crime.zip](archives/02_communities_crime.zip) |
| ACS: scripts, train--test splits, graph, and results | [03_acs_experiment.zip](archives/03_acs_experiment.zip) |
| ACS: source data | [04_acs_source.zip](archives/04_acs_source.zip) |
| ACS: processed data | [05_acs_processed.zip](archives/05_acs_processed.zip) |
| ACS: processed data with client identifiers | [06_acs_clients.zip](archives/06_acs_clients.zip) |
| Ames Housing | [07_ames.zip](archives/07_ames.zip) |
| California Housing: scripts, source and processed data, graph, and results | [08_california_experiment.zip](archives/08_california_experiment.zip) |
| California Housing: train--test splits 01--25 | [09_california_splits_01_25.zip](archives/09_california_splits_01_25.zip) |
| California Housing: train--test splits 26--50 | [10_california_splits_26_50.zip](archives/10_california_splits_26_50.zip) |
| California Housing: train--test splits 51--75 | [11_california_splits_51_75.zip](archives/11_california_splits_51_75.zip) |
| Method templates and cross-dataset comparison scripts/results | [12_templates_and_comparisons.zip](archives/12_templates_and_comparisons.zip) |

Each archive contains paths beginning with `final version/`. Select the same destination folder for every archive and merge the directories when prompted. Do not extract into an existing `final version` folder, which would add an extra directory level. Standard ZIP extraction is sufficient; the archives do not need to be concatenated. For ACS, extract archives 03--06; for California Housing, extract archives 08--11. The resulting experiment directories retain the layout shown above.

## 2. Computational environment and execution

The experiments use R 4.1.2 on Windows with an AMD Ryzen 9 7940HX processor. Real-data experiments use 31 parallel workers for 75 repetitions. These are 75 repeated fits per configuration, not 75 workers. Run method/penalty batches successively in separate R sessions.

The fitting dependencies are `MASS`, `dplyr`, `doParallel`, `foreach`, `Matrix`, `ncvreg`, and `ILAMM`. California geographical preprocessing also uses `jsonlite`. The ACS, Ames, and California workbook summaries use `xml2` and `zip`; synthetic plotting scripts additionally use `readxl`. Versions used for the real-data experiments include MASS 7.3-54, dplyr 1.1.0, doParallel 1.0.17, foreach 1.5.2, Matrix 1.3-4, ncvreg 3.13.0, and ILAMM 1.0.0. The PerFL-RSR implementation and its dependencies follow [Liu et al.](https://doi.org/10.1080/01621459.2024.2321652).

Set the R working directory to the selected experiment directory. For example, from the extracted `final version` directory:

```r
setwd('2.real data/2.2 ACS')
source('DPerFL-RSR_SCAD.R')
```

The prepared inputs are included, so fitting does not require downloading data or running preprocessing again. Each method script writes its results to `results/realdata_<method>_<penalty>.Rdata` and records progress in `progress_log.txt`. Running a script replaces that method's saved results. Preserve a copy of the supplied results if retaining the published reference outputs.

For ACS, Ames, and California Housing, run `realdata_temp.R` after all six result files are available to regenerate the two-sheet workbook. In the Communities and Crime directory, the supplied workbook is the summary; its original `realdata_temp.R` is a separate single-run example, not the six-file workbook summarizer.

Synthetic experiments retain their comparison, connection-ratio, parameter, and noise subdirectories. Run their scripts from the corresponding experiment directory. The `template` directory contains self-contained examples for the methods.

## 3. Real-data experimental design

### 3.1 Client sizes and coefficient dimensions

Here, $p$ includes the intercept and $n_m$ is the number of training observations at client $m$. A high-dimensional client has $n_m<p$.

| Dataset | Observations used | Clients | $p$ | Training observations per client | Clients with $n_m<p$ | Graph edges |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Communities and Crime | 1,054 | 111 counties | 100 | 3–61 | 111 | 896 |
| ACS | 4,800 per repetition, drawn from 1,644,152 eligible records | 48 states | 13 | 80 | 0 | 105 |
| Ames Housing | 2,925 | 26 neighborhoods | 22 | 7–355 | 4 | 44 |
| California Housing | 20,201 | 57 counties | 12 | 7–4,600 | 3 | 133 |

The four datasets cover community crime, personal income, and housing prices. Communities and Crime has entirely high-dimensional clients, ACS has entirely low-dimensional clients, and Ames and California Housing contain both. Client identities follow geographical fields or geographical assignment of the original observations. DPerFL-RSR, PerFL-RSR, and individual estimation are evaluated with both SCAD and MCP over 75 repetitions per configuration.

### 3.2 Training and test data

For Communities and Crime, Ames, and California Housing, each client contributes all its retained observations. In every repetition, $n_{m,\mathrm{test}}=\max\{1,\lfloor0.2N_m\rfloor\}$ observations are sampled without replacement for testing, where $N_m$ is the client's total sample size. The remaining observations are used for training.

For ACS, every repetition samples 100 eligible observations without replacement within each state and then assigns 80 to training and 20 to testing. Sampling is repeated from the full eligible state pool in each repetition.

ACS, Ames, and California Housing use 75 presaved splits, `data/train_test_01.rds` through `data/train_test_75.rds`. All six methods/penalties read the same split for a given repetition. These files include the training/test matrices, source-row identifiers, client identities, scaling constants, and random-number state. Splits are generated with seed 1 using `L'Ecuyer-CMRG`, `Inversion`, and `Rejection`. Communities and Crime retains its original per-script splitting and parallel random-number streams.

For ACS, Ames, and California Housing, the non-intercept predictors and the log response are centered and scaled using the pooled training observations in the current repetition. The same training means and sample standard deviations are used at every client and applied to test predictors. The intercept remains one. Predictions are transformed back to the original log-response scale before evaluating MSE. A globally constant predictor has its scale set to one. Local constant columns and rank-deficient client matrices are retained with the common feature ordering.

Each method normalizes the local loss by the corresponding client's actual training sample count.

### 3.3 Model configurations

Both SCAD and MCP are evaluated. The DPerFL-RSR settings are:

| Dataset | Penalty | $K_1$ | Total $K_2$ | Huber $\sigma$ | Fusion $\lambda_1$ | Sparsity $\lambda_2$ |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Communities and Crime | SCAD / MCP | 500 | 1,500 | 3 | 0.3 | 0.1 |
| ACS | SCAD / MCP | 500 | 3,000 | 3 | 0.3 | 0.025 |
| Ames Housing | SCAD / MCP | 500 | 3,000 | 1.345 | 1 | 0.025 |
| California Housing | SCAD | 100 | 750 | 1 | 0.08 | 0.07 |
| California Housing | MCP | 100 | 1,000 | 1 | 0.08 | 0.07 |

For every dataset, $\iota_1=\iota_2=3$, $\rho_1=\rho_2^{(K_1+1)}=2$, and $\alpha=1.00001$. The script parameter $K_2$ is the total iteration count: Stage 2 performs $K_2-K_1$ updates. The geographically defined graph specifies the pairs coupled by DPerFL-RSR.

Individual estimation uses $K_1=6000$, $\sigma=1$, $\lambda_2=0.1$, $\iota_2=3$, and $\rho_1=2$ on each dataset. It fits each client without cross-client fusion.

PerFL-RSR uses Huber parameter 3, `itermax=1000`, `proportion=1`, $\rho=2$, $\tau=1$, and $\iota=3$. Its penalty sequence is `exp(seq(log(10), log(1e-6), length=10))`, with fusion and sparsity parameters equal to its second and sixth entries, approximately 1.668100537 and 0.001291550. Initialization uses the first column of `Unitfit`'s coefficient output, including its training-only two-fold procedure. The original coefficient-change stopping rule and all-pairs fusion are retained.

### 3.4 Evaluation and timing

For each repetition, the test MSE is computed within each client and then averaged equally across clients:

$$
\mathrm{MSE}=\frac{1}{M}\sum_{m=1}^{M}
\frac{1}{n_{m,\mathrm{test}}}
\sum_{i\in\mathcal T_m}(y_{mi}-\widehat y_{mi})^2.
$$

Communities and Crime is evaluated on its standardized response scale. ACS uses natural-log income; Ames and California use natural-log price. Within-dataset comparisons use the same response scale. For ACS, equal state test-set sizes also make the client average equal to the observation average.

AMS is the number of distinct scalar coefficient values after pooling all clients and rounding to three decimal places, including intercepts and zero. It measures coefficient-value diversity and grouping. PerFL-RSR retains its original two-decimal rounding of returned coefficients before evaluation. AMS is distinct from the number of nonzero coefficients or the number of complete client models.

Tables report the mean and sample standard deviation over 75 repetitions. Batch time is the wall-clock duration of a complete 75-repetition batch, including parallel setup, fitting, prediction, and the operations between the timing statements. Preprocessing and presaving splits precede this timing interval. Each row records one batch measurement under that method's stated iteration/stopping configuration.

## 4. Dataset descriptions, preprocessing, and geographical graphs

### 4.1 Communities and Crime

**Source.** The [UCI Communities and Crime dataset](https://doi.org/10.24432/C53W3X) provides community-level crime and socioeconomic variables. The response is `ViolentCrimesPerPop`.

**Preprocessing and clients.** We follow the preprocessing of [PerFL-RSR](https://doi.org/10.1080/01621459.2024.2321652). The prepared data contain 99 predictors and an intercept, with 1,054 observations assigned to 111 counties. Counties with at most three observations are excluded; retained county sizes range from 4 to 76. Each client's training size is below $p=100$.

**Graph.** Retained counties in the same state are fully connected. Each cross-state county pair is connected with probability 0.075, using seed 1 in the fitting scripts. The fitted graph has 896 undirected edges and degrees between 3 and 29. It represents dense within-state collaboration together with less frequent cross-state links. The fitting scripts construct this graph directly; the separate `adj_test.R` utility illustrates graph construction with its own example settings.

### 4.2 ACS personal income

**Source.** We use [OpenML ACSIncome, dataset 43141, version 3](https://www.openml.org/search?type=data&id=43141), derived from the 2018 American Community Survey. The supplied numeric `PINCP` field is the continuous income response. The source contains 1,664,500 records.

**Population and clients.** Retain the contiguous 48 states and observations satisfying `AGEP > 16`, `PINCP > 100`, and `WKHP > 0`. The resulting pool contains 1,644,152 records, with 3,064–195,665 records per state. The selected fields are complete. Every repetition uses 4,800 records: 3,840 for training and 960 for testing. All states have 80 training records and $p=13$.

**Preprocessing.** Set $y=\log(\mathrm{PINCP})$. Excluding `OCCP`, `RELP`, and `POBP`, and grouping marital status, race, and employment sector, follows Appendix C.1 of [Diana et al., Attribute Inference Attacks for Federated Regression Tasks](https://doi.org/10.1609/aaai.v39i15.33787). The log-income transformation is also used in the authors' [linear-regression data loader](https://github.com/francescodiana99/fedkit-learn/blob/93dfc110c6655d7784294e14f824fda5a922d8fa/fedklearn/datasets/income/income.py). Age squared, `log1p(WKHP)`, and the following education grouping specify the representation used here.

| Predictor(s) | Definition |
| --- | --- |
| Age, age squared | `AGEP`, `AGEP^2` |
| Log weekly hours | `log(1 + WKHP)` |
| Female | `SEX == 2` |
| Married | `MAR == 1` |
| White | `RAC1P == 1` |
| Private/public employment | Indicators for `COW` in {1,2} and {3,4,5}; other codes are the reference |
| Education | Indicators for `SCHL` in {16,17}, {18,19,20}, {21}, and {22,23,24}; codes 1–15 are the reference |

Together with an intercept these give 13 coefficients. Coding definitions follow the [2018 ACS PUMS dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2018.pdf). State codes and source-row identifiers serve only for grouping and indexing.

**Graph.** Two retained states are connected when their polygons share a nonzero boundary segment. The boundary geometry is the [Plotly U.S. county GeoJSON](https://raw.githubusercontent.com/plotly/datasets/master/geojson-counties-fips.json), aggregated by state. Point-only contacts are excluded. The graph has 48 nodes, 105 undirected edges, mean degree 4.375, and degree range 1–8, and is connected. `data/state.csv` stores the state pairs; `data/Adj.csv` gives the adjacency matrix in client order.

![ACS state-level graph with 48 clients and 105 edges](assets/acs_state_network.png)

The map displays exactly these state connections. The northeastern inset enlarges the same nodes and edges. Node locations are for display; the edges follow the boundary-segment rule.

### 4.3 Ames Housing

**Source.** The data described by [De Cock (2011)](https://doi.org/10.1080/10691898.2011.11889627) contain 2,930 residential sales in Ames, Iowa, during 2006–2010. The [original data](https://jse.amstat.org/v19n3/decock/AmesHousing.txt) and [variable definitions](https://jse.amstat.org/v19n3/decock/DataDocumentation.txt) are supplied in `data/`. Approximate residential coordinates come from [modeldata](https://modeldata.tidymodels.org/reference/ames.html), using its [public data file](https://github.com/tidymodels/modeldata/blob/main/data/ames.rda).

**Preprocessing and clients.** The response is $\log(\mathrm{SalePrice})$. Two records have missing values in the selected numerical predictors and are removed. Neighborhoods with fewer than eight complete records are excluded: GrnHill contributes two records and Landmrk one. This leaves 2,925 observations in 26 neighborhoods, with 8–443 observations per client. All retained observations are used in each split, giving 2,351 training and 574 test observations.

The design contains an intercept and these 21 predictors:

| Predictor group | Transformation |
| --- | --- |
| Areas | `log1p(Lot.Area)`, `log(Gr.Liv.Area)`, `log1p(Total.Bsmt.SF)`, `log1p(Garage.Area)` |
| Age | Sale year minus construction year; sale year minus remodeling year |
| Interior/facility counts | Full baths, half baths, bedrooms, total rooms, fireplaces, garage cars |
| Outdoor areas | `log1p` of wood-deck, open-porch, and enclosed-porch area |
| Central air | Indicator for `Central.Air == 'Y'` |
| Calendar | Sale year minus 2006, $\sin(2\pi(\mathrm{month}-1)/12)$, $\cos(2\pi(\mathrm{month}-1)/12)$ |
| Ratings | Overall quality and overall condition |

Positive living area is log-transformed; other area variables use `log1p` to retain zero values. The response and predictors form a model linear in its coefficients. The data publication supports the regression task and variable definitions; the displayed feature transformations specify this experiment's representation.

Training sizes range from 7 to 355. Blueste, Greens, NPkVill, and Veenker have fewer training observations than $p=22$; the other 22 clients have at least 22. Neighborhood identity and geographical coordinates are used for client definition and graph construction rather than as predictors.

**Graph.** For each retained neighborhood, average the publicly available residential coordinates to obtain a fixed representative location. Distances use the local planar approximation $111.195(\mathrm{longitude}\cos\bar\phi,\mathrm{latitude})$, with $\bar\phi$ the mean neighborhood latitude in radians. Connect each neighborhood to its three nearest neighbors and symmetrize by retaining an edge selected by either endpoint. The connected graph has 26 nodes, 44 undirected edges, and degrees 3–5. The graph represents spatial proximity between neighborhoods; its locations and edge rule do not use sale prices.

### 4.4 California Housing

**Source.** California Housing contains census block-group characteristics from the 1990 census and recorded median house values; see [Pace and Barry (1997)](https://doi.org/10.1016/S0167-7152(96)00140-X) and the [dataset description](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html). The supplied `housing.csv` has 20,640 rows and includes `ocean_proximity` and missing bedroom counts.

**Preprocessing and clients.** Assign observations to counties using their coordinates and the polygons in the [Plotly county GeoJSON](https://raw.githubusercontent.com/plotly/datasets/master/geojson-counties-fips.json). Polygon holes are excluded. Remove 230 observations that cannot be assigned to a county, remove incomplete records, and require positive household counts and house values. These steps leave 20,204 observations. Retain counties with at least four valid records, obtaining 20,201 observations in 57 counties. County sizes range from 8 to 5,750. Recorded upper-capped house values remain in the data.

Set $y=\log(v)$, where $v$ denotes `median_house_value`. The predictors are:

| Predictor(s) | Definition |
| --- | --- |
| Income | `log1p(median_income)` |
| Age | `housing_median_age` |
| Household-normalized quantities | `log1p(total_rooms / households)`, `log1p(total_bedrooms / households)`, `log1p(population / households)` |
| Location | Latitude and longitude |
| Coastal categories | Indicators for `NEAR OCEAN`, `NEAR BAY`, `INLAND`, and `ISLAND`; reference category `<1H OCEAN` |

These 11 predictors and an intercept give $p=12$. Each repetition uses 16,182 training and 4,019 test observations. Training sizes range from 7 to 4,600; Del Norte, Modoc, and Sierra have 9, 7, and 7 training observations, respectively. The other 54 clients have at least 12.

[Network Lasso](https://doi.org/10.1145/2783258.2783313) provides a related housing-regression example with standardized features and prices and geographical coupling, using Sacramento residential transactions. Here, log house value, household-normalized variables, coastal indicators, and county clients define the California representation. The common standardization constants are estimated from the current training data as described in Section 3.2.

**Graph.** Connect two retained counties if their polygons share a nonzero boundary segment, comparing segment endpoints rounded to six decimal places. Point-only contacts are excluded. The binary undirected graph has 57 nodes and 133 edges, is connected, and has degrees 1–8. Nodes follow ascending county FIPS codes. `data/county.csv` records county identities and counts, and `data/Adj.csv` records the graph.

### 4.5 Relationship between the graph constructions

The administrative level determines the available geographical relation. Communities and Crime uses county clients with state membership to define dense within-state links and sparse cross-state links. ACS uses state clients and state boundaries; California uses county clients and county boundaries. Ames provides neighborhood labels and residential coordinates, supporting a local nearest-neighbor graph. In each case, the graph describes the communication pairs available to DPerFL-RSR and is fixed independently of the fitted regression coefficients.

## 5. Real-data results

| Dataset | Method | Penalty | MSE (SD) | AMS (SD) | Batch time (min) |
| --- | --- | --- | ---: | ---: | ---: |
| Communities and Crime | Individual | SCAD | 0.54998 (0.16665) | 267.973 (7.006) | 13.667 |
| Communities and Crime | Individual | MCP | 0.57062 (0.16440) | 266.347 (6.915) | 13.472 |
| Communities and Crime | PerFL-RSR | SCAD | 0.37773 (0.12416) | 9.520 (0.665) | 168.161 |
| Communities and Crime | PerFL-RSR | MCP | 0.37907 (0.12637) | 9.533 (0.644) | 136.584 |
| Communities and Crime | DPerFL-RSR | SCAD | 0.30771 (0.08642) | 13.280 (1.673) | 10.059 |
| Communities and Crime | DPerFL-RSR | MCP | 0.31116 (0.08664) | 9.253 (1.415) | 9.368 |
| ACS | Individual | SCAD | 0.87449 (0.06053) | 194.307 (6.247) | 1.361 |
| ACS | Individual | MCP | 0.85229 (0.05882) | 198.147 (6.390) | 1.344 |
| ACS | PerFL-RSR | SCAD | 0.72050 (0.04778) | 11.267 (0.875) | 7.378 |
| ACS | PerFL-RSR | MCP | 0.72050 (0.04778) | 11.267 (0.875) | 6.065 |
| ACS | DPerFL-RSR | SCAD | 0.71508 (0.04562) | 10.120 (0.900) | 0.915 |
| ACS | DPerFL-RSR | MCP | 0.71177 (0.04725) | 10.653 (1.180) | 0.876 |
| Ames | Individual | SCAD | 0.02685 (0.00409) | 95.507 (3.978) | 4.467 |
| Ames | Individual | MCP | 0.02594 (0.00357) | 90.413 (3.175) | 4.465 |
| Ames | PerFL-RSR | SCAD | 0.02135 (0.00352) | 14.280 (1.180) | 5.310 |
| Ames | PerFL-RSR | MCP | 0.02134 (0.00352) | 14.547 (1.189) | 4.183 |
| Ames | DPerFL-RSR | SCAD | 0.02027 (0.00356) | 12.160 (5.477) | 2.465 |
| Ames | DPerFL-RSR | MCP | 0.02013 (0.00354) | 11.920 (1.916) | 2.397 |
| California Housing | Individual | SCAD | 0.07935 (0.01183) | 148.280 (4.082) | 72.304 |
| California Housing | Individual | MCP | 0.07831 (0.01219) | 148.800 (4.331) | 72.545 |
| California Housing | PerFL-RSR | SCAD | 0.13757 (0.01027) | 10.920 (0.818) | 22.453 |
| California Housing | PerFL-RSR | MCP | 0.13780 (0.01059) | 10.947 (0.837) | 21.250 |
| California Housing | DPerFL-RSR | SCAD | 0.07951 (0.00704) | 47.293 (3.893) | 9.358 |
| California Housing | DPerFL-RSR | MCP | 0.07826 (0.00679) | 42.693 (3.373) | 12.460 |

**Communities and Crime.** DPerFL-RSR attains the lowest mean MSE and MSE standard deviation under both penalties. Relative to PerFL-RSR, mean MSE decreases by 18.5% with SCAD and 17.9% with MCP, while batch time decreases by 94.0% and 93.1%, respectively. Its mean AMS is substantially below individual estimation; MCP also gives the lowest mean AMS among the three methods. These results support information sharing when every client has fewer training observations than coefficients.

**ACS.** DPerFL-RSR has the lowest mean MSE, mean AMS, and batch time under both penalties. Relative to PerFL-RSR, mean MSE decreases by 0.75% with SCAD and 1.21% with MCP, while batch time decreases by 87.6% and 85.6%, respectively. This low-dimensional setting illustrates prediction and coefficient-grouping benefits from geographically restricted personalization.

**Ames Housing.** DPerFL-RSR has the lowest mean MSE, mean AMS, and batch time under both penalties. Relative to PerFL-RSR, SCAD and MCP reduce mean MSE by 5.1% and 5.7%, mean AMS by 14.8% and 18.1%, and batch time by 53.6% and 42.7%, respectively. This experiment combines high- and low-dimensional clients with unequal local sample sizes.

**California Housing.** Relative to PerFL-RSR, DPerFL-RSR reduces mean MSE by 42.2% with SCAD and 43.2% with MCP, and batch time by 58.3% and 41.4%, respectively. Its mean MSE is numerically close to individual estimation: 0.07951 versus 0.07935 with SCAD and 0.07826 versus 0.07831 with MCP. At these prediction-error levels, mean AMS is 68.1% and 71.3% lower, and batch time is 87.1% and 82.8% shorter, respectively, than individual estimation. The results illustrate prediction with fewer distinct coefficient values across a mixture of high- and low-dimensional clients.

### Repeated-split hypothesis comparisons

We use two-sided tests of the mean test-MSE difference between DPerFL-RSR and each comparator under the same penalty. ACS, Ames, and California use paired $t$-tests on the shared splits. Communities and Crime uses Welch's two-sample $t$-test, retaining its method-specific splitting protocol. Holm adjustment is applied to the four displayed comparisons within each dataset: two penalties times two comparators.

These are exploratory, retrospective comparisons of the reported configurations on the retained datasets and repeated-split protocol. The 75 repetitions summarize resampling variability within each dataset. The adjustment family consists of the four displayed comparisons.

| Dataset | Penalty | Mean MSE difference vs. PerFL-RSR | Holm $p$ | Mean MSE difference vs. individual | Holm $p$ |
| --- | --- | ---: | ---: | ---: | ---: |
| Communities and Crime | SCAD | −0.07001662 | 0.0002033 | −0.24226321 | $2.0505\times10^{-19}$ |
| Communities and Crime | MCP | −0.06791099 | 0.0002033 | −0.25945791 | $1.8880\times10^{-21}$ |
| ACS | SCAD | −0.00542045 | $1.1337\times10^{-7}$ | −0.15941449 | $1.8168\times10^{-54}$ |
| ACS | MCP | −0.00872804 | $2.8963\times10^{-12}$ | −0.14051845 | $1.2164\times10^{-52}$ |
| Ames Housing | SCAD | −0.00108533 | $1.6026\times10^{-18}$ | −0.00658228 | $4.6458\times10^{-33}$ |
| Ames Housing | MCP | −0.00121612 | $7.4136\times10^{-22}$ | −0.00581655 | $8.2868\times10^{-28}$ |
| California Housing | SCAD | −0.05806338 | $1.6223\times10^{-67}$ | 0.00015672 | 1.0000 |
| California Housing | MCP | −0.05953964 | $7.7472\times10^{-66}$ | −0.00004304 | 1.0000 |

Negative differences indicate lower mean MSE for DPerFL-RSR. The California comparison with individual estimation is interpreted through the observed MSE values and accompanying AMS and runtime differences. Batch time is reported descriptively from each complete run.

The script `2.real data/realdata_comparisons.R` recomputes this table from the supplied results without fitting models. Run it with `2.real data` as the working directory. Its CSV output also contains unadjusted $p$-values and pointwise confidence intervals.

## 6. Reconstructing the prepared data

Run the following scripts from the relevant dataset directory, in the displayed order, if reconstructing inputs rather than using the supplied prepared data.

| Dataset | Processing script | Client/split script | Graph construction |
| --- | --- | --- | --- |
| Communities and Crime | `county_data_processing.R` | `client_splitting.R` | Constructed in the DPerFL-RSR fitting scripts |
| ACS | `state_data_processing.R` | `client_splitting.R` | `adj_test.R` |
| Ames Housing | `neighborhood_data_processing.R` | `client_splitting.R` | `adj_test.R` |
| California Housing | `county_data_processing.R` | `client_splitting.R` | `adj_test.R` |

The data files needed by these scripts are contained in each experiment's own `data/` directory. Paths within the experiment scripts are relative to that directory's parent. ACS state connections are supplied in `state.csv`; Ames uses the supplied residential coordinates; California includes the county polygons. No files from another experiment directory are needed to fit an individual dataset.
