<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F4E79,100:2E75B6&height=170&section=header&text=Sama%20Abdelhameed&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Data%20Engineer%20%C2%B7%20Cairo%2C%20Egypt&descAlignY=58" width="100%" alt="Sama Abdelhameed – Data Engineer" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=800&color=2E75B6&center=true&vCenter=true&width=600&lines=Building+batch+%26+streaming+data+pipelines;Raw+%E2%86%92+Silver+%E2%86%92+Gold%2C+tested+at+every+step;Azure+%C2%B7+Terraform+%C2%B7+Docker+%C2%B7+GitHub+Actions;Turning+raw+data+into+data+you+can+trust" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/samaabdelhameed"><img src="https://img.shields.io/badge/LinkedIn-samaabdelhameed-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://sama-88.github.io/Sama-Portfolio/"><img src="https://img.shields.io/badge/Portfolio-Visit-1F4E79?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:samaabdelhameed88@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## 👩‍💻 About me

```python
sama = {
    "role":      "Data Engineer",
    "now":       ["Leading a 5-person team at DataPath building Flowcast (smart traffic + weather on Azure)",
                  "Data Engineering Intern (OJT) at Fixed Misr, extending the DataSentinel platform"],
    "education": "B.Sc. Computer Science & AI, MTI University (2026)",
    "loves":     ["data contracts", "idempotent pipelines", "green CI checks"],
    "open_to":   ["Data Engineering", "DevOps / Cloud"],
}
```

---

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,bash,postgres,kafka,docker,terraform,azure,githubactions,linux,git&perline=10" alt="Tech icons" />
</p>

**🗂️ Languages**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**⚙️ Data engineering**<br/>
![Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Debezium](https://img.shields.io/badge/Debezium%20CDC-91D443?style=flat-square)
![Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt%20Core-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Informatica](https://img.shields.io/badge/Informatica%20PowerCenter-FF4D00?style=flat-square)
![Hadoop](https://img.shields.io/badge/Hadoop%20(HDFS%2C%20YARN)-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)

**☁️ Cloud & DevOps**<br/>
![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**🗄️ Storage & warehousing**<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Iceberg](https://img.shields.io/badge/Apache%20Iceberg-1F6FEB?style=flat-square)
![Trino](https://img.shields.io/badge/Trino-DD00A1?style=flat-square&logo=trino&logoColor=white)

**✅ Modeling & quality** — star schema · Medallion (Bronze / Silver / Gold) · SCD2 · data contracts · dbt tests · reconciliation rules

**📊 BI**<br/>
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

---

## 🔄 How I build pipelines

```mermaid
flowchart LR
    A[APIs · CDC · files] --> B[(Raw / Bronze)]
    B --> C{Data contract<br/>& quality gate}
    C -- pass --> D[(Silver)]
    C -- fail --> Q[Quarantine → fix → recheck]
    Q --> C
    D --> E[(Gold marts)]
    E --> F[Dashboards & ML]
```

---

## 📌 Featured projects

| Project | What it does | Stack |
|---|---|---|
| 🚦 [**Flowcast**](https://github.com/SAMA-88/flowcast-smart-traffic) | Collects TomTom traffic speeds and OpenWeather data for 15 road segments in Cairo and Alexandria every 15 minutes; models raw → silver → gold in dbt | Azure Container Apps Jobs, Service Bus, PostgreSQL, dbt, Terraform, GitHub Actions |
| 🛡️ [**DataSentinel**](https://github.com/SAMA-88/DataSentinel__Telecom) | Telecom data quality & revenue assurance: YAML data contracts, a quality gate with a 50% circuit breaker, quarantine and recheck, 10 reconciliation rules, incident alerts | Debezium, Kafka, Databricks, PySpark, dbt, Airflow, Power BI |
| ⚡ [**Real-Time CDC Lakehouse**](https://github.com/SAMA-88/CDC-Project) | Streams PostgreSQL row changes into Iceberg with Spark MERGE, queried through Trino, monitored with Prometheus and Grafana | Debezium, Kafka, Spark, Iceberg, Nessie, Trino, Airflow |
| 🛒 [**Superstore ELT Pipeline**](https://github.com/SAMA-88/Superstore_DWH_Project) | End-to-end ELT into a DuckDB star schema with dbt tests run from an Airflow DAG, fully containerized | Python, DuckDB, dbt, Airflow, Docker |
| 🏅 [**Olympics Data Warehouse**](https://github.com/SAMA-88/Olympics__informatica-PowerCenter) | 271,116 records through ODS and staging into an Oracle star schema, with audit logging and checkpoint restart | Informatica PowerCenter, Oracle |

---

## 📫 Let's connect

Open to **Data Engineering** and **DevOps / Cloud** internships and junior roles.
Reach me on [LinkedIn](https://www.linkedin.com/in/samaabdelhameed) or at samaabdelhameed88@gmail.com.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2E75B6,100:1F4E79&height=100&section=footer" width="100%" alt="" />
