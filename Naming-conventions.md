All datasets (or "runs" of the forecasting models, as they are more commonly known within VIEWS) that are made available via the VIEWS API follow the naming convention `{model name}{model version}_{date}_{try sequence}`, where:

  - `model name` is a a short label for the prediction model at hand, e.g. the *fatalities* model that is currently in production. To learn more about current and deprecated VIEWS models, please visit https://viewsforecasting.org/methodology.

  - `model version` is a numeric identifier that specifies the concerned version of the aforementioned model, e.g. `001` (from 2022 onwards). Changes to the model(s) in production (such as new ensembling techniques or updates to model compositions) are implemented in batches and documented in the [model changelog](https://github.com/prio-data/viewsforecasting/blob/main/CHANGELOG.md). Each batch of changes prompts a new model version, upon which the corresponding numeric identifier is incremented by 1.

  - `date` specifies the calendar year (`YYYY`) and month (`MM`) of the last data that informs a given set of predictions, or – in the case of predictor/feature datasets – the end date of the period that the given dataset covers. `2022_07` would thus either refer to a set of predictions that are informed by data up to and including July 2022, or a dataset with predictor/feature data up to and including the month of July 2022. 
    - For pre-2022 data releases, `date` instead refers to the release date of the given dataset. 

  - `try sequence` indicates whether the aforementioned production run required any bug fixes prior to successful completion. If the production run was completed on the first attempt, the try counter is given the default value of `t01` (or simply `01` for pre-2022 data releases). For each additional attempt, the counter is incremented by 1. Errors and resolutions are documented in the model changelog.
