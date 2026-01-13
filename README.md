Python Service

Project Overview
Python Enterprise Service is a scalable, enterprise-grade backend application built using FastAPI.
The project is designed to act as a core decision and analytics service that can be consumed by external systems (such as Java-based applications).

The service handles data ingestion, risk scoring, anomaly detection, decision support, background processing, and integrations with external systems like ERP, CRM, and data lakes.
The architecture follows clean code and enterprise best practices with a strong separation between API, business logic, integrations, and utilities.

What I Have Done in This Project

Designed a clean, enterprise-level backend architecture using FastAPI

Implemented REST APIs that act as external contracts for other systems

Separated API layer from core business logic using service modules

Built risk scoring and anomaly detection engines

Implemented a rule engine for decision evaluation

Added a processor layer to orchestrate workflows across services

Created ingestion pipelines for incoming data from external systems

Integrated placeholders for ERP, CRM, and data lake systems

Implemented background and scheduled job processing

Added centralized logging and observability support

Defined request and response models using Pydantic

Wrote unit tests for all major features using pytest

Ensured all test cases pass successfully

Dockerized the application for deployment readiness

Managed source control using Git and GitHub

Project Structure

app

main.py
Application bootstrap and FastAPI initialization

config.py
Environment configuration and application settings

api
This layer exposes external REST APIs. Other services (such as Java applications) interact with this layer.

health.py
Provides service health status

risk.py
Handles AI-based risk scoring requests

anomaly.py
Handles anomaly detection requests

ingestion.py
Accepts and processes incoming data

decision_support.py
Aggregates insights from risk and anomaly engines

services
This layer contains core business logic and does not depend on FastAPI.

risk_engine.py
Implements risk calculation logic

anomaly_engine.py
Implements anomaly detection logic

ingestion_engine.py
Processes ingested data

integration_engine.py
Coordinates interactions with external systems

processor.py
Orchestrates workflows across multiple engines

rule_engine.py
Applies business rules to generate final decisions

jobs
Handles background and asynchronous processing

scheduler.py
Schedules periodic jobs

background_tasks.py
Executes async and background operations

models
Defines request and response schemas

risk.py
Risk request and response models

anomaly.py
Anomaly request and response models

ingestion.py
Ingestion request models

decision.py
Decision response models

integrations
External system clients

erp_client.py
ERP system integration

crm_client.py
CRM system integration

data_lake_client.py
Data lake integration

observability
Monitoring and observability utilities

logging.py
Application logging setup

metrics.py
Application metrics and monitoring hooks

utils
Common utilities shared across the application

auth.py
Authentication helpers

retries.py
Retry logic for external calls

exceptions.py
Custom application exceptions

logger.py
Centralized logger utility

tests
Unit and integration tests

test_risk.py
Tests for risk evaluation

test_anomaly.py
Tests for anomaly detection

test_ingestion.py
Tests for ingestion flow

test_decision_support.py
Tests for decision support logic

test_health.py
Tests for health endpoint

Other Files

requirements.txt
Python dependency list

Dockerfile
Docker image configuration

API Endpoints

Health Check
GET /health
Returns service availability status

Data Ingestion
POST /ingestion/process
Accepts source system data and triggers ingestion workflows

Risk Evaluation
POST /risk/evaluate
Evaluates risk based on provided input

Anomaly Detection
POST /anomaly/check
Detects abnormal patterns in data

Decision Support
POST /decision/evaluate
Aggregates risk and anomaly results to produce a decision

Technologies Used

Python
FastAPI
Pydantic
Pytest
Docker
Git and GitHub

How to Run the Application

Create a virtual environment
python -m venv venv
Activate a virtual environment
Windows:
venv\Scripts\activate
Install dependencies using requirements.txt
pip install -r requirements.txt
Start the application using Uvicorn
uvicorn app.main:app --reload
The application will start at:
http://localhost:8000
Access API documentation via Swagger UI
Swagger UI (Interactive API docs):
http://localhost:8000/docs

Testing

All major components are covered with automated tests using pytest.
Mocking is used where required to isolate business logic.
All test cases pass successfully.

Purpose of This Project

This project demonstrates my ability to design and implement an enterprise-grade Python backend service, including API design, business logic separation, integrations, observability, testing, and deployment readiness.

Author

Shivaprasad Penjarala
Python Backend Developer
