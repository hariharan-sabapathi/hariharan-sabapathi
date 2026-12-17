## Hi, I'm Hari (Hariharan Nadanasabapathi)

**Data engineer.** I build pipelines that turn messy public and business data into tables people can trust: tested, checked against the source's own numbers, and safe to rerun.

M.S. Computer Science, University at Buffalo (2026)

### Featured projects

**[CMS Hospital Performance Platform](https://github.com/hariharan-sabapathi/CMS-Hospital-Performance-Platform)**: *Which hospitals have the slowest emergency rooms compared with similar hospitals?*<br>
data.cms.gov → Python → S3 → Snowflake → dbt → Power BI, orchestrated by Airflow. Found that 49% of 3,608 hospitals are slower than similar hospitals, by a median of 25 minutes. Reloads only when CMS publishes new data.

**[Drug Side Effect Monitoring Platform](https://github.com/hariharan-sabapathi/Drug-Side-Effect-Monitoring-Platform)**: *Which drugs have the most serious side-effect reports?*<br>
FDA reports → Python → S3 → PySpark (bronze / silver / gold), orchestrated by Airflow. Processes 1.5 million nested JSON reports, and totals match FDA's own numbers exactly. A full quarter ran out of memory in pandas but takes 50 seconds in Spark.

**[Real-Time Subscription Data Platform](https://github.com/hariharan-sabapathi/Real-Time-Subscription-Data-Platform)**: *How much recurring revenue do we have, and who is churning?*<br>
PostgreSQL → Debezium → Kafka → S3 → Snowflake → dbt, orchestrated by Airflow. Captures every subscription change as it happens and builds MRR and churn tables.

**[Global Sales Analytics Pipeline](https://github.com/hariharan-sabapathi/Global-Sales-Analytics-Pipeline)**: *How are sales doing across countries, in one currency?*<br>
Sales files from 3 countries → S3 → Snowflake (Snowpark) → Power BI. Cleans the files, converts every amount to US dollars, and stops if any of 7 data checks fails.

### Stack

`Python` `SQL` `Snowflake` `dbt` `Airflow` `AWS S3` `PySpark` `Kafka` `Debezium` `PostgreSQL` `Parquet` `Docker` `Power BI` `GitHub Actions`

**Open to** Data Engineer, Software Engineer (Data) and Healthcare Data Engineer roles · Based in the US · open to relocate nationwide

[LinkedIn](https://www.linkedin.com/in/hariharan-nadanasabapathi/) · [Portfolio](https://hariharan-sabapathi.github.io/portfolio-website/) · [Email](mailto:hari.sabgee@gmail.com)
