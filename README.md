# Danish Energy Data Pipeline

A Python notebook collects Danish energy declarations, engineers time and production features, and tests whether production is associated with reported source mix. It illustrates the path from an API to a statistical result.

## Data and results

The notebook paginates the public [Energi Data Service DeclarationProduction endpoint](https://www.energidataservice.dk/tso-electricity/DeclarationProduction), cleans numeric fields, and derives calendar and high-output features. It also reads a publicly documented supplementary table from [Energy in Denmark](https://en.wikipedia.org/wiki/Energy_in_Denmark) for context. The archived results use **500 observations** in the reported OLS fits. One specification reported **R² = 0.004**, underscoring how little variation those model terms explained in that sample. Logistic regression explores high production rather than predicting electricity prices. Inferences are associational and omit factors such as weather.

I developed the collection, feature engineering and exploratory models as part of my Social Data Science coursework. The notebook captures the implementation. Preserved metrics are historical; live endpoint results may change.

## Reproduce the workflow

Use Python 3.10+ and install `jupyter requests pandas numpy beautifulsoup4 lxml matplotlib seaborn statsmodels`. Open `Data-Science-Analysis.ipynb` and run in order with network access. The expected outputs are paged data loads, dataset summaries, plots and regression tables. The API and supplementary page may change their schema or availability. Datasets and third-party data extracts are not mirrored here. Consult each source for its terms before redistributing data. The live notebook was not rerun for this release.
