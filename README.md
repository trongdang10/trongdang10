# Hi, I'm Trong Dang

I'm a Master's student in Business Information Systems at Goethe University Frankfurt. I work with data across analytics, data science and data engineering, and I'm currently going deeper into data security, data governance and data architecture.

[![LinkedIn: Trong Dang](https://img.shields.io/badge/LinkedIn-Trong_Dang-0A66C2)](https://www.linkedin.com/in/trongdang10/)

## Projects

### [E-commerce data pipeline on GCP](https://github.com/trongdang10/GCP_elt_data_pipeline)

Turns 41.4 million raw shop events into a sales dashboard. Personal data is pseudonymized before it reaches the warehouse, and 147 dbt tests check the results. The dashboard covers 25,721 orders and €13.4M in revenue.

```mermaid
flowchart LR
    A[("MongoDB<br/>41.4M raw events")] --> B["Python<br/>pseudonymize"]
    B --> C[("BigQuery<br/>raw data")]
    C --> D["dbt<br/>star schema, 147 tests"]
    D --> E["Looker Studio<br/>sales dashboard"]
```

### [Event compliance check](https://github.com/trongdang10/event-compliance-prototype)

*Python, Streamlit, SQLite*

Companies that invite business partners to events need to track how much value each guest receives per year. This prototype checks guest lists against annual limits, sends exceptions to a second person for approval and recalculates costs after the event. It uses synthetic data only and has 492 automated tests.

### [Wine quality MLOps pipeline](https://github.com/trongdang10/mlops-wine-quality-check)

*scikit-learn, DVC, MLflow, Flask*

A five-stage machine learning pipeline, from data ingestion to evaluation, with experiment tracking and a small web app for predictions. The focus is the pipeline, not model accuracy.

## Skills

**Data engineering**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4A5568)
![dbt](https://img.shields.io/badge/dbt-FF694B)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white)

**Analytics and machine learning**

![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-4285F4?logo=looker&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)

**Security and governance:** pseudonymization, access control, secret management, data quality testing

**Languages:** Vietnamese (native), German (C1), English (C1)