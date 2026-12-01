# Amazon Books ETL

An Airflow pipeline that scrapes Amazon search results for data engineering books and loads them into PostgreSQL. Airflow, Postgres, and pgAdmin all run locally in Docker.

## How it works

```mermaid
flowchart LR
    F[fetch_book_data] --> C[create_table] --> I[insert_book_data]
```

The DAG is called `fetch_and_store_amazon_book` and is scheduled to run once a day. It has three tasks.

**fetch_book_data.** This task requests the Amazon search page for "data engineering books" one page at a time. BeautifulSoup pulls the title, author, price, and rating from each result. Results missing any of those four fields are skipped, and repeated titles are dropped. The task stops once it has 50 books or a page request fails. It hands the rows to the next task through XCom.

**create_table.** This task creates a `books` table in Postgres if it does not exist yet.

**insert_book_data.** This task pulls the rows from XCom and inserts them through the `books_connection` Postgres connection. It fails if the fetch task found no books.

Amazon changes its page layout from time to time. If the fetch task stops finding books, the class names in `dags/dag.py` probably need updating.

## Tech

- Apache Airflow 3.0.4 with the CeleryExecutor, using Airflow's Docker Compose file
- PostgreSQL 13 and Redis as Airflow's backends
- requests and BeautifulSoup for scraping, pandas for cleaning
- pgAdmin for looking at the data

## How to run

You need Docker with Docker Compose. The Airflow init step warns if Docker has less than 4 GB of memory, 2 CPUs, or 10 GB of free disk.

Copy the env template.

```bash
cp .env.example .env
```

Fill in `.env` before you start anything.

- Set `AIRFLOW_UID` to your user ID. On Linux that is the output of `id -u`. On macOS and Windows you can use `50000`, which is the default in `docker-compose.yaml`.
- Leave `_PIP_ADDITIONAL_REQUIREMENTS` empty. The containers then install the default list from `docker-compose.yaml`, which has the Postgres provider, BeautifulSoup, requests, and pandas.
- Generate the four Airflow keys. They are blank in `config/airflow.cfg` on purpose, and `docker-compose.yaml` passes them in from `.env`.

The Fernet key needs the `cryptography` package.

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Put that value in `AIRFLOW__CORE__FERNET_KEY`. Then run this command three times and use a different value for each of the other keys.

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

```
AIRFLOW__CORE__INTERNAL_API_SECRET_KEY=
AIRFLOW__API__SECRET_KEY=
AIRFLOW__API_AUTH__JWT_SECRET=
```

Create the folders Airflow mounts and start the stack.

```bash
mkdir -p logs plugins
docker compose up airflow-init
docker compose up -d
```

Open http://localhost:8080 and sign in with `airflow` and `airflow`. Those are the default credentials in `docker-compose.yaml`.

Add the Postgres connection the DAG uses. Go to Admin, then Connections, and create one with these values.

```
Connection Id   books_connection
Type            Postgres
Host            postgres
Port            5432
Login           airflow
Password        airflow
Database        airflow
```

The `airflow` database is the only one the compose file creates. You can point the connection at another database on the same server if you create one first.

New DAGs start paused. Unpause `fetch_and_store_amazon_book` and trigger it. To look at the results, open pgAdmin at http://localhost:5050. The login is set in `docker-compose.yaml`.

## Project structure

```
dags/dag.py            The DAG and its three tasks
config/airflow.cfg     Airflow config, with the secret keys left blank
docker-compose.yaml    Airflow, Redis, Postgres, and pgAdmin services
.env.example           Template for .env
```
