<h1 align="center">Sebastián Rodríguez</h1>

<p align="center">
  <b>Computer Engineering student at TEC · Full-stack, cloud and data</b><br>
  I like understanding how the pieces of a system fit together: from the API and the database to deployment, analytics and the interface.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Costa%20Rica-San%20Jos%C3%A9-0b3d91?style=flat-square" alt="San José, Costa Rica">
  <a href="https://www.linkedin.com/in/sebasti%C3%A1n-rodr%C3%ADguez-s%C3%A1nchez"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:seb08rs@gmail.com"><img src="https://img.shields.io/badge/Email-seb08rs%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

**Right now:** building a cloud-native platform on **Azure + Terraform**, learning **Angular + TypeScript**, and growing into **data engineering and machine learning**.

<p align="center">
  <img src="./assets/request-flow.svg" alt="A request travels from Angular through the API, the cache, the databases and the analytics layer" width="100%">
</p>

---

## Featured: OwlLens

<p align="center">
  <a href="https://github.com/sebro08/owllens">
    <img src="https://img.shields.io/badge/OwlLens-credit--risk%20analytics-1f2a44?style=for-the-badge&logo=github&logoColor=f5a623" alt="OwlLens: credit-risk analytics">
  </a>
</p>

<p align="center">
  <b>An end-to-end data and ML platform for a lender, built from scratch at zero cost.</b><br>
  From synthetic data to a warehouse, a scoring model with explanations and a live dashboard.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/clients-10%2C000-f5a623?style=flat-square" alt="10,000 clients">
  <img src="https://img.shields.io/badge/tests-66%20passing-2ea44f?style=flat-square" alt="66 tests">
  <img src="https://img.shields.io/badge/dbt%20nodes-122-FF694B?style=flat-square" alt="122 dbt nodes">
  <img src="https://img.shields.io/badge/test%20AUC-~0.78--0.80-1f2a44?style=flat-square" alt="Test AUC">
  <img src="https://img.shields.io/badge/cloud%20cost-%240-2ea44f?style=flat-square" alt="Zero cloud cost">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sebro08/owllens/main/docs/assets/owllens-demo.gif" alt="OwlLens dashboard demo" width="90%">
</p>

```mermaid
flowchart LR
    G["Synthetic generator<br>10,000 clients"] --> B["Bronze<br>raw Parquet"]
    B --> S["Silver<br>dbt + DuckDB"]
    S --> GO["Gold<br>star schema + cubes"]
    GO --> F["Feature store<br>time-safe"]
    F --> M["Scorecard vs LightGBM<br>MLflow tracking"]
    M --> SC["Batch scoring<br>bands A to E + SHAP"]
    SC --> D["Streamlit dashboard"]
    GO --> D
    AF["Airflow DAG"] -.-> G
    AF -.-> S
    AF -.-> M
    AF -.-> SC
```

- **Warehouse:** medallion layout in dbt + DuckDB, star schema, SCD2 client dimension, OLAP cubes and 122 tested nodes.
- **Machine learning:** time-based and client-disjoint split to avoid leakage, interpretable scorecard compared against LightGBM, calibrated risk bands and per-client SHAP drivers.
- **Orchestration:** one Airflow DAG chains generation, transformation, training and batch scoring.
- **Dashboard:** delinquency, portfolio and client views, with an early-warning list driven by a cost-based threshold.
- **Engineering:** 66 automated tests, lint and CI on every push with GitHub Actions, everything reproducible with one command.

**Stack:** Python · dbt · DuckDB · Airflow · scikit-learn · LightGBM · SHAP · MLflow · Streamlit · Docker · GitHub Actions

<p align="center">
  <a href="https://github.com/sebro08/owllens"><b>View the repository</b></a>
</p>

---

## More projects

### 1. Smart Restaurant Reservations

*(repo: Reserva Inteligente de Restaurantes)*

Distributed platform for restaurants, reservations and orders, with a transactional layer (OLTP) and an analytical layer (OLAP) on the same data.

```mermaid
flowchart LR
    C["Client"] --> N["Nginx<br>load balancing"]
    N --> A["REST API<br>Node + Express + TS"]
    A --> K["Keycloak<br>OAuth2 and JWT"]
    A --> R[("Redis<br>cache")]
    A --> E[("Elasticsearch<br>search")]
    A --> P[("PostgreSQL")]
    A --> M[("MongoDB<br>sharded")]
    P --> AF["Airflow"]
    M --> AF
    AF --> S["Spark"]
    S --> H[("Hive on HDFS<br>Data Warehouse")]
    H --> MB["Metabase<br>dashboards"]
    P --> G[("Neo4j<br>routes and graphs")]
    M --> G
```

- **Swappable database engine:** `DB_TYPE=postgres` or `mongodb` and the system switches engines with no code changes, thanks to a repository abstraction built around a `RepositoryFactory`.
- **High availability:** MongoDB with sharding (config servers, routers, replica sets) and automatic initialization.
- **Analytics pipeline:** ETL orchestrated with Airflow, processed with Spark, star schema in Hive on HDFS (Parquet), dashboards in Metabase.
- **Deployment:** Docker Compose profiles, plus Kubernetes manifests.
- **API documented** with Swagger.

**Stack:** TypeScript · Node.js · Express · PostgreSQL · MongoDB · Redis · Elasticsearch · Keycloak · Docker · Kubernetes · Nginx · Airflow · Spark · Hive · Neo4j · Metabase

