# NYC-Yellow-Taxi-BD

# DS321 Big Data Project (Group 7, Section 2)

## Dataset
NYC Yellow Taxi trip records, February and March 2024, plus the taxi zone lookup table.
We count evening pickups (17:00 to 21:00, New York time) for each pickup zone and week.

## Data links and download dates
- yellow_tripdata_2024-02.parquet: https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-02.parquet (downloaded 2026-12-24 00:55:14 UTC)
- yellow_tripdata_2024-03.parquet: https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-03.parquet (downloaded 2026-12-24 00:55:15 UTC)
- taxi_zone_lookup.csv: https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv (downloaded 2026-12-24 00:55:15 UTC)

## Software versions
- Python: 3.13.18
- pandas: 2.2.3
- pyarrow: 23.0.1
- NumPy: 2.4.6
- PySpark: 4.2.1
- PyMongo: 4.20.3
- Java: openjdk version "21.0.13.1" 2026-11-17

## How to run
1. Open BigData_DS321_Group7_Section2.ipynb in Google Colab.
2. Run all notebook cells from Part A to Part E in order.
3. Part A downloads and prepares the source data.
4. Part B checks and cleans the data.
5. Part C generates and validates the samples (1M, 100K, 10K rows).
6. Part D executes the Pandas report and preliminary benchmark.
7. Part E executes the Spark report, validates the results against Pandas, and performs the final performance comparison.
8. The generated results are saved in the results folder.
9. Data folders are not uploaded to Git (see .gitignore).

## Folders
- data/raw, data/prepared, data/clean, data/samples
- results/pandas_results, results/spark_results, results/mongodb
