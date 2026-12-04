# 💱 Real-Time Currency Converter

A Streamlit web app that converts between 30 world currencies using live exchange rates from ExchangeRate-API.
## 🚀 Live Demo

👉 **[Open the App](https://e-commer-8vxnmpnyyoncqsj9q3jzvk.streamlit.app/)**
## Overview

Manual currency lookups are slow and quickly go out of date. This app fetches the latest rates for the selected base currency through a REST API and converts any amount instantly. It also shows the unit exchange rate.

## Key Features

- **Live rates:** calls the ExchangeRate-API `v6/latest/{base}` endpoint with `requests`
- **30 currencies:** USD, INR, EUR, GBP, JPY, AUD, CAD, CHF, CNY, SGD, AED, SAR, QAR, KWD, BHD, OMR, PKR, BDT, NPR, LKR, THB, MYR, IDR, KRW, ZAR, RUB, TRY, MXN, BRL and NZD
- **Conversion output:** shows the converted amount and the rate (`1 FROM = x TO`, to 4 decimals)
- **Error handling:** checks the HTTP status and validates the target currency
- **UI:** gradient header banner, side-by-side From/To selectors, and a sidebar with project info and the current time

## Tech Stack

- **Language:** Python
- **Libraries:** Streamlit, Requests
- **API:** [ExchangeRate-API](https://www.exchangerate-api.com/) (REST, JSON)

## Project Structure

```
currency_converter_python_api/
├── api.py            # Streamlit app + API integration
├── requirement.txt   # Dependencies
└── README.md
```

## How to Run Locally

```bash
git clone https://github.com/Sameer-achara/currency_converter_python_api.git
cd currency_converter_python_api
pip install -r requirement.txt
streamlit run api.py
```

> The app needs an internet connection to fetch live rates.

## Author

**Sameer Achara**
GitHub: https://github.com/Sameer-achara | LinkedIn: https://www.linkedin.com/in/sameer-achara-9a894b3ba
