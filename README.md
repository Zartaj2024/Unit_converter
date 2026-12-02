# Unit Converter

A lightweight Streamlit app for converting units of length, weight, temperature, and volume.

## Features

- Length: meters, feet, miles, kilometers
- Weight: kilograms, pounds, ounces
- Temperature: Celsius, Fahrenheit, Kelvin
- Volume: liters, gallons, milliliters
- Instant result display with the input value and selected units

## Tech stack

- Python 3.9+
- Streamlit

## Run locally

    pip install -r requirements.txt
    streamlit run main.py

Then open http://localhost:8501.

## Deploy on Streamlit Community Cloud

1. Push this repository to GitHub.
2. Go to https://share.streamlit.io and create a new app.
3. Select this repository and set the main file to `main.py`.
4. Deploy. No secrets or environment variables are required.

## Project structure

    .
    |-- main.py            # Conversion logic and Streamlit UI
    |-- requirements.txt
    `-- README.md
