# Forecasting Prices Linked to Commodities

Can past prices anticipate the next 48 trading days? This project compares **Random Forest, XGBoost and a GRU neural network** on eight financial series, using data from the [MITSUI&CO. Commodity Prediction Challenge](https://www.kaggle.com/competitions/mitsui-commodity-prediction-challenge) on Kaggle. An interactive dashboard shows the data and the forecasts.

## Results

Each model was tested on eight series over eight periods of 48 days, 64 cases in total. The baseline repeats the last known price.

| Model | Error relative to the baseline | Cases won (of 64) |
|---|---|---|
| Random Forest | 1.03 | 25 |
| XGBoost | 1.10 | 23 |
| GRU | 1.17 | 16 |

A value below 1 would mean that the model beats the baseline.

- **Random Forest has the lowest average error**, by a small margin.
- **No model beats the baseline on average.** This is consistent with the efficient market hypothesis: past prices alone say little about future ones.
- **The most complex model is not the best one.** The GRU has the highest average error.

![Error of each model relative to the baseline, by series](images/model_comparison.png)

## Data

The project uses 1,894 trading days of adjusted closing prices. Each category is represented by one US-listed stock or fund.

| Rates | Financials | Energy | Emerging credit | Asia equity | Gold | Credit | Materials |
|---|---|---|---|---|---|---|---|
| IEF | MS | MPC | EMB | EWJ | GLD | JNK | XLB |

## Method

1. **Models.** Each series is modelled separately, using only its own past prices. The GRU is written in PyTorch.
2. **Validation.** Data are always split in time order. The most recent 15% before the test is used for validation, and each model is then trained again on all the data before the test.
3. **Forecast.** The 48 days are forecast one at a time, and each forecast becomes an input for the next.
4. **Comparison.** The error is the RMSE, divided by the RMSE of the baseline and averaged over the 64 cases.

## Dashboard

Built with Dash and Plotly. It has one tab to explore the series and one for each model. The interface is in Spanish.

![GRU tab of the dashboard, showing gold](images/dashboard.png)

## How to run

```bash
git clone https://github.com/PabloSHerrera/Kaggle-Exploratory-Data-Analysis.git
cd Kaggle-Exploratory-Data-Analysis
pip install -r requirements.txt
jupyter notebook ProyectoFinal.ipynb
```

Run all the cells. The full comparison takes about 25 minutes on a two-core machine. The dashboard then opens at `http://127.0.0.1:8060`.

## Files

| File | Content |
|---|---|
| `ProyectoFinal.ipynb` | Main notebook: data preparation, exploration, models, comparison and dashboard |
| `docs/` | Report and slides, in [English](docs/Final_Report_EN.pdf) ([slides](docs/Presentation_EN.pdf)) and [Spanish](docs/Informe_Final_ES.pdf) ([slides](docs/Presentacion_ES.pdf)) |
| `proyecto2DS.ipynb` | Exploratory analysis of the full dataset |
| `Modelados.ipynb` | First modelling experiments |
| `train.csv`, `train_labels.csv`, `target_pairs.csv` | Challenge data |

The notebooks are written in Spanish.

## Authors

Original project for the Data Science course (CC3084) at Universidad del Valle de Guatemala, 2025: Michelle Mejía, Silvia Illescas, Pablo Herrera and Emilio Reyes.

Pablo Herrera built the GRU model and the dashboard, and maintains the current version (December 2026).
