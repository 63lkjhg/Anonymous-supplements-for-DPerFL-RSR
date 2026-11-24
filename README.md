# DPerFL-RSR

DPerFL-RSR is a decentralized method for robust, sparse personalized linear regression. This repository provides the R implementation, experimental data, saved results, and supplementary proofs.

## 1. Repository contents

- [sup.pdf](sup.pdf) provides detailed derivations of the Stage-1 and Stage-2 updates, proofs of the convergence and statistical results, and additional synthetic experiments examining the Huber and penalty parameters and the selection of client degree.
- [ref.bib](ref.bib) provides the BibTeX references for the main manuscript, covering personalized and decentralized federated learning, robust regression, nonconvex regularization, and dataset sources. Its citation keys correspond to those used in the manuscript's LaTeX source.
- The ZIP archives in `archives/` contain the R implementations, prepared data, saved experimental results, and plotting scripts. Extract them into the same destination directory to obtain the structure below.
- [assets/acs_state_network.png](assets/acs_state_network.png) shows the state-level graph used in the ACS experiment.
- [assets/asynchronous_AD_time.png](assets/asynchronous_AD_time.png) shows the synchronous and asynchronous AD curves under system heterogeneity.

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
  3.asynchronous/
    DPerFL-RSR_SCAD.R
    DPerFL-RSR_MCP.R
    functions.R
    extract_results.R
    plot.R
    notes.txt
    AD_time.xlsx
    AD_time.png
    AD_time.pdf
    results/
  template/
