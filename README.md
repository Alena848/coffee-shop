# Coffee Shop

Coffee shop website with:

- Flask backend API
- React frontend
- PostgreSQL database
- Terraform for AWS EKS with RDS PostgreSQL

## Project Structure

```text
backend/     Flask API, SQLAlchemy models, Gunicorn Docker image
frontend/    React/Vite app, Nginx Docker image
terraform/   AWS EKS, Kubernetes workloads, RDS PostgreSQL
k8s/         Local Minikube Kubernetes manifests with in-cluster PostgreSQL
```

## Backend

Create a Python environment and install dependencies:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
flask --app wsgi run --host 0.0.0.0 --port 5000
```

The API exposes:

- `GET /health`
- `GET /api/menu`
- `POST /api/orders`
- `GET /api/orders/<order_id>`

## Frontend

Install dependencies and run Vite:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Open `http://localhost:5173`.

## Docker Images

This project is set up to use Amazon ECR for production images. Manual ECR
creation and push instructions are in [docs/ecr-manual.md](docs/ecr-manual.md).

Build backend locally:

```bash
docker build -t coffee-shop-backend ./backend
```

Build frontend locally:

```bash
docker build -t coffee-shop-frontend ./frontend
```

Push both images to ECR, then put the ECR image URIs into
`terraform/terraform.tfvars`:

```hcl
backend_image  = "123456789012.dkr.ecr.us-east-1.amazonaws.com/coffee-shop-backend:latest"
frontend_image = "123456789012.dkr.ecr.us-east-1.amazonaws.com/coffee-shop-frontend:latest"
```

## AWS

See [terraform/README.md](terraform/README.md) for deployment details.

## Minikube

Local Kubernetes manifests are in [k8s/minikube](k8s/minikube). They run
PostgreSQL inside Minikube and use a backend init container to create the app
database user, database, and schema.

Quick start:

```bash
minikube start
eval $(minikube docker-env)
docker build -t coffee-shop-backend:local ./backend
docker build -t coffee-shop-frontend:local ./frontend
kubectl apply -k k8s/minikube
minikube service frontend -n coffee-shop --url
```
