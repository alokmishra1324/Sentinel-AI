# Technology Stack

## Overview

Sentinel AI is built using a modern full-stack architecture that separates the frontend, backend, and AI services. This approach allows independent development, better scalability, and easier integration of AI models.

---

# Frontend

## Framework

* React

## Language

* TypeScript

## UI & Styling

* Tailwind CSS
* Shadcn/UI
* React Router

## State Management

* Redux Toolkit (if needed)
* React Query / TanStack Query

## Purpose

* Responsive user interface
* Dashboard
* Media upload
* Analysis visualization
* Report viewing
* User management

---

# Backend

## Primary Choice

* Node.js
* Express.js

## Responsibilities

* Authentication
* User management
* REST APIs
* File uploads
* Database operations
* Report generation
* Communication with AI services

### Why Node.js?

* Excellent for API development
* Large ecosystem
* Easy integration with React
* Handles concurrent requests efficiently

---

# AI & Computer Vision

## Language

* Python

## Frameworks

* PyTorch
* OpenCV
* Transformers
* Ultralytics (YOLO)

## Libraries

* NumPy
* Pillow
* Scikit-learn
* Pandas
* EasyOCR / PaddleOCR

## Responsibilities

* Image preprocessing
* Video preprocessing
* Digital forensics
* Object detection
* OCR
* Face detection
* AI-generated media detection
* Deepfake detection
* Report generation

---

# Communication Between Services

Node.js backend communicates with the Python AI service using REST APIs.


React
   │
   ▼
Node.js Backend
   │
   ▼
Python AI Service


This keeps the AI pipeline independent and allows AI models to evolve without affecting the backend.

---

# Database

## Primary Database

* PostgreSQL

## Stores

* Users
* Analysis history
* Reports
* Jobs
* Metadata
* Application settings

---

# File Storage

During development:

* Local filesystem

Production:

* AWS S3 / MinIO / Azure Blob Storage

Stores:

* Uploaded images
* Uploaded videos
* Generated reports
* Processed files

---

# Authentication

* JWT Authentication
* Refresh Tokens
* Role-Based Access Control (RBAC)

---

# API

* REST API
* OpenAPI (Swagger)

---

# AI Model Management

* PyTorch
* Hugging Face Models
* ONNX (future optimization)

---

# Development Tools

* Git
* GitHub
* Docker
* Docker Compose
* Postman
* VS Code

---

# Testing

## Frontend

* Vitest
* React Testing Library

## Backend

* Jest
* Supertest

## AI

* Pytest

---

# Deployment

## Frontend

* Vercel / Netlify

## Backend

* Docker
* Render / Railway / AWS

## AI Service

* Docker
* GPU-enabled server (future)

## Database

* PostgreSQL

---

# Logging & Monitoring

* Winston (Node.js)
* Python Logging
* Grafana (future)
* Prometheus (future)

---

# Future Technology Considerations

As Sentinel AI grows, the architecture may evolve to include:

* FastAPI for AI service APIs
* Redis for caching and job queues
* RabbitMQ / Kafka for asynchronous processing
* Elasticsearch / OpenSearch for media search
* Kubernetes for orchestration
* MLflow for model versioning
* Weaviate / Qdrant for vector search

---

# Alternative Backend Option

Python (FastAPI) is a strong alternative for the entire backend because it integrates naturally with AI and computer vision workflows.

### Node.js + Python (Recommended Initially)

**Pros**

* Clear separation of concerns
* React + Node.js ecosystem
* Independent AI service
* Easier to scale backend and AI separately

### Full Python Backend (Future Option)

**Pros**

* Single language across backend and AI
* Simpler architecture
* Faster AI integration
* Excellent performance with FastAPI
* Less inter-service communication

If future development shows that most backend logic revolves around AI inference and media processing, migrating to a **FastAPI-based backend** would be a natural evolution. The architecture should be designed so this transition can be made with minimal changes to the frontend.

---

# Initial MVP Stack

| Layer            | Technology                          |
| ---------------- | ----------------------------------- |
| Frontend         | React + TypeScript + Tailwind CSS   |
| Backend          | Node.js + Express.js                |
| AI Service       | Python + FastAPI                    |
| AI Libraries     | PyTorch, OpenCV, Transformers, YOLO |
| Database         | PostgreSQL                          |
| Storage          | Local Filesystem (S3/MinIO later)   |
| Authentication   | JWT                                 |
| API              | REST + Swagger                      |
| Version Control  | Git + GitHub                        |
| Containerization | Docker                              |
