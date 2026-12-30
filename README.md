# Melbourne housing price prediction

**Can a model using only property and location details outperform a local sales benchmark?** On 2,639 held-out sales in July–September 2017, boosted trees reduced mean absolute error by **38.3%** compared with median prices for similar homes. High-value estimates still warrant manual review.

[Open the executed notebook](Melbourne%20Housing%20Prediction.ipynb) · [Inspect the 13,580 source records](melb_data.csv)

## What I learned from the mistakes

**Should I require floor area and construction year before showing an estimate?** That would exclude almost half of the development sample. In forward validation, using those fields lowers average absolute error by A$15,468 where both are available. Where at least one is missing, the richer model performs A$6,332 worse. I would keep the inputs optional and test an alternative for incomplete records.

**Would a single uncertainty range help?** The fixed range covers 86.7% of test sales overall, but only 38.7% of properties estimated above A$2 million. Scaling the range with the estimate raises coverage in that band to 73.4%. The resulting ranges are wide enough to justify specialist review.

**Which homes would I review first?** I simulated a daily budget of one review per ten homes, rounded down. Prioritising the highest estimates flags 83 of 172 large misses. A random queue would flag about 17 on average. No units entered the priority queue despite six large unit errors. I would reserve review slots for a random audit. The simulation measures detection, not how much a human would improve the estimate.

![Coverage by price band and large errors caught under two simulated review policies](decision.png)

For this exercise I defined a large miss using the 90th percentile of historical validation errors, A$389,598. The notebook also checks sales eligibility, compares two-room homes within suburbs, tests performance by sale date and measures feature reliance.

## How the estimate behaves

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

Open the notebook from the same directory as the CSV, restart the kernel and run all cells. After package installation no network connection is needed. The first cell checks the exact file bytes. Keep the original line endings when moving the CSV. The charts above are copies of the executed notebook outputs.

## Data credits

[Melbourne Housing Snapshot, version 5](https://www.kaggle.com/datasets/dansbecker/melbourne-housing-snapshot/versions/5) by Dan Becker derives from [Tony Pino's Melbourne Housing Market](https://www.kaggle.com/datasets/anthonypino/melbourne-housing-market) and Domain auction results. The snapshot is listed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The included source CSV is unchanged from the downloaded archive. Its SHA-256 digest is `3e449c3e95088da8a3a6b10331a5703f2c951d0740f317f97ed9baf0db1fd9f8`. The analysis filters sales, derives property attributes and presents aggregated results and transformed plots under the same terms.

This rebuild uses a fixed public snapshot of 13,580 records in place of the earlier exploratory notebook's local CSV. The versions have different row counts.
