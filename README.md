# Country Weather Explorer

A Python project that combines two APIs to explore weather data across states/provinces of multiple countries.

## Features
- Reads countries and codes from `country.txt`
- Fetches states/provinces per country using [CountryStateCity API](https://countrystatecity.in/)
- Fetches daily weather forecast for each state using [WeatherAPI](https://www.weatherapi.com/)
- Extracts: max temp, avg humidity, UV index, sunrise, sunset
- Processes all countries in a loop with rate limiting

## Technologies
- Python
- `requests`
- Jupyter Notebook

## How to Run
1. Install dependencies:
   ```bash
   pip install requests