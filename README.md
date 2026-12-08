# LSTM_NIFTY — LSTM on 1-minute NIFTY (notebook, 2020)

Early experiment: windowed LSTM (TensorFlow `tf.data`) forecasting
1-minute NIFTY closes from a January-2020 intraday file downloaded in
notebook cell 1 (2021-era mirror URL, likely dead — use Kaggle's
*Intraday 1 Min Data* if re-running).

## Honest status

Learning artifact, superseded by
[NIFTY-ARIMA](https://github.com/apoorvsingh090/NIFTY-ARIMA), which does
the same job properly: single train/test split for all models, walk-forward
evaluation, persistence-baseline benchmarking, tick snapping, and tests.
**Nothing here is financial advice** — intraday index forecasting at
1-minute horizons is dominated by the random-walk baseline.

MIT licensed (notebook code; market data under its source terms).
