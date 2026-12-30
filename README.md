# Melbourne housing price prediction

**Can a model using only property and location details outperform a local sales benchmark?** On 2,639 held-out sales in July–September 2017, boosted trees reduced mean absolute error by **38.3%** compared with median prices for similar homes. High-value estimates still warrant manual review.

[Open the executed notebook](Melbourne%20Housing%20Prediction.ipynb)

![Actual and estimated prices, with the increase in error when groups of features are shuffled](performance.png)

## Evaluation

The analysis retains 10,782 distinct suburb–address combinations after excluding passed-in properties, vendor bids and repeat sales. Three expanding time windows use the first 8,143 transactions to select the model. Each fold learns its own encodings and imputations. No exact address, selling method or closing date is a model input.

| Approach | Mean validation MAE | Final quarter MAE | Final quarter R² |
| --- | ---: | ---: | ---: |
| Overall median | A$435,998 | — | — |
| Suburb and dwelling type median with fallbacks | A$268,716 | A$220,859 | 0.598 |
| Ridge regression on log price | A$206,428 | — | — |
| Histogram gradient boosting on log price | A$174,754 | A$136,291 | 0.828 |

Only the validation winner and the local comparables benchmark were evaluated on the final quarter. The winning model's median absolute percentage error was 9.77%. Predictions above A$2 million missed by A$480,284 on average in absolute terms across 124 sales. The notebook examines errors by price band, property type and suburb coverage, then measures model reliance by shuffling feature families together.

The data cover recorded, priced sales in a historical market. Predictions are conditional on a sale taking place and are unsuitable for current property valuation.

## Reproduce

Use Python 3.10 in a fresh environment. From the project directory, run

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open the notebook, restart the kernel and run all cells. The first cell downloads the Kaggle archive in memory unless a local `melb_data.csv` exists. If Kaggle requires sign-in, download version 5 manually and place the extracted CSV beside the notebook. The notebook checks the CSV's SHA-256 digest. The rendered figure in this README is a snapshot of the last output.

## Data credits

[Melbourne Housing Snapshot, version 5](https://www.kaggle.com/datasets/dansbecker/melbourne-housing-snapshot/versions/5) by Dan Becker derives from [Tony Pino's Melbourne Housing Market](https://www.kaggle.com/datasets/anthonypino/melbourne-housing-market) and Domain auction results. The snapshot is listed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The source CSV is downloaded separately. The analysis filters sales, derives property attributes and presents aggregated results and transformed plots under the same terms.

This rebuild uses a fixed public snapshot of 13,580 records in place of the earlier exploratory notebook's local CSV. The versions have different row counts.