```

Each real-data directory contains `data/`, `func_for_centralized/`, `results/`, preprocessing and graph scripts, ten method/configuration scripts, and `realdata_results_original_75.xlsx`. DPerFL-RSR, PerFL-RSR, individual estimation, and FedAvg each provide SCAD and MCP entries; Ditto and IFCA each provide one Huber–ridge entry. The workbook sheets `temp` and `original` contain formatted and numerical summaries.

### Download and extraction

Download every archive listed for the selected experiment.

| Experiment or component | Archives |
| --- | --- |
| Synthetic experiments | [01_synthetic.zip](archives/01_synthetic.zip) |
| Communities and Crime | [02_communities_crime_code.zip](archives/02_communities_crime_code.zip), [02_communities_crime_data.zip](archives/02_communities_crime_data.zip), [02_communities_crime_results_01.zip](archives/02_communities_crime_results_01.zip), [02_communities_crime_results_02.zip](archives/02_communities_crime_results_02.zip), [02_communities_crime_results_03.zip](archives/02_communities_crime_results_03.zip) |
| ACS: experiment scripts, saved splits and results | [03_acs_experiment_code.zip](archives/03_acs_experiment_code.zip), [03_acs_experiment_data.zip](archives/03_acs_experiment_data.zip), [03_acs_experiment_results_01.zip](archives/03_acs_experiment_results_01.zip), [03_acs_experiment_results_02.zip](archives/03_acs_experiment_results_02.zip) |
| ACS: source data | [04_acs_source.zip](archives/04_acs_source.zip) |
| ACS: processed data | [05_acs_processed.zip](archives/05_acs_processed.zip) |
| ACS: processed data with client identifiers | [06_acs_clients.zip](archives/06_acs_clients.zip) |
| Ames Housing | [07_ames_code.zip](archives/07_ames_code.zip), [07_ames_data.zip](archives/07_ames_data.zip), [07_ames_results_01.zip](archives/07_ames_results_01.zip), [07_ames_results_02.zip](archives/07_ames_results_02.zip) |
| California Housing: scripts, data and results | [08_california_experiment_code.zip](archives/08_california_experiment_code.zip), [08_california_experiment_data.zip](archives/08_california_experiment_data.zip), [08_california_experiment_results_01.zip](archives/08_california_experiment_results_01.zip), [08_california_experiment_results_02.zip](archives/08_california_experiment_results_02.zip) |
| California Housing: saved splits 01--25 | [09_california_splits_01_25.zip](archives/09_california_splits_01_25.zip) |
| California Housing: saved splits 26--50 | [10_california_splits_26_50.zip](archives/10_california_splits_26_50.zip) |
| California Housing: saved splits 51--75 | [11_california_splits_51_75.zip](archives/11_california_splits_51_75.zip) |
| Method templates and cross-dataset comparisons | [12_templates_and_comparisons.zip](archives/12_templates_and_comparisons.zip) |
| System heterogeneity: synchronous and asynchronous DPerFL-RSR | [13_asynchronous_01.zip](archives/13_asynchronous_01.zip), [13_asynchronous_02.zip](archives/13_asynchronous_02.zip), [13_asynchronous_03.zip](archives/13_asynchronous_03.zip), [13_asynchronous_04.zip](archives/13_asynchronous_04.zip), [13_asynchronous_05.zip](archives/13_asynchronous_05.zip), [13_asynchronous_06.zip](archives/13_asynchronous_06.zip) |

Extract every archive listed for the selected experiment into the same short local path, preserving the stored paths. For ACS, combine groups 03--06; for California Housing, combine groups 08--11. For the asynchronous experiment, combine all six group-13 archives. These archives store complete Rdata files and require no additional reconstruction script.

The extracted files form the `final version/` tree shown above. Run the fitting, summary, or plotting scripts from their corresponding experiment directories.

## 2. Computational environment and execution

The experiments use R 4.1.2 on Windows with an AMD Ryzen 9 7940HX processor. Real-data experiments use 31 parallel workers for 75 repetitions. The system-heterogeneity experiment uses 16 parallel workers for 100 paired repetitions per noise/penalty configuration. Run method/penalty batches successively in separate R sessions.

The fitting dependencies are `MASS`, `dplyr`, `doParallel`, `foreach`, `Matrix`, `ncvreg`, and `ILAMM`. California geographical preprocessing also uses `jsonlite`. The ACS, Ames, and California workbook summaries use `xml2` and `zip`; synthetic plotting scripts additionally use `readxl`. Versions used for the real-data experiments include MASS 7.3-54, dplyr 1.1.0, doParallel 1.0.17, foreach 1.5.2, Matrix 1.3-4, ncvreg 3.13.0, and ILAMM 1.0.0. The PerFL-RSR implementation and its dependencies follow [Liu et al.](https://doi.org/10.1080/01621459.2024.2321652). The asynchronous experiment implements the numerical updates and discrete-event simulation in R. It uses `MASS` for data generation, `zip` for workbook export, and `readxl` and `ggplot2` for plotting. Parallel execution uses the R-supplied `parallel` package.

Set the R working directory to the selected experiment directory. For example, from the extracted `final version` directory:

```r
setwd('2.real data/2.2 ACS')
source('DPerFL-RSR_SCAD.R')
```

Use the supplied prepared inputs for fitting. Each fitting entry writes aggregate results to `results/realdata_<method>_<configuration>.Rdata`. The result packages include replicate-level metrics, configuration information, and aggregate summaries. The supplied workbooks summarize all ten configurations.

For ACS, Ames, and California Housing, run `realdata_temp.R` after all ten result files are available to regenerate the two-sheet workbook. For Communities and Crime, the supplied workbook contains the experimental summary, and `realdata_temp.R` runs a single DPerFL-RSR/SCAD example using the first saved train–test split and the parameters in Section 3.3. It prints MSE and AMS to the console.

Synthetic experiments are organized into comparison, connection-ratio, parameter, and noise subdirectories. Run their scripts from the corresponding experiment directory. The `template` directory contains self-contained examples for the methods. For all four comparison methods, non-intercept covariates are generated and standardized separately within each client before generating the response from the specified coefficients and noise. The design matrix includes a leading column of ones.

For method comparisons, use the same `SYNTH_M`, `SYNTH_N`, and `SYNTH_NOISE` settings for every method. The three client/sample-size pairs are `(20, 50)`, `(20, 100)`, and `(50, 100)`; noise is `t` or `normal`, with SCAD and MCP evaluated separately. The default Individual and DPerFL-RSR entries both use `(50, 100)`. For example, set `Sys.setenv(SYNTH_M="20", SYNTH_N="50", SYNTH_NOISE="t")` before running the selected comparison entry in a fresh R session.

When iteration histories are requested, `trace$k` counts completed updates; the coefficient state has manuscript superscript `k+1`. The parameter `K2` counts both stages, so Stage 2 performs `K2-K1` updates.

### Saved results

The synthetic result objects are stored in the supplied Rdata files, relative to `final version/`:

| Result collection | File locations | Object |
| --- | --- | --- |
| Method comparison: normal noise, SCAD | `1.synthetic data/1.4 noise/normal/clients/results/M_normal_SCAD.Rdata` | `comparison_records` |
| Method comparison: normal noise, MCP | `1.synthetic data/1.4 noise/normal/clients/results/M_normal_MCP.Rdata` | `comparison_records` |
| Method comparison: Student's t noise, SCAD | `1.synthetic data/1.4 noise/t/clients/results/M_t_SCAD.Rdata` | `comparison_records` |
| Method comparison: Student's t noise, MCP | `1.synthetic data/1.4 noise/t/clients/results/M_t_MCP.Rdata` | `comparison_records` |
| Noise experiments | The four Rdata files in each `1.synthetic data/1.4 noise/<noise>/<axis>/results/` directory | `complete_records` |
| Real-data PerFL-RSR | `2.real data/<dataset>/results/realdata_PerFL-RSR_SCAD.Rdata`, `realdata_PerFL-RSR_MCP.Rdata` | `res_all` |
| System heterogeneity | `3.asynchronous/results/{t,normal,cauchy}_{SCAD,MCP}.Rdata` (six files) | `result` |

Each comparison object contains 12 configurations, indexed by method, penalty, noise, client count, and local sample size. The four objects cover all 48 comparison configurations. Each noise object contains one method/penalty configuration, organized by the varied grid value; the 36 files cover three noise distributions and three varying dimensions. Records contain replicate-level metrics, configuration information, and summaries.

For example, with `final version` as the R working directory:

```r
saved <- new.env()
load('1.synthetic data/1.4 noise/normal/clients/results/M_normal_SCAD.Rdata', envir = saved)
configuration <- saved$comparison_records$configurations[['PerFL-RSR_SCAD_normal_20_50']]
configuration$metrics
configuration$statistics
```

## 3. Real-data experimental design

### 3.1 Client sizes and coefficient dimensions

Here, $p$ includes the intercept and $n_m$ is the number of training observations at client $m$. We classify clients with $n_m<p$ as high-dimensional and those with $n_m\ge p$ as low-dimensional.

| Dataset | Observations used | Clients | $p$ | Training observations per client | Clients with $n_m<p$ | Graph edges |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Communities and Crime | 1,054 | 111 counties | 100 | 3–61 | 111 | 896 |
| ACS | 4,800 per repetition, drawn from 1,644,152 eligible records | 48 states | 13 | 80 | 0 | 105 |
| Ames Housing | 2,925 | 26 neighborhoods | 22 | 7–355 | 4 | 44 |
| California Housing | 20,201 | 57 counties | 12 | 7–4,600 | 3 | 133 |

The four datasets cover community crime, personal income, and housing prices. Communities and Crime has entirely high-dimensional clients, ACS has entirely low-dimensional clients, and Ames and California Housing contain both. Client identities follow geographical fields or geographical assignment of the original observations. DPerFL-RSR, PerFL-RSR, individual estimation, and FedAvg are evaluated with SCAD and MCP. Ditto and IFCA use Huber–ridge local objectives. Each configuration is evaluated over the same 75 saved splits.

### 3.2 Training and test data

For Communities and Crime, Ames, and California Housing, each client contributes all its retained observations. In every repetition, $n_{m,\mathrm{test}}=\max\{1,\lfloor0.2N_m\rfloor\}$ observations are sampled without replacement for testing, where $N_m$ is the client's total sample size. The remaining observations are used for training.

For ACS, every repetition samples 100 eligible observations without replacement within each state and then assigns 80 to training and 20 to testing. Sampling is repeated from the full eligible state pool in each repetition.

All four datasets use 75 presaved splits, `data/train_test_01.rds` through `data/train_test_75.rds`. All ten method/configuration entries read the same split for a given repetition. Splits are generated with seed 1 using `L'Ecuyer-CMRG`, `Inversion`, and `Rejection`.

