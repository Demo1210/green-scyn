# Greensync

Production-ready starter project built with FastAPI, Streamlit, PostgreSQL-compatible data access, and Docker.

## Stack

- FastAPI backend
- Streamlit frontend
- PostgreSQL with SQLAlchemy
- Docker and Docker Compose for local development

## Project Structure

```text
greensync/
├── app/
│   ├── api/
│   ├── models/
│   ├── services/
│   ├── utils/
│   └── main.py
├── data/
├── notebooks/
├── streamlit_app/
├── tests/
├── .env
├── Dockerfile.fastapi
├── Dockerfile.streamlit
├── docker-compose.yml
├── README.md
└── requirements.txt
```

## Getting Started

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the FastAPI app:

```bash
uvicorn app.main:app --reload
```

4. Run the Streamlit app:

```bash
streamlit run streamlit_app/app.py
```

## Docker

Start FastAPI, Streamlit, and PostgreSQL:

```bash
docker compose up --build
```

Services:

- FastAPI: `http://localhost:8000`
- Streamlit: `http://localhost:8501`
- PostgreSQL: `localhost:5432`

To run in detached mode:

```bash
docker compose up --build -d
```

To stop everything:

```bash
docker compose down
```

## AWS EC2 Deployment

1. Launch an EC2 instance with a Linux AMI and a security group that allows:
   - `22` for SSH
   - `8000` for FastAPI
   - `8501` for Streamlit
   - `5432` only if you explicitly want PostgreSQL exposed externally
2. SSH into the instance and install Docker Engine plus the Docker Compose plugin.
3. Install Git, clone this repository, and enter the `greensync` directory.
4. Copy `.env` and update secrets such as `POSTGRES_PASSWORD` and `OPENWEATHER_API_KEY`.
5. Start the stack:

```bash
docker compose up --build -d
```

6. Verify:
   - FastAPI: `http://<ec2-public-ip>:8000/docs`
   - Streamlit: `http://<ec2-public-ip>:8501`
7. For a stable public endpoint, attach an Elastic IP and optionally place Nginx or an AWS load balancer in front.

## Optional ECS Setup

1. Create private Amazon ECR repositories for the backend and frontend images.
2. Build and push:
   - `docker build -f Dockerfile.fastapi -t greensync-backend .`
   - `docker build -f Dockerfile.streamlit -t greensync-frontend .`
   - Push both images to ECR.
3. Store runtime secrets in AWS Systems Manager Parameter Store or AWS Secrets Manager.
4. Create ECS task definitions for:
   - FastAPI container on port `8000`
   - Streamlit container on port `8501`
5. Run the containers as ECS services, typically on Fargate.
6. Use Amazon RDS for PostgreSQL instead of the Compose-managed database in production ECS deployments.
7. Attach an Application Load Balancer and route traffic to the FastAPI and Streamlit target groups.

## Environment Variables

Core deployment variables in `.env`:

- `API_PORT`
- `STREAMLIT_PORT`
- `POSTGRES_HOST`
- `POSTGRES_PORT`
- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `DATABASE_URL`
- `OPENWEATHER_API_KEY`

## Testing

```bash
pytest
```

## Notes

- Environment variables are loaded with `python-dotenv` and `pydantic-settings`.
- Logging is configured centrally in `app/utils/logging.py`.
- The default deployment uses PostgreSQL through SQLAlchemy and `psycopg`.
- `app/services/data_loader.py` can load an energy CSV or generate synthetic hourly data, clean it, and save the processed dataset to `data/processed.csv`.
- `app/services/weather_service.py` fetches a short-term OpenWeatherMap forecast and returns it as a pandas DataFrame using credentials from `.env`.
- `app/services/feature_engineering.py` merges energy and weather data, creates time and lag features, and returns normalized `X` and `y` for modeling.
- `app/services/model.py` trains an XGBoost regressor, evaluates it with MAPE, and saves the trained model to `app/models/energy_model.pkl`.
- `app/services/retrain.py` detects new CSV data, retrains a candidate model, compares MAPE against the current model, and promotes a timestamped version only when it improves.
- `app/services/optimizer.py` applies a simple rule-based dispatch strategy that prioritizes solar, then battery, then grid for each forecast hour.
