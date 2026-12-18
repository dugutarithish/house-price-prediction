# Local development and training

[Return to README](../README.md)

This guide retains the original learning workflow using the paths and commands in the current repository. It is intended for experiments on a local machine, not to replace GitOps deployment of the published images.

## Environment

```bash
git clone --branch clean-main https://github.com/dugutarithish/house-price-prediction.git
cd house-price-prediction
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m pip check
python -m pytest tests/ -v
```

Use Linux Python 3.11 when working in WSL. Do not reuse a Windows-created virtual environment. The checked-in data and generated artifact directories are for educational use.

## Experiment tracking

```bash
docker compose -f deployment/mlflow/docker-compose.yaml up -d
docker compose -f deployment/mlflow/docker-compose.yaml ps
```

Open http://localhost:5555. The included local Compose example uses a floating MLflow tag; the CI workflow pins MLflow v2.3.1. Align the local version deliberately when reproducing CI, and avoid running both servers on the same host port. The local Compose service is a development example, not durable experiment storage.

## Processing and training

```bash
mkdir -p data/processed models/trained
python src/data/run_processing.py
python src/features/engineer.py \
  --input data/processed/cleaned_house_data.csv \
  --output data/processed/featured_house_data.csv \
  --preprocessor models/trained/preprocessor.pkl
python src/models/train_model.py \
  --config configs/model_config.yaml \
  --data data/processed/featured_house_data.csv \
  --models-dir models \
  --mlflow-tracking-uri http://127.0.0.1:5555
```

The processing script uses its built-in input/output paths. Models are generated during training and should not be committed as arbitrary pickles. Use the repository's trusted build artifacts.

## Local container builds

Once training produced the model and preprocessor expected by the backend Dockerfile:

```bash
docker build -t house-price-api:dev -f Dockerfile .
docker build -t house-price-streamlit:dev streamlit_app/
docker network create house-price-dev
docker run -d --rm --name model --network house-price-dev -p 127.0.0.1:8000:8000 house-price-api:dev
docker run -d --rm --name streamlit --network house-price-dev -p 127.0.0.1:8501:8501 \
  -e API_URL=http://model:8000 house-price-streamlit:dev
```

Make sure those local names and ports are free before starting the containers. Open http://localhost:8501 or http://localhost:8000/docs; stop the demo containers and remove the temporary network after use:

```bash
docker stop streamlit model
docker network rm house-price-dev
```

See the project README's limitations concerning target-derived features and demo UI labels. The notebooks under `notebooks/` support further learning.

