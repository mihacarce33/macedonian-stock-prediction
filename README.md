# Macedonian Stock Prediction

A web app that collects up to ten years of prices from the [Macedonian Stock Exchange](https://www.mse.mk/en) and analyses them in three ways: technical indicators, news sentiment and an LSTM price model.

Built by a team of three as a university project in software design and architecture.

## What it does

- **Price history:** finds the listed tickers, downloads their daily prices in parallel and, on later runs, continues from the last saved date
- **Technical analysis:** RSI, stochastic oscillator, MACD, CCI, Williams %R, moving averages and Bollinger Bands, with buy, sell or hold signals over one day, one week and one month
- **Fundamental analysis:** reads the last year of a company's public announcements and scores their sentiment with FinBERT
- **Price prediction:** trains a two-layer LSTM on the closing price and plots predicted against actual values, with the R² score

## Architecture

Three Flask services and a MySQL database, set up with Docker Compose.

```mermaid
flowchart LR
  Browser --> Web[Web service]
  Web --> Scraper[Scraping service]
  Scraper --> MSE[Stock exchange site]
  Scraper --> Storage[Storage service]
  Storage --> DB[(MySQL)]
  Web --> DB
```

| Service | Job |
|---|---|
| `web_service` | Pages, indicators, sentiment analysis and the LSTM model |
| `scraping_service` | Finds tickers and collects their prices |
| `storage_service` | Saves the collected prices to MySQL |

## Built with

Python, Flask, MySQL, SQLAlchemy, BeautifulSoup, pandas, scikit-learn, Keras, TensorFlow, Hugging Face Transformers, Docker

## Repository layout

The project was built in four stages, and each folder is one of them.

| Folder | Stage |
|---|---|
| `Domasna 1` | First scraper and written documentation |
| `Domasna2` | Split into services, database model and page prototype |
| `Domasna3` | Technical analysis, sentiment analysis and prediction |
| `Domasna4` | Latest version. Start here: [`Domasna4/architecture`](Domasna4/architecture) |

A recording of the running app is in [`Domasna4/video`](Domasna4/video).

## Team

Mihail Petrov, Boris Goshevski and Marko Acovski

This is a learning project. Its signals and predictions are not financial advice.
