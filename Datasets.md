All datasets in the VIEWS API are labeled in accordance with the VIEWS dataset naming convention, which in turn references the model(s) from which a given set of predictions were generated. A brief overview of both the naming convention and the models used to generate the datasets in the API can be found below.

For more information about the models currently in use, please visit our [website](https://viewsforecasting.org) and consult the [model changelog](https://github.com/prio-data/viewsforecasting/blob/main/CHANGELOG.md).

# Available datasets

## Conflict prediction datasets

| Dataset                        | Model name       | Model version   | Last input data   | Forecasting window   | Release date   | Metadata   |
| ------------------------------ | -----------------| --------------- | ----------------- | -------------------- | -------------- | -------------- |
| fatalities002_2023_09_t01      | fatalities       |  002            | 2023-09           | 2023-10 - 2026-09    | 2023-11-02     | |
| fatalities002_2023_08_t01      | fatalities       |  002            | 2023-08           | 2023-09 - 2026-08    | 2023-10-03     | |
| fatalities002_2023_07_t01      | fatalities       |  002            | 2023-07           | 2023-08 - 2026-07    | 2023-08-30     | |
| fatalities002_2023_06_t01      | fatalities       |  002            | 2023-06           | 2023-07 - 2026-06    | 2023-07-30     | |
| fatalities002_2023_05_t01      | fatalities       |  002            | 2023-05           | 2023-06 - 2026-05    | 2023-07-09     | |
| fatalities002_2023_04_t01      | fatalities       |  002            | 2023-04           | 2023-05 - 2026-04    | 2023-06-09     | |
| fatalities001_2023_03_t01      | fatalities       |  001            | 2023-03           | 2023-04 - 2026-03    | 2023-04-27     | |
| fatalities001_2023_02_t01      | fatalities       |  001            | 2023-02           | 2023-03 - 2026-02    | 2023-04-06     | |
| fatalities001_2023_01_t01      | fatalities       |  001            | 2023-01           | 2023-02 - 2026-01    | 2023-04-06     | |      
| fatalities001_2023_00_t01      | fatalities       |  001            | 2022-12           | 2023-01 - 2025-12    | 2023-01-27     | |
| fatalities001_2022_11_t01      | fatalities       |  001            | 2022-11           | 2022-12 – 2025-11    | 2022-12-22     | |
| fatalities001_2022_10_t01      | fatalities       |  001            | 2022-10           | 2022-11 – 2025-10    | 2022-11-24     | |
| fatalities001_2022_09_t01      | fatalities       |  001            | 2022-09           | 2022-10 – 2025-09    | 2022-10-31     | |
| fatalities001_2022_08_t01      | fatalities       |  001            | 2022-08           | 2022-09 – 2025-08    | 2022-10-10     | |
| fatalities001_2022_07_t01      | fatalities       |  001            | 2022-07           | 2022-08 – 2025-07    | 2022-08-29     | |
| fatalities001_2022_06_t01      | fatalities       |  001            | 2022-06           | 2022-07 – 2025-06    | 2022-07-20     | |
| fatalities001_2022_05_t01      | fatalities       |  001            | 2022-05           | 2022-06 – 2025-05    | 2022-07-18     | |
| fatalities001_2022_04_t01      | fatalities       |  001            | 2022-04           | 2022-05 – 2025-04    | 2022-07-18     | |
| fatalities001_2022_03_t01      | fatalities       |  001            | 2022-03           | 2022-04 – 2025-03    | 2022-07-18     | |
| fatalities001_2022_02_t01      | fatalities       |  001            | 2022-02           | 2022-03 – 2025-02    | 2022-07-18     | |
| fatalities001_2022_01_t01      | fatalities       |  001            | 2022-01           | 2022-02 – 2025-01    | 2022-07-18     | |
| fatalities001_2022_00_t01      | fatalities       |  001            | 2021-12           | 2022-01 - 2024-12    | 2023-04-27     | |
| r_2021_12_01                   | ViEWS            |  2              | 2021-10           | 2021-11 – 2024-10    | 2021-12        | |
| r_2021_11_01                   | ViEWS            |  2              | 2021-09           | 2021-10 – 2024-08    | 2021-11        | |
| r_2021_10_01                   | ViEWS            |  2              | 2021-08           | 2021-09 – 2024-08    | 2021-10        | |
| r_2021_09_01                   | ViEWS            |  2              | 2021-07           | 2021-08 – 2024-07    | 2021-09        | |
| r_2021_08_01                   | ViEWS            |  2              | 2021-06           | 2021-07 – 2024-06    | 2021-08        | |
| r_2021_07_01                   | ViEWS            |  2              | 2021-05           | 2021-06 – 2024-05    | 2021-07        | |
| r_2021_06_01                   | ViEWS            |  2              | 2021-04           | 2021-05 – 2024-04    | 2021-06        | |
| r_2021_05_01                   | ViEWS            |  2              | 2021-03           | 2021-04 – 2024-03    | 2021-05        | |
| r_2021_04_01                   | ViEWS            |  2              | 2021-02           | 2021-03 – 2024-02    | 2021-04        | |
| r_2021_03_01                   | ViEWS            |  2              | 2022-01           | 2021-02 – 2024-01    | 2021-03        | |
| r_2021_02_01                   | ViEWS            |  2              | 2020-12           | 2021-01 – 2023-12    | 2021-02        | |
| r_2021_01_01                   | ViEWS            |  2              | 2020-11           | 2020-12 – 2023-11    | 2021-01        | |
| escwa_2021_12_01               | ViEWS-ESCWA      |  NA             | 2021-10           | 2021-11 – 2024-10    | 2021-12        | |
| escwa_2021_11_01               | ViEWS-ESCWA      |  NA             | 2021-09           | 2021-10 – 2024-09    | 2021-11        | |
| escwa_2021_10_01               | ViEWS-ESCWA      |  NA             | 2021-08           | 2021-09 – 2024-08    | 2021-10        | |
| escwa_2021_09_01               | ViEWS-ESCWA      |  NA             | 2021-07           | 2021-08 – 2024-07    | 2021-09        | |
| escwa_2021_08_01               | ViEWS-ESCWA      |  NA             | 2021-06           | 2021-07 – 2024-06    | 2021-08        | |
| escwa_2021_07_01               | ViEWS-ESCWA      |  NA             | 2021-05           | 2021-06 – 2024-05    | 2021-07        | |
| escwa_2021_06_01               | ViEWS-ESCWA      |  NA             | 2021-04           | 2021-05 – 2024-04    | 2021-06        | |
| escwa_2021_05_01               | ViEWS-ESCWA      |  NA             | 2021-03           | 2021-04 – 2024-03    | 2021-05        | |
| escwa_2021_04_01               | ViEWS-ESCWA      |  NA             | 2021-02           | 2021-03 – 2024-02    | 2021-04        | |
| escwa_2021_03_01               | ViEWS-ESCWA      |  NA             | 2022-01           | 2021-02 – 2024-01    | 2021-03        | |
| escwa_2021_02_01               | ViEWS-ESCWA      |  NA             | 2020-12           | 2021-01 – 2023-12    | 2021-02        | |
| escwa_data_2021_10_01      | ViEWS-ESCWA (development)*     |  NA              | 2021-08           | 2021-09 – 2024-08    | 2021-10       | |
| f_2021_06_01               | ViEWS-ESCWA (development)*     |  NA              | 2021-04           | 2021-05 – 2024-04    | 2021-06       | |
| d_2021_02_01               | ViEWS-ESCWA (development)*     |  NA              | 2020-12           | 2021-01 – 2023-12    | 2021-02       | |

\* Datasets marked with "(development)" in the model list above were generated over the course of model and/or API development, published for testing and/or record-keeping purposes only. Please do not use or cite these datasets.

## Input data/predictor datasets

| Dataset                              | Related model     | Related model version  | Start date  | End date | Update schedule | Released | Metadata |
| ----------------------------------   | ----------------- | ---------------------- | ----------- | -------- | -------------- | ------- |  -------- |
| predictors_fatalities002_0000_00     | fatalities        | 002                    | 1990-01     | Rolling  | Monthly        | 2023-09 |[Codebook](https://api.viewsforecasting.org/predictors_fatalities002_0000_00/codebook) |
| escwa_features_2021_05_01 *          | ViEWS-ESCWA       | NA                     | 1990-01     | 2021-03  | Static         | 2021-05 | [Codebook](https://api.viewsforecasting.org/escwa_features_2021_05_01/codebook) |

\* The label for this dataset deviates from the standard naming convention since it was released before the current naming convention was put into practise. This dataset contains input data on a selection of the predictors that informed the ViEWS-ESCWA model. In this case, `2021_05` refers to the release date of the dataset. `01` is a default addition required by the API architecture – it holds no meaning for this specific dataset. 

# Naming conventions

## Convention for prediction datasets

All prediction datasets (or "runs" of the forecasting models, as they are more commonly known within VIEWS) in the VIEWS API are labelled as follows:

`{model name}{model version}_{date}_{try sequence}`, where:

  - `model name` is a a short label for the prediction model at hand, e.g. the *fatalities* model that is currently in production. To learn more about current and deprecated VIEWS models, please visit https://viewsforecasting.org/methodology.

  - `model version` is a numeric identifier that specifies the concerned version of the aforementioned model, e.g. `001` (from 2022 onwards). Changes to the model(s) in production (such as new ensembling techniques or updates to model compositions) are implemented in batches and documented in the [model changelog](https://github.com/prio-data/viewsforecasting/blob/main/CHANGELOG.md). Each batch of changes prompts a new model version, upon which the corresponding numeric identifier is incremented by 1.

  - `date` specifies the calendar year (`YYYY`) and month (`MM`) of the last data that informs a given set of predictions, or – in the case of predictor/feature datasets – the end date of the period that the given dataset covers. `2022_07` would thus either refer to a set of predictions that are informed by data up to and including July 2022, or a dataset with predictor/feature data up to and including the month of July 2022. 
    - For pre-2022 data releases, `date` instead refers to the release date of the given dataset. 

  - `try sequence` indicates whether the aforementioned production run required any bug fixes prior to successful completion. If the production run was completed on the first attempt, the try counter is given the default value of `t01` (or simply `01` for pre-2022 data releases). For each additional attempt, the counter is incremented by 1. Errors and resolutions are documented in the model changelog.

## Convention for input data/predictor datasets

### Input data for the *current* prediction model (updated monthly)

Datasets that contain data on selected input variables, or "predictors", informing the *current* prediction model are labelled as follows:

`predictors_{model name}{model version}_0000_00_00`, where:

  - `model name` is a a short label for the prediction model at hand, e.g. the *fatalities* model that is currently in production. To learn more about current and deprecated VIEWS models, please visit https://viewsforecasting.org/methodology.

  - `model version` is a numeric identifier that specifies the concerned version of the aforementioned model, e.g. `001` (from 2022 onwards). Changes to the model(s) in production (such as new ensembling techniques or updates to model compositions) are implemented in batches and documented in the [model changelog](https://github.com/prio-data/viewsforecasting/blob/main/CHANGELOG.md). Each batch of changes prompts a new model version, upon which the corresponding numeric identifier is incremented by 1.

  - `0000_00_00` is an indication that the dataset is being updated on a monthly basis. 

### Input data for **older versions** of a given prediction model (static)

When we transition to a new version of our forecasting model, we often make changes to the list of input data variables/predictors that inform the model. 

To avoid confusion on this matter, we separate the input datasets in our API by the models that they inform, and only keep the input datasets updated while the models in questions are in use. When a given model is no longer in use, we stop updating its input dataset and change the name thereof to signal that the dataset has turned static. 

In practise, we replace `0000_00_00` in the dataset name with `{end date}_00`. 

Input datasets that are not longer updated are thus named as follows:

`predictors_{model name}{model version}_{end date}_00`, where:

  - `model name` is a a short label for the prediction model at hand, e.g. the *fatalities* model that is currently in production. To learn more about current and deprecated VIEWS models, please visit https://viewsforecasting.org/methodology.

  - `model version` is a numeric identifier that specifies the concerned version of the aforementioned model, e.g. `001` (from 2022 onwards). See the [model changelog](https://github.com/prio-data/viewsforecasting/blob/main/CHANGELOG.md) for more information on each version.

  - `end date` specifies the last calendar year (`YYYY`) and month (`MM`) that the dataset covers, e.g. `2022_07` for a dataset that runs up until and including July 2022. 


# VIEWS model library

This section provides a brief overview of the prediction models that generated the datasets available via the VIEWS API. For more information about each model, please consult the methodology pages on the [VIEWS website](https://viewsforecasting.org).  

Data infrastructure | Model          | Model version          | Description                             | Outcome          | Levels of analysis (LOA) | Temporal resolution | Temporal scope   | Spatial scope  | Source code   | Further reading   |
| ----------------- | -------------- | -------------- | ----------------------------------------| ---------------- | ----------------------- | ------------------- | ---------------- | -------------- | --------------------- | --------------------- |
| VIEWS3 | fatalities | 002  | The second iteration of the _fatalities_ model | Continuous (number of fatalities per LOA) and dichotomous (probability of at least 25 BRDs per *cm*, and at least 1 BRD per *pgm*) | Country-month (*cm*) and PRIO-GRID-month (*pgm*) | Monthly | 1-36 months ahead | Global at *cm* level; Africa and Middle East at *pgm* level | [viewsforecasting](https://github.com/prio-data/viewsforecasting) | [Hegre et al. 2022](http://urn.kb.se/resolve?urn=urn:nbn:se:uu:diva-476476) |
| VIEWS3 | fatalities | 001  | Developed in collaboration with UK FCDO | Continuous (number of fatalities per LOA) and dichotomous (probability of at least 25 BRDs per *cm*, and at least 1 BRD per *pgm*) | Country-month (*cm*) and PRIO-GRID-month (*pgm*) | Monthly | 1-36 months ahead | Global at *cm* level, Africa and Middle East at *pgm* level | [viewsforecasting](https://github.com/prio-data/viewsforecasting) | [Hegre et al. 2022](http://urn.kb.se/resolve?urn=urn:nbn:se:uu:diva-476476) |
| VIEWS2 | ViEWS | 2  | Developed with funding from ERC | Dichotomous (probability of at least 25 BRDs per *cm*, and at least 1 BRD per *pgm*) | Country-month (*cm*) and PRIO-GRID-month (*pgm*) | Monthly | 1-36 months ahead | Global at *cm* level, Africa and Middle East at *pgm* level | [OpenViEWS2](https://github.com/UppsalaConflictDataProgram/OpenViEWS2) | [Hegre et al. 2021](https://doi.org/10.1177/0022343320962157) |
| VIEWS1 | ViEWS | 1  | Developed with funding from ERC | Dichotomous (probability of at least 25 BRDs per *cm*, and at least 1 BRD per *pgm*) | Country-month (*cm*) and PRIO-GRID-month (*pgm*) | Monthly | 1-36 months ahead | Africa and Middle East | [OpenViEWS](https://github.com/UppsalaConflictDataProgram/OpenViEWS) | [Hegre et al. 2019](https://journals.sagepub.com/doi/10.1177/0022343319823860) |
| VIEWS2 | ViEWS-ESCWA  | N/A | Developed with funding from UN ESCWA | Dichotomous (probability of at least 25 BRDs per *cm*, and at least 1 BRD per *pgm*) | Country-month (*cm*) and PRIO-GRID-month (*pgm*) | Monthly | 1-36 months ahead | Global at *cm* level, Africa and Middle East at *pgm* level | NA (private) | Forthcoming |

