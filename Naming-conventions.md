All datasets (or "runs" as they are more commonly known within VIEWS) that are made available via the VIEWS API follow the naming convention 
`{model name}{model version}_{production run}_{try sequence}`, where:

  - `model name` is a a short label for the prediction model at hand, e.g. the **fatalities** model that is currently in production. To learn more about current and deprecated VIEWS models, please visit https://viewsforecasting.org/methodology.

  - `model version` is a numeric identifier that specifies the concerned version of the aforementioned model, e.g. `001` (from 2022 onwards). Changes to the model(s) in production (such as new ensembling techniques or updates to model compositions) are implemented in batches and documented in the [model changelog](https://github.com/prio-data/viewsforecasting/blob/main/CHANGELOG.md). Each batch of changes prompts a new model version, upon which the corresponding numeric identifier is incremented by 1.

  - `production run` specifies the data release from the aforementioned model and model version. From 2022 onwards, all production runs in ViEWS are named by means of the calendar year (`YYYY`) and calendar month (`MM`) of the last data that informs a given run, e.g. `2022_07`. Prior to 2022, the production runs were named in accordance with the year and month of the data release at hand.

  - `try sequence` indicates whether the aforementioned production run required any bug fixes prior to successful completion. If the production run was completed on the first attempt, the try counter is given the default value of `t01` (`01` prior to 2022). For each additional attempt, the counter is incremented by 1. Errors and resolutions are documented in the model changelog.