<p align="center">
  <a href="https://github.com/sebro08/Reserva-Inteligente-de-Restaurantes">
    <img src="./assets/card-reserva.svg" alt="Smart Restaurant Reservations: view repository" width="430">
  </a>
</p>

---

### 2. Sports Analytics Platform · *in development*

Cloud-native sports analytics platform, designed from day one to be deployed as infrastructure as code.

```mermaid
flowchart LR
    U["Client"] --> API["REST API<br>TypeScript + Fastify"]
    API --> PG[("PostgreSQL")]
    API --> RD[("Redis")]
    GH["GitHub Actions"] -.-> TF["Terraform"]
    TF -.-> AZ["Azure Container Apps"]
```

Dotted lines show what comes next (CI/CD and deployment on Azure).

- **Done (phases 1 to 3):** project structure, Fastify API, PostgreSQL and Redis with Docker Compose, versioned SQL migrations, health checks and tests.
- **Next:** infrastructure with Terraform, a GitHub Actions pipeline and deployment to Azure Container Apps.
- The architecture is documented in `docs/architecture.md`.

**Stack:** TypeScript · Fastify · PostgreSQL · Redis · Docker · Terraform · GitHub Actions · Azure Container Apps

<p align="center">
  <a href="https://github.com/sebro08/Sports-Pulse">
    <img src="./assets/card-deportivo.svg" alt="Sports Analytics Platform: view repository" width="430">
  </a>
</p>

---

### 3. Board Meeting Management System

*(repo: Juntas-directivas)*

Full-stack application covering the whole lifecycle of a board meeting: email invitations, agenda, attendance, live decisions and tasks, and the final minutes as a PDF. Team project.

```mermaid
flowchart LR
    U["User"] --> F["Angular 19<br>guard + JWT interceptor"]
    F -->|"REST"| B["Express 5 + TypeScript"]
    B --> O["TypeORM"]
    O --> D[("MySQL 8")]
    B --> M["Nodemailer"]
    B --> P["PDFKit<br>minutes"]
```

- **Three agenda item types** (informative, strategic and approval) created with a Factory pattern and stored in a single table using table inheritance.
- **Queries built with the Visitor pattern:** meetings a member missed, and minutes by presenter or by task owner.
- **Adapter** to treat a board member as a regular system user.
- **Notifications**, tasks with owners, voting and file attachments per agenda item.

**Stack:** Angular 19 · Angular Material · TypeScript · Express · TypeORM · MySQL · JWT · Docker

<p align="center">
  <a href="https://github.com/sebro08/Juntas-directivas">
    <img src="./assets/card-juntas.svg" alt="Board Meeting Management System: view repository" width="430">
  </a>
</p>

---

### 4. Cardiovascular Risk and Algorithmic Fairness

*(repo: cardiovascular-risk-ai-agent)*

Four models that predict cardiovascular risk from 457,670 CDC survey responses, audited to see whether they fail equally for everyone, plus a conversational agent that predicts, explains and reports fairness metrics. Academic team project, not a diagnostic tool.

```mermaid
flowchart LR
    D["BRFSS 2024<br>457,670 responses"] --> P["Leak-free pipeline<br>5-fold CV"]
    P --> M["4 models<br>LR, SVM, RF, XGBoost"]
    M --> F["Fairness audit<br>sex, race, income"]
    M --> T1["Risk prediction<br>XGBoost + SHAP"]
    F --> T2["Fairness lookup"]
    U["User"] --> S["Streamlit app"]
    S --> A["Gemini agent<br>tool calling"]
    A --> T1
    A --> T2
```

- **My part:** the Random Forest model, the agent's fairness tool with its tests, and the analysis of where the racial gap comes from.
- **Key finding:** more than half of the Random Forest racial gap came from the oversampling technique (SMOTENC), not from the data. Removing race from the model cut that gap by 55% with no loss in AUROC.
- **Performance:** cross-validated AUROC up to 0.825, comparing two ways of handling class imbalance across the four models.
- **Agent:** the language model picks the tool and writes the answer, while the numbers come from the tools. Covered by 27 automated tests.

**Stack:** Python · scikit-learn · XGBoost · imbalanced-learn · SHAP · Gemini API · Streamlit · pytest

<p align="center">
  <a href="https://github.com/sebro08/cardiovascular-risk-ai-agent">
    <img src="./assets/card-cardio.svg" alt="Cardiovascular Risk and Algorithmic Fairness: view repository" width="430">
  </a>
</p>

---

## Also

- **AP-LABS:** TEC lab management in Kotlin (Gradle), later rebuilt in TypeScript as [AP-LABS2](https://github.com/sebro08/AP-LABS2) to compare both approaches. [Repo](https://github.com/sebro08/AP-LABS)
- **Compilers and interpreters** in Java with JFlex and CUP. [Repo](https://github.com/sebro08/CompiladoresJFlex)

---

## Technologies

**Languages**  
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=ffdd54) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

**Frontend**  
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

**Backend & authentication**  
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white) ![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white)

**Databases & search**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white) ![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)

**Data, analytics & ML**  
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white) ![Spark](https://img.shields.io/badge/Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white) ![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-0B6E99?style=for-the-badge) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)

**Infrastructure & deployment**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)

---

<p align="center">
  Feedback on a repo, or interested in collaborating? Open an issue or get in touch.
</p>
