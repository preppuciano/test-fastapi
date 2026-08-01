# FastAPI Test API

A minimal FastAPI application for testing deployments, reverse proxies (Nginx), and infrastructure provisioning.

## Requirements

* Python 3.10+
* pip

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd <repository-folder>
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Running the API

Start the application with Uvicorn:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

The API will be available at:

```
http://localhost:8000
```

## Endpoints

### Root

```http
GET /
```

Response:

```json
{
  "message": "Hello World"
}
```

### Health Check

```http
GET /health
```

Response:

```json
{
  "status": "ok"
}
```

## API Documentation

Swagger UI:

```
http://localhost:8000/docs
```

OpenAPI Specification:

```
http://localhost:8000/openapi.json
```