For ACS, Ames, and California Housing, the non-intercept predictors and the log response are centered and scaled using the pooled training observations in the current repetition. The same training means and sample standard deviations are used at every client and applied to test predictors. The intercept remains one. Predictions are transformed back to the original log-response scale before evaluating MSE. Ames and California Housing assign a scale of one to predictors with zero variance in the pooled training observations. The ACS script checks that each non-intercept predictor has positive training variance. Local constant columns and rank-deficient client matrices are retained with the common feature ordering.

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

For all four real datasets, $\iota_1=\iota_2=3$, $\rho_1=\rho_2^{(K_1+1)}=2$, $a=0.75$, and $\tau=75000$. The script parameter $K_2$ is the total iteration count: Stage 2 performs $K_2-K_1$ updates. The geographically defined graph specifies the pairs coupled by DPerFL-RSR. At iteration $k_2$, DPerFL-RSR uses $\rho_2^{(k_2)}=\rho_2^{(K_1+1)}[1+(k_2-K_1-1)/\tau]^a$. The experiments in `1.synthetic data/` use $a=0.75$ and $\tau=7500$.

Individual estimation uses $K_1=6000$, $\sigma=1$, $\lambda_2=0.1$, $\iota_2=3$, and $\rho_1=2$ on each dataset. It fits a separate sparse Huber regression at each client.

PerFL-RSR uses Huber parameter 3, `itermax=1000`, `proportion=1`, $\rho=2$, $\tau=1$, and $\iota=3$. Its penalty sequence is `exp(seq(log(10), log(1e-6), length=10))`, with fusion and sparsity parameters equal to its second and sixth entries, approximately 1.668100537 and 0.001291550. Initialization uses the first column of `Unitfit`'s coefficient output, including its training-only two-fold procedure. PerFL-RSR uses coefficient-change stopping and all-pairs fusion.

**FedAvg.** The implementation follows the Huber–SCAD/MCP template supplied with PerFL-RSR. Huber thresholds and penalty parameters are selected by two-fold cross-validation within each client's training data. The SCAD and MCP shape parameters are 3.7 and 3, respectively. Updates use $\rho=2$ and $\tau=0.03$, with equal weight assigned to each client during aggregation.

**Ditto and IFCA.** Both use the local objective

$$
F_m(\beta)=\frac{1}{n_m}\sum_i H_4(y_{mi}-x_{mi}^{\mathsf T}\beta)
+\frac{0.001}{2}\|\beta\|_2^2,
$$

where $H_4$ is the Huber loss with threshold 4. The ridge term acts on all coefficients, including the intercept, and gives a strongly convex, smooth local objective.

