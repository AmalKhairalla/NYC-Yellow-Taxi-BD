# NYC-Yellow-Taxi-BD

Which five pickup zones should a taxi dispatcher in New York choose for next week's evening shift? This project answers that question with 6.59 million NYC Yellow Taxi trips from February and March 2024. We checked and cleaned the data, compared pandas and PySpark on the same report, and stored a 10,000-record sample in a MongoDB cluster with two shards. We then tested two simple ranking rules on a week they had not seen: the most recent week, and the average of the last three weeks. Both rules chose the same five zones: Midtown Center, Upper East Side South, Upper East Side North, Midtown East and JFK Airport. Together, these zones covered 22.88% of that week's evening pickups, the highest share any five zones could reach.

## Power BI dashboard

The results are also available as an interactive Power BI dashboard in `NYC_Yellow_Taxi.pbix`. Download the file and open it in Power BI Desktop. It has four pages:

- **Answer:** the five chosen zones and their share of evening pickups.
- **Demand:** pickups by hour and day, with filters for borough, zone and week.
- **Rules:** the two ranking rules compared on the test week.
- **Data and tools:** data cleaning, pandas and PySpark timings, and the MongoDB checks.

## Team

Built by Group 7 for the DS321 Big Data course at Jordan University of Science and Technology: Amal Khairalla, Duha Alzaghal, Faris Alawneh, Oraib Bni khaled and Lojain Ghreiz.
