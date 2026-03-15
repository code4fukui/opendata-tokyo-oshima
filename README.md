# opendata-tokyo-oshima
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

This project fetches and publishes transportation schedule data for the Oshima island, Tokyo.

## Features
- Automatically fetches the latest schedule data from the Tokai Kisen ferry schedule website
- Saves the data as CSV files in the `data` directory, one file per day
- Schedules a GitHub Actions workflow to run the data fetch task hourly

## Data / API
The data is fetched from the [Tokai Kisen ferry schedule website](https://www.tokaikisen.co.jp/schedule/).

## License
This project is licensed under the [MIT License](LICENSE).