[Ditto](https://proceedings.mlr.press/v139/li21h.html) estimates an equal-client global model $w$ and personalized models $v_m$ with objectives

$$
G(w)=\frac1M\sum_m F_m(w),\qquad
h_m(v_m;w)=F_m(v_m)+\frac{0.1}{2}\|v_m-w\|_2^2.
$$

Each round takes one full-gradient step in each branch, using step sizes $1/(\max_m L_m+0.001)$ globally and $1/(L_m+0.001+0.1)$ locally, where $L_m=\|X_m\|_2^2/n_m$. All coefficients start at zero. Its public reference implementation is [litian96/ditto](https://github.com/litian96/ditto).

[IFCA](https://papers.neurips.cc/paper_files/paper/2020/hash/e32cc80bf07915058ce90722ee17bb71-Abstract.html) maintains $K=2$ cluster models for Communities and Crime, ACS, and Ames, and $K=4$ for California Housing. Clients select the model with the smallest local training objective. Cluster gradients are summed and divided by the total client count $M$. Its public reference implementation is [jichan3751/ifca](https://github.com/jichan3751/ifca). DPerFL-RSR forms coordinate-wise groups through fusion, while IFCA uses a prespecified number of complete cluster models.

### 3.4 Evaluation and timing

For each repetition, the test MSE is computed within each client and then averaged equally across clients:

$$
\mathrm{MSE}=\frac{1}{M}\sum_{m=1}^{M}
\frac{1}{n_{m,\mathrm{test}}}
\sum_{i\in\mathcal T_m}(y_{mi}-\widehat y_{mi})^2.
$$

Communities and Crime is evaluated on its standardized response scale. ACS uses natural-log income; Ames and California use natural-log price. Within-dataset comparisons use the same response scale. For ACS, equal state test-set sizes also make the client average equal to the observation average.

AMS is the number of distinct scalar coefficient values after pooling the returned coefficients across clients and rounding to three decimal places, including intercepts and zero. It measures coefficient-value diversity and grouping.

Tables report means and sample standard deviations over 75 repetitions. Batch runtime is the recorded wall-clock time for all 75 repetitions with 31 workers, including the method-specific training pipeline and evaluation. Preprocessing and split generation precede fitting.

## 4. Dataset descriptions, preprocessing, and geographical graphs

### 4.1 Communities and Crime

**Source.** The [UCI Communities and Crime Unnormalized dataset](https://doi.org/10.24432/C5PC8X) provides community-level crime and socioeconomic variables. The response is `ViolentCrimesPerPop`.

**Preprocessing and clients.** Following the preprocessing of [PerFL-RSR](https://doi.org/10.1080/01621459.2024.2321652), we standardized the predictors and response across complete records before selecting counties and splitting the data. The prepared data contain 99 predictors and an intercept, with 1,054 observations assigned to 111 counties. Counties with at most three observations are excluded; retained county sizes range from 4 to 76. Each client's training size is below $p=100$.

**Graph.** Retained counties in the same state are fully connected. Each cross-state county pair is connected with probability 0.075, using seed 1 in the fitting scripts. The fitted graph has 896 undirected edges and degrees between 3 and 29. It represents dense within-state collaboration together with less frequent cross-state links. The fitting scripts construct this graph directly.

### 4.2 ACS personal income

**Source.** We use [OpenML ACSIncome, dataset 43141, version 3](https://www.openml.org/search?type=data&id=43141), derived from the 2018 American Community Survey. The supplied numeric `PINCP` field is the continuous income response. The source contains 1,664,500 records.

**Population and clients.** Retain the contiguous 48 states and observations satisfying `AGEP > 16`, `PINCP > 100`, and `WKHP > 0`. The resulting pool contains 1,644,152 records, with 3,064–195,665 records per state. The selected fields are complete. Every repetition uses 4,800 records: 3,840 for training and 960 for testing. All states have 80 training records and $p=13$.

**Preprocessing.** Set $y=\log(\mathrm{PINCP})$. Following Appendix C.1 of [Diana et al., Attribute Inference Attacks for Federated Regression Tasks](https://doi.org/10.1609/aaai.v39i15.33787), we omit `OCCP`, `RELP`, and `POBP` and group the categories of marital status, race, and employment sector. The log-income transformation is also used in the authors' [linear-regression data loader](https://github.com/francescodiana99/fedkit-learn/blob/93dfc110c6655d7784294e14f824fda5a922d8fa/fedklearn/datasets/income/income.py). Age squared, `log1p(WKHP)`, and the following education grouping specify the representation used here.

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

**Graph.** Two retained states are connected when their polygons share a nonzero boundary segment. The boundary geometry is the [Plotly U.S. county GeoJSON](https://raw.githubusercontent.com/plotly/datasets/master/geojson-counties-fips.json), aggregated by state. The graph has 48 nodes, 105 undirected edges, mean degree 4.375, and degree range 1–8, and is connected. `data/state.csv` stores the state pairs; `data/Adj.csv` gives the adjacency matrix in client order.

![ACS state-level graph with 48 clients and 105 edges](assets/acs_state_network.png)

The northeastern inset enlarges the state connections in that region.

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

Positive living area is log-transformed; other area variables use `log1p` to retain zero values.

Training sizes range from 7 to 355. Blueste, Greens, NPkVill, and Veenker have fewer training observations than $p=22$; the other 22 clients have at least 22. Neighborhood identity and geographical coordinates define the clients and the geographical graph.

**Graph.** For each retained neighborhood, average the publicly available residential coordinates to obtain a fixed representative location. Distances use the local planar approximation $111.195(\mathrm{longitude}\cos\bar\phi,\mathrm{latitude})$, with $\bar\phi$ the mean neighborhood latitude in radians. Connect each neighborhood to its three nearest neighbors and symmetrize by retaining an edge selected by either endpoint. The connected graph has 26 nodes, 44 undirected edges, and degrees 3–5. The graph represents spatial proximity between neighborhoods.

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

**Graph.** Connect two retained counties if their polygons share a nonzero boundary segment, comparing segment endpoints rounded to six decimal places. The binary undirected graph has 57 nodes and 133 edges, is connected, and has degrees 1–8. Nodes follow ascending county FIPS codes. `data/county.csv` records county identities and counts, and `data/Adj.csv` records the graph.

### 4.5 Relationship between the graph constructions

The administrative level determines the available geographical relation. Communities and Crime uses county clients with state membership to define dense within-state links and sparse cross-state links. ACS uses state clients and state boundaries; California uses county clients and county boundaries. Ames provides neighborhood labels and residential coordinates, supporting a local nearest-neighbor graph. Each graph specifies a fixed set of client-to-client communication links for DPerFL-RSR.

## 5. Real-data results

| Dataset | Method | Penalty | MSE (SD) | AMS (SD) | Batch time (min) |
| --- | --- | --- | ---: | ---: | ---: |
| Communities and Crime | Individual | SCAD | 0.54993 (0.16602) | 268.027 (6.936) | 13.358 |
| Communities and Crime | Individual | MCP | 0.56379 (0.16716) | 266.480 (7.167) | 13.559 |
| Communities and Crime | FedAvg | SCAD | 0.96249 (0.26303) | 1.000 (0.000) | 2.509 |
| Communities and Crime | FedAvg | MCP | 0.96248 (0.26303) | 1.000 (0.000) | 2.575 |
| Communities and Crime | Ditto | L2 | 0.34160 (0.12046) | 387.840 (11.921) | 2.752 |
| Communities and Crime | IFCA | L2 | 0.36642 (0.10564) | 147.907 (4.722) | 5.148 |
| Communities and Crime | PerFL-RSR | SCAD | 0.38483 (0.14922) | 38.213 (2.440) | 173.941 |
| Communities and Crime | PerFL-RSR | MCP | 0.38393 (0.14881) | 39.427 (2.590) | 124.676 |
| Communities and Crime | DPerFL-RSR | SCAD | 0.30882 (0.08543) | 12.493 (1.597) | 8.557 |
| Communities and Crime | DPerFL-RSR | MCP | 0.31255 (0.08576) | 8.320 (1.232) | 8.355 |
| ACS | Individual | SCAD | 0.87449 (0.06053) | 194.307 (6.247) | 1.361 |
| ACS | Individual | MCP | 0.85229 (0.05882) | 198.147 (6.390) | 1.344 |
| ACS | FedAvg | SCAD | 0.84590 (0.16122) | 5.613 (1.762) | 4.721 |
| ACS | FedAvg | MCP | 0.84922 (0.16023) | 4.693 (1.676) | 4.710 |
| ACS | Ditto | L2 | 0.78784 (0.05172) | 448.520 (9.896) | 1.099 |
| ACS | IFCA | L2 | 0.70312 (0.04467) | 14.413 (4.117) | 2.360 |
| ACS | PerFL-RSR | SCAD | 0.72035 (0.04780) | 12.867 (0.342) | 7.056 |
| ACS | PerFL-RSR | MCP | 0.72034 (0.04781) | 12.867 (0.342) | 5.866 |
| ACS | DPerFL-RSR | SCAD | 0.71508 (0.04562) | 10.093 (0.857) | 0.763 |
| ACS | DPerFL-RSR | MCP | 0.71174 (0.04728) | 10.547 (1.004) | 0.757 |
| Ames | Individual | SCAD | 0.02685 (0.00409) | 95.507 (3.978) | 4.467 |
| Ames | Individual | MCP | 0.02594 (0.00357) | 90.413 (3.175) | 4.465 |
| Ames | FedAvg | SCAD | 0.06641 (0.06800) | 6.493 (3.800) | 3.220 |
| Ames | FedAvg | MCP | 0.07516 (0.07203) | 5.400 (3.639) | 3.247 |
| Ames | Ditto | L2 | 0.01720 (0.00280) | 305.720 (6.432) | 0.652 |
| Ames | IFCA | L2 | 0.01973 (0.00350) | 32.933 (9.878) | 1.185 |
| Ames | PerFL-RSR | SCAD | 0.02133 (0.00352) | 19.080 (1.228) | 5.049 |
| Ames | PerFL-RSR | MCP | 0.02132 (0.00352) | 19.267 (1.234) | 4.102 |
| Ames | DPerFL-RSR | SCAD | 0.02027 (0.00356) | 11.840 (4.378) | 2.223 |
| Ames | DPerFL-RSR | MCP | 0.02013 (0.00354) | 11.480 (1.492) | 2.224 |
| California Housing | Individual | SCAD | 0.07935 (0.01183) | 148.280 (4.082) | 72.304 |
| California Housing | Individual | MCP | 0.07831 (0.01219) | 148.800 (4.331) | 72.545 |
| California Housing | FedAvg | SCAD | 0.35666 (0.15773) | 2.200 (1.551) | 18.903 |
| California Housing | FedAvg | MCP | 0.35645 (0.15550) | 1.920 (1.249) | 17.668 |
| California Housing | Ditto | L2 | 0.07455 (0.00954) | 438.187 (6.812) | 2.173 |
| California Housing | IFCA | L2 | 0.08179 (0.00994) | 44.160 (4.589) | 7.840 |
| California Housing | PerFL-RSR | SCAD | 0.13737 (0.01008) | 11.920 (0.395) | 20.925 |
| California Housing | PerFL-RSR | MCP | 0.13762 (0.01049) | 11.920 (0.319) | 19.947 |
| California Housing | DPerFL-RSR | SCAD | 0.07954 (0.00715) | 47.773 (4.260) | 9.246 |
| California Housing | DPerFL-RSR | MCP | 0.07829 (0.00694) | 43.293 (3.229) | 12.299 |

**Communities and Crime.** DPerFL-RSR attains the lowest mean MSE under both penalties. Relative to PerFL-RSR, mean MSE is 18.6%–19.8% lower, AMS is 67.3%–78.9% lower, and batch runtime is 93.3%–95.1% shorter. Its mean AMS is also lower than that of individual estimation, Ditto, and IFCA. These results support information sharing and coefficient grouping when every client has fewer training observations than coefficients.

**ACS.** DPerFL-RSR has lower mean MSE than PerFL-RSR, individual estimation, FedAvg, and Ditto, and the shortest batch runtime. IFCA gives the lowest mean MSE at 0.70312; DPerFL-RSR gives 0.71508 with SCAD and 0.71174 with MCP, together with 30.0% and 26.8% lower AMS than IFCA. This low-dimensional setting illustrates the relationship between prediction and coordinate-wise coefficient sharing.

**Ames Housing.** Relative to PerFL-RSR, DPerFL-RSR reduces mean MSE by 5.0%–5.6%, mean AMS by 37.9%–40.4%, and batch runtime by 45.8%–56.0%. Ditto gives the lowest mean MSE at 0.01720, while DPerFL-RSR has 96.1%–96.2% lower AMS. This experiment illustrates compact coefficient sharing across high- and low-dimensional clients with unequal sample sizes.

**California Housing.** Relative to PerFL-RSR, DPerFL-RSR reduces mean MSE by 42.1%–43.1% and batch runtime by 38.3%–55.8%. DPerFL-RSR and individual estimation have similar mean MSEs (0.07954 and 0.07935 with SCAD, 0.07829 and 0.07831 with MCP). Relative to individual estimation, DPerFL-RSR has 67.8% lower mean AMS with SCAD and 70.9% lower mean AMS with MCP. One possible interpretation is that county-level relationships admit approximate coefficient sharing, so fusion primarily reduces coefficient diversity while retaining similar prediction error. Relative to Ditto, DPerFL-RSR has 5.0%–6.7% higher mean MSE and 89.1%–90.1% lower mean AMS. These results illustrate the potential for a compact coefficient representation across a mixture of high- and low-dimensional clients.

### Repeated-split hypothesis comparisons

For each dataset, DPerFL-RSR under each penalty is compared with PerFL-RSR, individual estimation, FedAvg, Ditto, and IFCA on the shared splits. Mean paired differences describe performance across the repeated train–test splits. Two-sided $t$-based summaries use the conventional paired standard error and the [Nadeau–Bengio corrected-resampling approximation](https://doi.org/10.1023/A:1024068626366):

$$
\mathrm{SE}_{\mathrm{paired}}=\frac{s_d}{\sqrt{75}},
\qquad
\mathrm{SE}_{\mathrm{resampled}}=s_d\sqrt{\frac1{75}+q},
$$

where $s_d$ is the sample standard deviation of the 75 paired differences. Both calculations use 74 degrees of freedom. The ratio $q$ is evaluated using the pooled test-to-training sample-size ratio and the equal-client average of local test-to-training ratios. These provide approximate dependence-sensitivity analyses for the overlapping splits. Holm adjustment is applied to the ten contrasts within each dataset, separately for MSE and AMS. Confidence intervals are pointwise intervals for the corresponding paired differences.

| Dataset | Penalty | Comparator | Mean MSE difference | Paired Holm $p$ | Pooled-ratio Holm $p$ | Equal-client-ratio Holm $p$ |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Communities and Crime | SCAD | PerFL-RSR | -0.07601367 | 1.130e-10 | 0.351265 | 0.400641 |
| Communities and Crime | SCAD | individual | -0.24111388 | 1.121e-30 | 4.702e-05 | 8.407e-05 |
| Communities and Crime | SCAD | FedAvg | -0.65366748 | 1.191e-40 | 1.297e-08 | 3.295e-08 |
| Communities and Crime | SCAD | Ditto | -0.03277722 | 0.000478 | 0.703087 | 0.733765 |
| Communities and Crime | SCAD | IFCA | -0.05759835 | 9.494e-09 | 0.413195 | 0.457833 |
| Communities and Crime | MCP | PerFL-RSR | -0.07138065 | 3.908e-10 | 0.351265 | 0.400641 |
| Communities and Crime | MCP | individual | -0.25123970 | 1.095e-31 | 2.552e-05 | 4.719e-05 |
| Communities and Crime | MCP | FedAvg | -0.64993366 | 8.456e-41 | 1.185e-08 | 3.032e-08 |
| Communities and Crime | MCP | Ditto | -0.02904406 | 0.000478 | 0.703087 | 0.733765 |
| Communities and Crime | MCP | IFCA | -0.05386519 | 9.494e-09 | 0.413195 | 0.457833 |
| ACS | SCAD | PerFL-RSR | -0.00526313 | 2.341e-07 | 0.339603 | 0.339603 |
| ACS | SCAD | individual | -0.15941121 | 4.538e-54 | 2.358e-14 | 2.358e-14 |
| ACS | SCAD | FedAvg | -0.13082105 | 4.042e-10 | 0.339603 | 0.339603 |
| ACS | SCAD | Ditto | -0.07275940 | 1.547e-39 | 2.584e-07 | 2.584e-07 |
| ACS | SCAD | IFCA | 0.01196502 | 7.319e-16 | 0.112663 | 0.112663 |
| ACS | MCP | PerFL-RSR | -0.00859476 | 1.456e-11 | 0.322135 | 0.322135 |
| ACS | MCP | individual | -0.14054636 | 3.804e-52 | 3.029e-13 | 3.029e-13 |
| ACS | MCP | FedAvg | -0.13747293 | 1.466e-10 | 0.339603 | 0.339603 |
| ACS | MCP | Ditto | -0.07609817 | 3.735e-41 | 6.509e-08 | 6.509e-08 |
| ACS | MCP | IFCA | 0.00862624 | 4.042e-10 | 0.339603 | 0.339603 |
| Ames | SCAD | PerFL-RSR | -0.00106162 | 6.348e-18 | 0.045567 | 0.040324 |
| Ames | SCAD | individual | -0.00658176 | 1.179e-32 | 5.280e-05 | 3.847e-05 |
| Ames | SCAD | FedAvg | -0.04614165 | 2.967e-07 | 0.549106 | 0.527743 |
| Ames | SCAD | Ditto | 0.00306319 | 1.209e-22 | 0.010828 | 0.009094 |
| Ames | SCAD | IFCA | 0.00053464 | 0.003021 | 0.911384 | 0.896453 |
| Ames | MCP | PerFL-RSR | -0.00119062 | 1.423e-21 | 0.015254 | 0.012978 |
| Ames | MCP | individual | -0.00581649 | 2.496e-27 | 0.001233 | 0.000975 |
| Ames | MCP | FedAvg | -0.05503091 | 1.691e-08 | 0.535909 | 0.510781 |
| Ames | MCP | Ditto | 0.00292412 | 1.527e-21 | 0.015254 | 0.012978 |
| Ames | MCP | IFCA | 0.00039558 | 0.016048 | 0.911384 | 0.896453 |
| California Housing | SCAD | PerFL-RSR | -0.05783065 | 3.995e-69 | 5.201e-25 | 1.350e-25 |
| California Housing | SCAD | individual | 0.00018891 | 1.000000 | 1.000000 | 1.000000 |
| California Housing | SCAD | FedAvg | -0.27712522 | 7.330e-24 | 0.006193 | 0.004768 |
| California Housing | SCAD | Ditto | 0.00498765 | 2.267e-05 | 1.000000 | 1.000000 |
| California Housing | SCAD | IFCA | -0.00225091 | 0.019682 | 1.000000 | 1.000000 |
| California Housing | MCP | PerFL-RSR | -0.05933622 | 8.986e-67 | 3.493e-23 | 9.490e-24 |
| California Housing | MCP | individual | -0.00001930 | 1.000000 | 1.000000 | 1.000000 |
| California Housing | MCP | FedAvg | -0.27816156 | 3.488e-24 | 0.005953 | 0.004554 |
| California Housing | MCP | Ditto | 0.00373594 | 0.000396 | 1.000000 | 1.000000 |
| California Housing | MCP | IFCA | -0.00350262 | 0.000132 | 1.000000 | 1.000000 |

A negative mean difference favors DPerFL-RSR. Both dependence-sensitive calculations support lower mean MSE for DPerFL-RSR than PerFL-RSR on Ames and California Housing, and than FedAvg on Communities and Crime and California Housing. Comparisons with individual estimation support lower mean MSE on Communities and Crime, ACS, and Ames. The ACS comparison with Ditto favors DPerFL-RSR, whereas the Ames comparison favors Ditto.

Run `realdata_comparisons.R` with `2.real data` as the working directory to recompute the comparisons. The saved output contains all 80 contrasts: 40 for MSE and 40 for AMS, including paired differences, both ratio definitions, unadjusted and Holm-adjusted $p$-values, and pointwise confidence intervals.

## 6. Reconstructing the prepared data

To reconstruct the prepared inputs, run the following scripts from the relevant dataset directory in the displayed order.

| Dataset | Processing script | Client/split script | Graph construction |
| --- | --- | --- | --- |
| Communities and Crime | `county_data_processing.R` | `client_splitting.R` | Constructed in the DPerFL-RSR fitting scripts |
| ACS | `state_data_processing.R` | `client_splitting.R` | `adj_test.R` |
| Ames Housing | `neighborhood_data_processing.R` | `client_splitting.R` | `adj_test.R` |
| California Housing | `county_data_processing.R` | `client_splitting.R` | `adj_test.R` |

The data files needed by these scripts are contained in each experiment's own `data/` directory. Paths within the experiment scripts are relative to that directory's parent. ACS state connections are supplied in `state.csv`; Ames uses the supplied residential coordinates; California includes the county polygons.

## 7. System heterogeneity and asynchronous updates

The `3.asynchronous` experiment compares synchronous DPerFL-RSR with asynchronous DPerFL-RSR under heterogeneous local computation and communication conditions. Both algorithms use the same data, graph, Stage-1 estimates, Stage-2 initialization, and system profile within each repetition. The experiment contains three noise distributions and two penalties, with 100 paired repetitions for each of the six configurations.

### 7.1 Regression model and graph

There are $M=50$ clients, each with $n_m=100$ observations and coefficient dimension $p=15$, including the intercept. The clients belong to two regression groups of 25 clients. Their coefficient vectors are

$$
\beta^{(1)}=(0,3,2,1,0,\ldots,0)^{\mathsf T},\qquad
\beta^{(2)}=(0,-3,-2,-1,0,\ldots,0)^{\mathsf T}.
$$

At each client, the 14 non-intercept covariates are generated from a zero-mean multivariate normal distribution with unit variances and pairwise correlation 0.3. They are centered and scaled separately within that client using sample means and sample standard deviations. The response follows $y_{mi}=x_{mi}^{\mathsf T}\beta_m+\epsilon_{mi}$, with an intercept column of ones. The response is not standardized. The two regression groups use the following errors:

| Noise | Regression group 1 | Regression group 2 |
| --- | --- | --- |
| Student's $t$ | 1.5 degrees of freedom | 3 degrees of freedom |
| Normal | Mean 0, standard deviation 1.414 | Mean 0, standard deviation 1 |
| Cauchy | Location 0, scale 1 | Location 0, scale 1.5 |

The initial graph is a connected degree-6 ring lattice. Each client is connected to the clients at offsets $\pm1$, $\pm2$, and $\pm3$, with indices interpreted cyclically, giving 150 undirected edges. Computation groups are assigned separately from regression groups.

### 7.2 Optimization and asynchronous protocol

The two methods use the following parameters for both SCAD and MCP:

| Parameter | Value |
| --- | ---: |
| Stage-1 iterations $K_1$ | 2,000 |
| Total iteration index $K_2$ | 3,000 |
| Stage-2 updates per client $K_2-K_1$ | 1,000 |
| Huber threshold $\sigma$ | 1 |
| Fusion parameter $\lambda_1$ | 0.3 |
| Sparsity parameter $\lambda_2$ | 0.1 |
| Shape parameters $\iota_1,\iota_2$ | 3, 3 |
| Stage-1 $\rho_1$ and initial Stage-2 $\rho_2$ | 2, 2 |
| Stage-2 growth exponent $a$ and scale $\tau$ | 0.75, 750,000 |
| Asynchronous waiting threshold $W_m$ | 0.05 s |
| Asynchronous disconnection threshold $D_m$ | 2 s |

Stage 2 starts from the Stage-1 coefficient estimates. Each oriented $q_{mm'}$ is initialized with neighbor $m'$'s Stage-1 coefficient, and $\gamma_{mm'}=0$. The initialized neighboring auxiliary value is $-\rho_{2,\mathrm{initial}}\beta_{m',\mathrm{initial}}$, assigned index $K_1$. After updating its coefficient, an asynchronous client sends its auxiliary vector and local iteration index, waits for fresh neighboring inputs up to $W_m$, and then updates $q$, $\gamma$, and $\rho_2$. It uses the largest received neighbor index, reusing the stored input when a newer one is unavailable. The initialized index-$K_1$ value is available before the first iterative message arrives.

Silence is measured from the Stage-2 start or the last accepted newer iterative message. If it exceeds $D_m$, the client sends a disconnection notice and permanently removes that neighbor; receiving such a notice also closes the connection. Before the next coefficient update, removed neighbors leave the fusion terms. If the positive remaining degree $d_{\mathrm{new}}$ requires a larger $\rho_2$ to satisfy Assumption 2, it is multiplied by $d_{\mathrm{old}}/d_{\mathrm{new}}$. Subsequent scheduled penalty values retain any degree correction. A client with no remaining neighbors ends Stage 2. At normal completion, a client sends its last auxiliary vector to help updating neighbors finish. A recipient retains an accepted final input in its fusion terms and stops sending messages to that neighbor, waiting for its updates, and checking its silence.

The synchronous method uses a common iteration barrier and waits for the required current-iteration messages. Both methods use the same transport model with finite message delays. If an updating neighbor remains silent beyond the disconnection threshold, the asynchronous client closes that connection for the rest of the run.

### 7.3 Local computation and communication

The clients have fixed per-update computation costs within each repetition. The following costs are drawn independently after randomly assigning 30 fast, 10 medium, and 10 slow clients:

| Computation group | Clients | Unnormalized update cost $a_m$ |
| --- | ---: | --- |
| Fast | 30 | $0.5\,U(1,2)$ |
| Medium | 10 | $U(3,5)$ |
| Slow | 10 | $2\,U(5,8)$ |

The simulated update time is $C_m=0.002\,a_m/(M^{-1}\sum_{u=1}^{M}a_u)$ seconds, so the mean local update cost is 2 ms. Coefficient computation and auxiliary-message construction use 60% of this cost; the subsequent $q$, $\gamma$, and $\rho_2$ updates use 40%.

The 150 undirected edges are assigned the following communication conditions, shared by the two directions:

| Edge class | Edges | Initial latency | Bandwidth | Per-message jitter |
| --- | ---: | ---: | ---: | --- |
| Fast | 75 | 0.5 ms | 100 Mbps | 0 |
| Ordinary slow | 72 | 30 ms | 2 Mbps | $U(0,15)$ ms |
| Initially congested | 3 | 1.2 s | 2 Mbps | $U(0,0.1)$ s |

For the three initially congested edges, latency and the jitter upper bound recover linearly between 150 and 240 simulated seconds. Specifically, let $r(t)=\min\{1,\max\{0,(t-150)/90\}\}$. Their latency is $1.2+(0.03-1.2)r(t)$ seconds and jitter upper bound is $0.1+(0.015-0.1)r(t)$ seconds, evaluated at message send time $t$. Bandwidth remains 2 Mbps. Thereafter, these edges have the ordinary slow-edge parameters.

Each message has a modeled payload of $8p+16=136$ bytes. Its nominal transmission delay is latency plus payload transmission time plus jitter, with the bandwidth measured in bits per second. Jitter draws use the seeded R generator and a fixed table indexed by directed edge, local update index, and message type. Both methods use the same table within a repetition.

Fifteen additional edges have finite high-delay windows, with start times drawn from $U(0.2,0.4)$ seconds and durations from $U(12,16)$ seconds. These edges do not overlap the three initially congested edges. Each client is incident to at most two window edges, and removing all 15 window edges preserves connectivity. When a message's nominal arrival time lies in its edge's window, its arrival is delayed by that window's full duration. This rule applies to iterative, final, and disconnection messages. Window edges can otherwise belong to either of the first two edge classes above.

### 7.4 Repetitions and random seeds

Every repetition generates new covariates, responses, computation costs, edge assignments, communication windows, and message jitter. The regression-group assignment is fixed with seed 1. Repetition $r\in\{1,\ldots,100\}$ uses the seeds below, with RNG settings `Mersenne-Twister`, `Inversion`, and `Rejection`:

| Random component | Seed |
| --- | --- |
| Student's $t$ data | $202610250+r$ |
| Normal data | $202710250+r$ |
| Cauchy data | $203610250+r$ |
| Computation-group assignment | $202810250+r$ |
| Computation costs | $202910250+r$ |
| Edge ordering | $203010250+r$ |
| Message jitter | $203110250+r$ |
| Base seed for the order of the two methods | $203210250+r$ |
| High-delay-window edges | $203310250+r$ |
| Window start times | $203410250+r$ |
| Window durations | $203510250+r$ |

Both penalties use the same data and system-profile seeds. To determine which method runs first, add 100 for SCAD or 300 for MCP to the base seed, then add 0, 400, or 800 for Student's $t$, normal, or Cauchy noise, respectively. Each noise/penalty file contains the synchronous and asynchronous runs from all 100 paired repetitions, giving 600 paired comparisons and 1,200 algorithm runs overall. The full seed table and system profiles are saved with the results.

### 7.5 AD curves and running time

AD is the equal-client mean coefficient error, $M^{-1}\sum_m\|\widehat\beta_m-\beta_m\|_2$. In each repetition, the curve at local-update index $k$ uses each client's coefficient after its own $k$-th update. The associated time is the latest completion time of that update among all clients. AD and completion time are then averaged separately over 100 repetitions, for $k=1,\ldots,1000$. The saved `matched_trace` contains these per-repetition records. The separate `trace` contains the coefficient error at simulated time points.

The horizontal axis reports simulated Stage-2 time measured from common initialization completion. Stage-1 computation and initialization communication are excluded. Actual R execution times are saved separately in `summary` and the workbook. For visual comparison, a completed curve is extended horizontally at its terminal AD to the common figure endpoint. At each local update count, AD averages the client errors at their respective completion states, and the associated time is the latest client completion time. The plotted pairs are then averaged over repetitions.

![AD under system heterogeneity](assets/asynchronous_AD_time.png)

The figure uses a 2-by-3 arrangement, with SCAD and MCP as rows and Student's $t$, normal, and Cauchy noise as columns. Red solid and gray dashed lines represent asynchronous and synchronous updates, respectively. Both axes are linear.

| Noise | Penalty | Synchronous final AD, mean (SD) | Asynchronous final AD, mean (SD) |
| --- | --- | ---: | ---: |
| Student's $t$ | SCAD | 0.0942 (0.0290) | 0.1014 (0.0320) |
| Student's $t$ | MCP | 0.0762 (0.0178) | 0.0835 (0.0216) |
| Normal | SCAD | 0.0874 (0.0288) | 0.0945 (0.0282) |
| Normal | MCP | 0.0730 (0.0159) | 0.0803 (0.0167) |
| Cauchy | SCAD | 0.2185 (0.0951) | 0.2227 (0.0874) |
| Cauchy | MCP | 0.1539 (0.0528) | 0.1614 (0.0517) |

Across the six configurations, mean simulated completion time for the full Stage-2 budget is 273.19 s for synchronous updates and 47.38 s for asynchronous updates. On the mean curves, the earliest time after which AD stays within 0.02 of its terminal mean is 207.5--222.8 s synchronously and 8.5--10.4 s asynchronously. These two timing summaries measure budget completion and stabilization, respectively. The asynchronous method reaches stable AD earlier with some loss of estimation accuracy in the evaluated heterogeneous environment.

### 7.6 Code, saved outputs, and reproduction

| File | Purpose |
| --- | --- |
| `DPerFL-RSR_SCAD.R`, `DPerFL-RSR_MCP.R` | Run the three noise configurations with the selected penalty; 100 paired repetitions with 16 workers |
| `functions.R` | Generate data and system profiles, implement the two stages and event simulator, and validate saved results |
| `extract_results.R` | Read all six Rdata files and regenerate `AD_time.xlsx` |
| `plot.R` | Read `AD_time.xlsx` and regenerate `AD_time.png` and `AD_time.pdf` |
| `notes.txt` | Execution instructions and configuration notes |
| `results/{t,normal,cauchy}_{SCAD,MCP}.Rdata` | Six configuration files, each containing 100 runs of each method |

Set the working directory to `final version/3.asynchronous`. To regenerate the workbook and figure from the saved results, run:

```r
source('extract_results.R')
extract_results()
source('plot.R')
```

Alternatively, execute `Rscript extract_results.R` followed by `Rscript plot.R` from that directory. Reading and plotting the supplied results do not require a new optimization run.

To fit the experiments, run `Rscript DPerFL-RSR_SCAD.R` and `Rscript DPerFL-RSR_MCP.R` successively. Existing compatible result files are validated and reused. For a new fit of all repetitions, use a copy of the experiment directory with an empty `results/` directory. Keep the supplied original results for comparison.

Each Rdata file contains one object, `result`, with `config`, `seeds`, `stage1`, `profiles`, `signatures`, `runs`, `summary`, and `execution`. For example:

```r
saved <- new.env()
load('results/t_SCAD.Rdata', envir = saved)
saved$result$config
saved$result$seeds
saved$result$summary
fit <- saved$result$runs$asynchronous[[1]]$fit
fit$beta           # final p-by-M coefficient matrix
fit$matched_trace  # AD and latest completion time at each local-update index
fit$trace          # AD over simulated time
```

`stage1` retains the shared initialization, and `profiles` retains per-repetition computation and communication conditions. Run records also retain client completion information and communication diagnostics. Saved neighbor arrays use the initial graph ordering; entries whose `connection_state` is not 3 identify the retained neighbors. Isolated termination retains the latest completed local coefficients. Matched-count summaries use only counts reached by every client in every repetition. `AD_time.xlsx` contains six configuration sheets, `Summary`, and `Runs`. Configuration sheets store `local_k`, `time_sync`, `AD_sync`, `AD_sd_sync`, `time_async`, `AD_async`, `AD_sd_async`, and `n`. `Summary` reports terminal AD and timing means and standard deviations; `Runs` stores the 1,200 individual records. In these sheets, `simulated_*` fields refer to simulated Stage-2 time and `actual_*` fields refer to program execution time.
