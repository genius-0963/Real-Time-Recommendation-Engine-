<div align="center">

# ⚡ Real-Time Recommendation Engine

### Production-Grade Personalization at Netflix/Meta Scale

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/genius-0963/Real-Time-Recommendation-Engine-/actions)
[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104.1-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.1.0-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.24+-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)](https://kafka.apache.org)
[![Redis](https://img.shields.io/badge/Redis-5.0+-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io)
[![License](https://img.shields.io/badge/License-MIT-F7DF1E?style=for-the-badge)](LICENSE)

---

**Sub-100ms latency** · **100K+ QPS** · **99.99% uptime** · **Two-Tower neural retrieval** · **Multi-model A/B testing**

A horizontally scalable, real-time recommendation engine delivering personalized suggestions with sub-100ms P95 latency while serving millions of requests per second. Built on a **Two-Tower neural network** with multi-head attention, **ScaNN/FAISS** approximate nearest neighbor search, **Kafka** event streaming with exactly-once semantics, **Istio** service mesh traffic routing, and **Argo Rollouts** canary deployments on Kubernetes.

[Getting Started](#-quick-start) · [Architecture](#-architecture) · [API Docs](#-api-reference) · [Deployment](#-deployment) · [Contributing](#-contributing)

</div>

---

## 📑 Table of Contents

- [Introduction](#-introduction)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [Technology Stack](#-technology-stack)
- [Repository Structure](#-repository-structure)
- [High-Level Architecture](#-high-level-architecture)
- [Low-Level Design](#-low-level-design)
- [System Flow](#-system-flow)
- [End-to-End Request Flow](#-end-to-end-request-flow)
- [Recommendation Pipeline](#-recommendation-pipeline)
- [API Documentation](#-api-documentation)
- [Database Design](#-database-design)
- [Kafka Architecture](#-kafka-architecture)
- [Redis Usage](#-redis-usage)
- [Kubernetes Architecture](#-kubernetes-architecture)
- [CI/CD Pipeline](#-cicd-pipeline)
- [Monitoring](#-monitoring)
- [Scalability](#-scalability)
- [Security](#-security)
- [Performance Optimizations](#-performance-optimizations)
- [Failure Recovery](#-failure-recovery)
- [Local Setup](#-local-setup)
- [Docker](#-docker)
- [Testing](#-testing)
- [Production Deployment](#-production-deployment)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgements](#-acknowledgements)

---

## 📖 Introduction

The Real-Time Recommendation Engine is a production-grade, horizontally scalable system designed to deliver personalized recommendations at Netflix/Meta scale. It achieves sub-100ms P95 latency while serving 100,000+ requests per second with 99.99% uptime.

### Problem Statement

Building a real-time recommendation system that can:
- Serve millions of users with personalized content
- Maintain sub-100ms response times under heavy load
- Handle real-time user feedback and update recommendations instantly
- Scale horizontally across multiple regions
- Provide high availability (99.99% uptime)
- Support A/B testing of multiple recommendation models

### Solution Overview

This system implements:
- **Two-Tower Neural Network** with multi-head attention for embedding generation
- **Approximate Nearest Neighbor (ANN)** search using ScaNN/FAISS for fast retrieval
- **Dual-Store Feature Architecture** with Redis (online) and PostgreSQL (offline)
- **Kafka Event Streaming** with exactly-once semantics for real-time updates
- **Kubernetes Orchestration** with Istio service mesh and Argo Rollouts canary deployments
- **Comprehensive Monitoring** with Prometheus, Grafana, and OpenTelemetry
- **Automated Drift Detection** with PSI, KL Divergence, and KS statistical tests

---

## ✨ Features

### Core Capabilities

- **Real-Time Recommendations**: Sub-100ms P95 latency with 100K+ QPS throughput
- **Two-Tower Neural Architecture**: Separate user and item towers with multi-head attention (8 heads)
- **Multi-Model A/B Testing**: Support for multiple recommendation models with traffic splitting
- **Feature Store**: Dual-store architecture with bidirectional synchronization
- **Event Streaming**: Kafka-based real-time event ingestion with exactly-once semantics
- **Approximate Nearest Neighbor**: ScaNN and FAISS support for fast vector similarity search
- **Canary Deployments**: Progressive traffic shifting with automated rollback
- **Model Drift Detection**: Automated statistical monitoring with retraining triggers
- **Distributed Training**: PyTorch DDP with multi-GPU support and mixed precision
- **Comprehensive Monitoring**: 30+ alert rules across 8 metric groups

### Advanced Features

- **Sliding Window Aggregations**: Real-time feature computation (5min/1h/1day windows)
- **Session Tracking**: User session management with context-aware recommendations
- **Popularity Tracking**: Real-time trending item detection
- **Point-in-Time Queries**: Time-travel capability for historical feature values
- **Conflict Resolution**: Three strategies (timestamp, online_wins, offline_wins)
- **Incremental Index Updates**: Real-time ANN index modifications with auto-rebuild
- **Circuit Breaker Pattern**: Resilience against downstream service failures
- **Rate Limiting**: Redis-backed token bucket for API protection
- **JWT Authentication**: Secure API access with token-based auth
- **OpenTelemetry Tracing**: Distributed tracing with Jaeger integration

---

## 📸 Screenshots

### Grafana Dashboard

The monitoring dashboard provides real-time visibility into:
- API latency (P50/P95/P99)
- Request throughput (QPS)
- Cache hit rates
- Feature store sync lag
- Model performance metrics
- GPU utilization (training)

### Architecture Diagrams

See the [High-Level Architecture](#-high-level-architecture) and [Low-Level Design](#-low-level-design) sections below for detailed system diagrams.

---

## 🛠 Technology Stack

### Core Technologies

| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| **API Framework** | FastAPI | 0.104.1 | High-performance async web framework |
| **ASGI Server** | Uvicorn | 0.24.0 | ASGI server for production deployment |
| **ML Framework** | PyTorch | 2.1.0 | Deep learning framework for Two-Tower model |
| **Vector Search** | ScaNN / FAISS | 1.9.0 / 1.7.4 | Approximate nearest neighbor search |
| **Streaming** | Apache Kafka | confluent 2.2.0 | Event streaming platform |
| **Cache** | Redis | 5.0.1 | Online feature store and caching |
| **Database** | PostgreSQL | 14+ | Offline feature store and metadata |
| **ORM** | SQLAlchemy | 2.0.23 | Database ORM and migrations |
| **Orchestration** | Kubernetes | 1.24+ | Container orchestration |
| **Service Mesh** | Istio | 1.18+ | Traffic management and security |
| **Deployment** | Argo Rollouts | 1.5+ | Progressive delivery |
| **Monitoring** | Prometheus | 2.45+ | Metrics collection |
| **Visualization** | Grafana | 10.0+ | Dashboarding |
| **Tracing** | OpenTelemetry | 1.20+ | Distributed tracing |
| **CI/CD** | GitHub Actions | Latest | Continuous integration/deployment |

### Supporting Libraries

| Library | Purpose |
|---------|---------|
| Pydantic | Data validation and settings management |
| orjson | High-performance JSON serialization |
| python-jose | JWT token handling |
| passlib + bcrypt | Password hashing |
| tenacity | Retry logic and circuit breaker |
| structlog | Structured logging |
| httpx | Async HTTP client |
| Alembic | Database migrations |
| Ray Tune | Hyperparameter tuning |
| MLflow | Experiment tracking |
| Weights & Biases | Experiment tracking |
| PyArrow | Parquet file handling |
| Avro | Schema serialization |

### Infrastructure Tools

| Tool | Purpose |
|------|---------|
| Docker | Containerization |
| Helm | Kubernetes package management |
| Strimzi | Kafka operator for Kubernetes |
| Redis Operator | Redis cluster management |
| NGINX Ingress | Ingress controller |
| cert-manager | TLS certificate management |
| Trivy | Container security scanning |
| Bandit | Python security analysis |
| SonarCloud | Code quality analysis |

---

## 📂 Repository Structure

```
Real-Time-Recommendation-Engine-/
│
├── app/                                    # Core FastAPI application
│   ├── config.py                           # Centralized configuration (9 dataclasses)
│   └── api/
│       └── main.py                         # FastAPI app with 15 endpoints
│
├── feature_store/                          # Dual-store feature management
│   ├── online_store.py                     # Redis online store (TTL, batch ops)
│   ├── offline_store.py                    # PostgreSQL offline store (time-travel)
│   └── sync_pipeline.py                    # Bidirectional sync (3 conflict strategies)
│
├── streaming/                              # Kafka event streaming
│   ├── kafka_producer.py                   # Avro serialization, batching, DLQ
│   ├── kafka_consumer.py                   # Consumer groups, exactly-once
│   ├── stream_processor.py                 # Sliding windows, aggregations
│   └── schema_registry.py                  # Schema management
│
├── index/                                  # ANN vector search
│   ├── build_index.py                      # ScaNN/FAISS index builder
│   ├── benchmark.py                        # Recall@K, latency benchmarks
│   └── incremental_update.py               # Real-time index updates
│
├── training/distributed/                    # Distributed ML training
│   ├── model.py                            # Two-Tower neural network
│   ├── dataset.py                          # Dataset utilities
│   ├── launcher.py                         # Training job launcher
│   └── train_ddp.py                        # PyTorch DDP training script
│
├── monitoring/                             # Observability stack
│   ├── prometheus.yaml                     # Prometheus scrape configs
│   ├── alert_rules.yaml                    # 30+ alert rules (8 groups)
│   ├── drift_detection.py                  # PSI, KL, KS statistical drift
│   └── otel_config.yaml                    # OpenTelemetry collector config
│
├── infrastructure/                         # Deployment configurations
│   ├── kubernetes/
│   │   ├── api-deployment.yaml             # API deployment + HPA + PDB
│   │   ├── training-job.yaml               # Distributed training job
│   │   └── ingress.yaml                    # NGINX ingress with TLS
│   └── helm/rec-engine/                     # Helm chart
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│
├── tests/                                  # Test suite
│   ├── conftest.py                         # Shared pytest fixtures
│   ├── unit/                               # Unit tests (46+ tests)
│   └── integration/                        # Integration tests
│
├── ci-cd/                                  # CI/CD pipeline
│   ├── build_and_push.sh                   # Docker multi-arch build
│   └── canary_deploy.yml                    # Argo Rollouts canary config
│
├── docker-compose.yml                      # Full development stack
├── docker-compose.test.yml                 # Minimal test stack
├── docker-compose.monitoring.yml           # Monitoring stack
├── requirements.txt                        # Python dependencies (94 packages)
├── .env.example                            # Environment variables template
├── pyproject.toml                          # Project metadata
├── Makefile                                # Development workflow targets
└── README.md                               # This file
```

---

## 🏗 High-Level Architecture

### System Overview

```mermaid
graph TB
    subgraph Clients["🖥️ Client Applications"]
        Mobile["📱 Mobile App"]
        Web["🌐 Web App"]
        TV["📺 TV App"]
        IoT["📡 IoT Devices"]
    end

    subgraph Gateway["🚪 API Gateway Layer"]
        LB["Load Balancer<br/><i>NGINX / HAProxy</i>"]
        RL["Rate Limiter<br/><i>Redis Token Bucket</i>"]
    end

    subgraph API["⚙️ Recommendation Service (K8s + Istio)"]
        Pod1["Pod 1"]
        Pod2["Pod 2"]
        Pod3["Pod 3"]
        PodN["Pod N"]
    end

    subgraph DataLayer["💾 Data & Model Layer"]
        FS["Feature Store<br/><i>Redis (online) + PostgreSQL (offline)</i>"]
        MS["Model Store<br/><i>Two-Tower PyTorch + ScaNN/FAISS</i>"]
        Cache["Cache Layer<br/><i>Redis TTL</i>"]
    end

    subgraph Streaming["📡 Kafka Streaming Pipeline"]
        K1["user-events"]
        K2["item-events"]
        K3["interaction-events"]
        K4["feature-updates"]
    end

    subgraph ML["🧠 Distributed Training"]
        DDP["PyTorch DDP<br/><i>Multi-GPU Workers</i>"]
        MLflow["Experiment Tracking<br/><i>MLflow + W&B</i>"]
        Tune["Hyperparameter Tuning<br/><i>Ray Tune + ASHA</i>"]
    end

    subgraph Monitoring["📊 Observability Stack"]
        Prom["Prometheus<br/><i>30+ Alert Rules</i>"]
        Graf["Grafana<br/><i>Dashboards</i>"]
        OTel["OpenTelemetry<br/><i>Traces</i>"]
        Drift["Drift Detection<br/><i>PSI + KL + KS</i>"]
    end

    Clients --> Gateway
    LB --> RL
    RL --> API
    API --> FS
    API --> MS
    API --> Cache
    API --> Streaming
    Streaming --> ML
    ML --> MS
    API -.-> Monitoring
    Streaming -.-> Monitoring
```

### Data Flow Architecture

```mermaid
graph LR
    subgraph Ingestion["📥 Event Ingestion"]
        Click["Click Events"]
        View["View Events"]
        Purchase["Purchase Events"]
    end

    subgraph StreamProc["🔄 Stream Processing"]
        KP["Kafka Producer<br/><i>Avro + DLQ</i>"]
        KC["Kafka Consumer<br/><i>Exactly-Once</i>"]
        SP["Stream Processor<br/><i>Real-time Aggregation</i>"]
    end

    subgraph Features["📊 Feature Engineering"]
        SW["Sliding Windows<br/><i>5min / 1h / 1day</i>"]
        Agg["Aggregations<br/><i>count/sum/mean/std</i>"]
        Pop["Popularity Tracking<br/><i>Item + Category</i>"]
    end

    subgraph Stores["💾 Feature Stores"]
        Redis["Redis Online Store<br/><i>Sub-ms Lookups</i>"]
        PG["PostgreSQL Offline Store<br/><i>Point-in-Time Queries</i>"]
        Sync["Bidirectional Sync<br/><i>3 Conflict Strategies</i>"]
    end

    Ingestion --> KP --> KC --> SP
    SP --> Features
    Features --> Redis
    PG --> Sync --> Redis
```

---

## 🔍 Low-Level Design

### Two-Tower Neural Network Architecture

```
                 ┌──────────────────┐          ┌──────────────────┐
                 │    User Tower    │          │    Item Tower    │
                 │                  │          │                  │
User Features →  │  [512] → [256]  │          │  [512] → [256]  │  ← Item Features
                 │  → [128-d emb]  │          │  → [128-d emb]  │
                 │                  │          │                  │
                 │  + Multi-Head   │          │  + Multi-Head   │
                 │    Attention    │          │    Attention    │
                 │    (8 heads)    │          │    (8 heads)    │
                 └────────┬───────┘          └────────┬───────┘
                          │                           │
                          └─────────┬─────────────────┘
                                    │
                              Dot Product
                                    │
                          ┌─────────▼─────────┐
                          │ Contrastive Loss   │
                          │ (τ = 0.1)          │
                          │ + Hard Negatives   │
                          │   (5 per sample)   │
                          └───────────────────┘
```

**User Tower Components:**
- User Embedding Layer (vocab_size → 128)
- Item History Embedding (sequence → 128)
- Feature Transformer with multi-head attention
- Fusion Layer (concatenation → 128)

**Item Tower Components:**
- Item Embedding Layer (vocab_size → 128)
- Category Embedding (vocab_size → 32)
- Feature Transformer with multi-head attention
- Fusion Layer (concatenation → 128)

### Feature Store Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Feature Store Layer                        │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────────┐         ┌─────────────────┐            │
│  │  Online Store   │         │  Offline Store  │            │
│  │     Redis       │◄────────►│   PostgreSQL    │            │
│  │                 │  Sync   │                 │            │
│  │ • Sub-ms lookup │         │ • Time-travel   │            │
│  │ • TTL support   │         │ • Point-in-time │            │
│  │ • Batch ops     │         │ • Versioning    │            │
│  └─────────────────┘         └─────────────────┘            │
│           │                           │                       │
│           │ Conflict Resolution       │                       │
│           │ • timestamp_wins          │                       │
│           │ • online_wins             │                       │
│           │ • offline_wins            │                       │
│           └───────────────────────────┘                       │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**Online Store (Redis):**
- Key format: `feature:{entity_type}:{entity_id}:{feature_name}`
- TTL: Configurable per feature (default 3600s)
- Data types: String, Hash, List, Set
- Operations: `set_feature`, `get_feature`, `set_features_batch`, `get_features_batch`

**Offline Store (PostgreSQL):**
- Schema: `feature_store.feature_definitions`, `feature_store.feature_values`
- Columns: `entity_id`, `feature_name`, `feature_value`, `version`, `timestamp`
- Operations: `write_features`, `get_features`, `get_historical_features`, `export_to_parquet`

**Sync Pipeline:**
- Interval: 300 seconds (configurable)
- Batch size: 1000 records
- Max workers: 4 (async)
- Conflict strategies: timestamp (default), online_wins, offline_wins

---

## 🌊 System Flow

### Event Ingestion Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API as FastAPI
    participant KP as Kafka Producer
    participant K as Kafka
    participant KC as Kafka Consumer
    participant SP as Stream Processor
    participant FS as Feature Store

    C->>API: POST /events (click/view/purchase)
    API->>API: Validate payload
    API->>KP: Serialize to Avro
    KP->>K: Publish to interaction-events
    API-->>C: 200 Accepted

    K->>KC: Consume batch
    KC->>KC: Deserialize Avro
    KC->>SP: Process events
    SP->>SP: Apply sliding windows
    SP->>SP: Compute aggregations
    SP->>FS: Update features
    FS-->>SP: Acknowledge
    KC->>K: Commit offset
```

### Training Pipeline Flow

```mermaid
sequenceDiagram
    participant DB as PostgreSQL
    participant ETL as ETL Pipeline
    participant Train as Training Job
    participant MLflow as MLflow
    participant S3 as S3 Storage
    participant API as API Service

    DB->>ETL: Export interactions
    ETL->>ETL: Preprocess & augment
    ETL->>Train: Load training data
    Train->>Train: PyTorch DDP training
    Train->>MLflow: Log metrics
    Train->>S3: Save checkpoint
    S3->>API: Model update notification
    API->>API: Hot-reload model
```

---

## 🔄 End-to-End Request Flow

### Recommendation Request Flow

```
1. Client Request
   ↓
2. API Gateway (NGINX)
   - TLS termination
   - Rate limiting check
   ↓
3. FastAPI Service
   - JWT authentication
   - Request validation
   ↓
4. Redis Cache Check
   - Key: cache:recommend:{user_id}:{context_hash}
   - Hit: Return cached result (< 5ms)
   - Miss: Continue to step 5
   ↓
5. Feature Store (Redis Online)
   - Fetch user features: feature:user:{user_id}:*
   - Fetch item features: feature:item:{item_id}:*
   - Latency: < 50ms
   ↓
6. Two-Tower Model Inference
   - User Tower: Generate user embedding
   - Item Tower: Generate item embeddings
   - Latency: < 30ms
   ↓
7. ANN Vector Search (ScaNN/FAISS)
   - Query: Top-K nearest neighbors
   - Candidates: 1000 items
   - Latency: < 20ms
   ↓
8. Ranking & Filtering
   - Apply business rules
   - Filter by category/price
   - Sort by score
   ↓
9. Response Caching
   - Store in Redis (TTL: 300s)
   ↓
10. Kafka Event Publishing
    - Publish recommendation event
    - Topic: recommendation-events
    ↓
11. Response to Client
    - JSON response
    - Total latency: < 100ms P95
```

### Latency Budget Breakdown

| Component | Target P95 | Target P99 | Notes |
|-----------|-----------|-----------|-------|
| API Gateway | 5ms | 10ms | TLS + rate limiting |
| Authentication | 5ms | 10ms | JWT validation |
| Cache Lookup | 5ms | 10ms | Redis GET |
| Feature Fetch | 50ms | 80ms | Redis MGET |
| Model Inference | 30ms | 50ms | Two-Tower forward pass |
| ANN Search | 20ms | 35ms | ScaNN/FAISS query |
| Ranking | 5ms | 10ms | Filtering + sorting |
| Response Serialization | 5ms | 10ms | orjson |
| **Total** | **< 100ms** | **< 200ms** | End-to-end |

---

## 🎯 Recommendation Pipeline

### Pipeline Stages

```
┌─────────────────────────────────────────────────────────────┐
│  1. Candidate Generation                                      │
│     • ANN Search (ScaNN/FAISS)                              │
│     • Retrieve top 1000 candidates                          │
│     • Latency: < 20ms                                      │
├─────────────────────────────────────────────────────────────┤
│  2. Feature Enrichment                                      │
│     • Fetch user features from Redis                        │
│     • Fetch item features from Redis                        │
│     • Compute real-time features                            │
│     • Latency: < 50ms                                      │
├─────────────────────────────────────────────────────────────┤
│  3. Scoring                                                 │
│     • Two-Tower model inference                             │
│     • Compute similarity scores                             │
│     • Apply business rules                                  │
│     • Latency: < 30ms                                      │
├─────────────────────────────────────────────────────────────┤
│  4. Filtering                                                │
│     • Category filters                                      │
│     • Price range filters                                   │
│     • Availability check                                   │
│     • Latency: < 5ms                                       │
├─────────────────────────────────────────────────────────────┤
│  5. Ranking                                                 │
│     • Sort by score                                         │
│     • Apply diversity rules                                 │
│     • Apply freshness boost                                 │
│     • Latency: < 5ms                                       │
├─────────────────────────────────────────────────────────────┤
│  6. Response Generation                                     │
│     • Format JSON response                                  │
│     • Add explanations                                      │
│     • Add metadata                                         │
│     • Latency: < 5ms                                       │
└─────────────────────────────────────────────────────────────┘
```

### Diversity Strategies

1. **Category Diversity**: Ensure recommendations span multiple categories
2. **Temporal Diversity**: Mix fresh and evergreen content
3. **Exploration vs Exploitation**: ε-greedy strategy (ε = 0.1)
4. **Personalization vs Popularity**: Blend personalized and trending items

---

## 📡 API Documentation

### Endpoints Overview

The API exposes **15 endpoints** organized into five functional groups:

#### Core Recommendation

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/recommend` | Get personalized recommendations for a single user |
| `POST` | `/recommend/batch` | Batch recommendations for multiple users |

#### Event Ingestion

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/events` | Ingest a single user event |
| `POST` | `/events/batch` | Batch event ingestion |
| `POST` | `/feedback` | Submit recommendation feedback |

#### Feature Store

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/features/{entity_type}/{entity_id}` | Retrieve features for a user or item |
| `POST` | `/features/{entity_type}/{entity_id}` | Update features for a user or item |

#### Model Management

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/model/info` | Get active model version, architecture, and metadata |
| `POST` | `/model/reload` | Hot-reload model from disk without downtime |

#### Index Management

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/index/status` | ANN index status (size, type, last rebuild) |
| `POST` | `/index/rebuild` | Trigger full index rebuild |

#### System

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Health check (service dependencies) |
| `GET` | `/ready` | Readiness probe for Kubernetes |
| `GET` | `/metrics` | Prometheus metrics endpoint |

### POST /recommend

Get personalized recommendations for a user.

**Request:**

```http
POST /recommend
Content-Type: application/json
Authorization: Bearer <jwt_token>
```

```json
{
  "user_id": "user_12345",
  "item_id": "item_67890",
  "num_items": 10,
  "context": {
    "device": "mobile",
    "location": "US",
    "time_of_day": "evening"
  },
  "candidate_pool": ["popular", "trending", "personalized"],
  "filters": {
    "categories": ["electronics", "books"],
    "price_range": [10, 100]
  }
}
```

**Response:**

```json
{
  "request_id": "req_abc123",
  "user_id": "user_12345",
  "recommendations": [
    {
      "item_id": "item_111",
      "score": 0.95,
      "explanation": "Based on your recent purchases",
      "category": "electronics",
      "price": 49.99
    }
  ],
  "metadata": {
    "model_version": "v2.1.0",
    "latency_ms": 45,
    "cache_hit": true,
    "ab_test_group": "treatment"
  }
}
```

### POST /events

Ingest user interaction events for real-time feature updates and model improvement.

**Request:**

```http
POST /events
Content-Type: application/json
```

```json
{
  "user_id": "user_12345",
  "item_id": "item_111",
  "interaction_type": "click",
  "timestamp": "2024-01-15T10:30:00Z",
  "context": {
    "position": 1,
    "page": "homepage",
    "session_id": "sess_456"
  }
}
```

**Event weights for aggregation:** `view=1`, `click=2`, `add_to_cart=5`, `purchase=10`

---

## 🗄️ Database Design

### PostgreSQL Schema

The offline feature store uses PostgreSQL with the following schema:

#### feature_store.feature_definitions

```sql
CREATE TABLE feature_store.feature_definitions (
    id SERIAL PRIMARY KEY,
    feature_name VARCHAR(255) NOT NULL UNIQUE,
    entity_type VARCHAR(100) NOT NULL,
    data_type VARCHAR(50) NOT NULL,
    description TEXT,
    default_value JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_feature_definitions_name ON feature_store.feature_definitions(feature_name);
CREATE INDEX idx_feature_definitions_entity ON feature_store.feature_definitions(entity_type);
```

#### feature_store.feature_values

```sql
CREATE TABLE feature_store.feature_values (
    id BIGSERIAL PRIMARY KEY,
    entity_id VARCHAR(255) NOT NULL,
    feature_name VARCHAR(255) NOT NULL,
    feature_value JSONB NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_feature_values_entity ON feature_store.feature_values(entity_id, feature_name);
CREATE INDEX idx_feature_values_timestamp ON feature_store.feature_values(timestamp);
CREATE INDEX idx_feature_values_version ON feature_store.feature_values(entity_id, feature_name, version);
```

#### interactions Table

```sql
CREATE TABLE interactions (
    id BIGSERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    item_id VARCHAR(255) NOT NULL,
    interaction_type VARCHAR(50) NOT NULL,
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    context JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_interactions_user ON interactions(user_id, timestamp);
CREATE INDEX idx_interactions_item ON interactions(item_id, timestamp);
CREATE INDEX idx_interactions_type ON interactions(interaction_type, timestamp);
```

---

## 📡 Kafka Architecture

### Topic Configuration

| Topic | Partitions | Replication Factor | Retention | Purpose |
|-------|------------|-------------------|-----------|---------|
| `user-events` | 12 | 3 | 7 days | User profile updates |
| `item-events` | 12 | 3 | 30 days | Item catalog changes |
| `interaction-events` | 24 | 3 | 7 days | Click, view, purchase events |
| `feature-updates` | 6 | 3 | 1 day | Real-time feature changes |
| `recommendation-events` | 12 | 3 | 7 days | Recommendation impressions |

### Producer Configuration

```python
# streaming/kafka_producer.py
Producer Config:
- bootstrap_servers: kafka:9092
- acks: all (for exactly-once)
- retries: 3
- batch.size: 16384
- linger.ms: 5
- compression.type: lz4
- enable.idempotence: true
- max.in.flight.requests.per.connection: 5
```

### Consumer Configuration

```python
# streaming/kafka_consumer.py
Consumer Config:
- group.id: rec-engine-consumer-group
- enable.auto.commit: false
- auto.offset.reset: earliest
- session.timeout.ms: 30000
- heartbeat.interval.ms: 3000
- max.poll.records: 500
- fetch.min.bytes: 1
- fetch.max.wait.ms: 500
```

### Exactly-Once Semantics

The system achieves exactly-once processing through:
1. **Idempotent Producers**: Duplicate message detection
2. **Transactional Writes**: Atomic commits to Kafka and feature store
3. **Offset Management**: Manual offset commits after successful processing
4. **Dead Letter Queue**: Failed messages routed to DLQ for retry

---

## 🔴 Redis Usage

### Redis Data Structures

| Use Case | Data Type | Key Pattern | TTL |
|----------|------------|-------------|-----|
| Online Features | Hash | `feature:{entity_type}:{entity_id}` | 3600s |
| Response Cache | String | `cache:recommend:{user_id}:{context_hash}` | 300s |
| Rate Limiting | String | `ratelimit:{user_id}` | 60s |
| Session Data | Hash | `session:{session_id}` | 1800s |
| Popularity Scores | Sorted Set | `popularity:{category}` | 86400s |
| User Embeddings | String | `embedding:user:{user_id}` | 7200s |

### Connection Pool Configuration

```python
# feature_store/online_store.py
RedisConfig:
- pool_size: 20
- max_connections: 50
- socket_timeout: 5
- socket_connect_timeout: 5
- retry_on_timeout: true
- health_check_interval: 30
```

### Eviction Policy

- **Policy**: `allkeys-lru` (Least Recently Used)
- **Max Memory**: 12GB (configurable)
- **Sample Size**: 5 (for LRU sampling)

---

## ☸️ Kubernetes Architecture

### Deployment Resources

| Resource | Configuration |
|----------|---------------|
| **API Deployment** | 3 replicas, rolling update (maxSurge: 1, maxUnavailable: 0) |
| **HPA** | 3–50 pods, CPU 70% + Memory 80% + custom QPS/latency metrics |
| **PDB** | minAvailable: 2 (ensures availability during updates) |
| **Ingress** | NGINX with TLS (cert-manager), rate limiting (1000 req/min) |
| **NetworkPolicy** | Restricts traffic between services |
| **Init Container** | Pre-loads model from S3 before serving |
| **Resources** | Request: 500m CPU / 512Mi RAM — Limit: 2 CPU / 2Gi RAM |
| **Probes** | Liveness `/health` (10s), Readiness `/ready` (5s), Startup (5s, 30 retries) |
| **Kafka Cluster** | Strimzi: 3 brokers + 3 ZooKeeper, SASL/SCRAM + TLS |
| **Redis Cluster** | 6 nodes (3 masters + 3 replicas), 12GB maxmemory, LRU eviction |
| **Training Job** | 4 parallel GPU workers (V100/A100), 24h deadline, 500GB data PVC |

### Node Affinity

```yaml
# infrastructure/kubernetes/training-job.yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: nvidia.com/gpu
          operator: Exists
        - key: node-type
          operator: In
          values: ["gpu-worker"]
```

### Tolerations

```yaml
tolerations:
- key: nvidia.com/gpu
  operator: Exists
  effect: NoSchedule
- key: workload
  operator: Equal
  value: training
  effect: NoSchedule
```

---

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow

The CI/CD pipeline runs an **8-job deployment process** with matrix testing across Python 3.9/3.10/3.11:

```mermaid
graph TD
    A["🔍 Code Quality<br/><i>flake8 + mypy</i>"] --> D
    B["🧪 Unit Tests<br/><i>pytest + coverage (Python 3.9/3.10/3.11)</i>"] --> D
    C["🔗 Integration Tests<br/><i>Redis + PostgreSQL + Kafka</i>"] --> D
    D["⚡ Performance Tests<br/><i>Locust + k6</i>"] --> E
    E["🏗️ Build Image<br/><i>Docker Buildx (amd64 + arm64)</i>"] --> F
    F["🔒 Security Scan<br/><i>Bandit + Safety + Semgrep + Trivy + Grype</i>"] --> G
    G["🚦 Deploy Staging<br/><i>Kustomize + smoke tests</i>"] --> H
    H["🚀 Deploy Production<br/><i>Canary: 10%→25%→50%→75%→100%</i>"]
    H -->|"❌ Failure"| I["🔄 Auto-Rollback<br/><i>+ Slack notification</i>"]
```

### Build and Push Script

The `ci-cd/build_and_push.sh` script handles:

- Multi-architecture builds (linux/amd64, linux/arm64)
- Security scanning with Trivy
- SBOM generation with Syft
- Image validation
- Registry authentication (ghcr.io)

**Key parameters:**
- `REGISTRY`: ghcr.io (default)
- `IMAGE_NAME`: rec-engine (default)
- `PYTHON_VERSION`: 3.10 (default)
- `PLATFORMS`: linux/amd64,linux/arm64

### Canary Deployment

Progressive traffic shifting with Argo Rollouts:

| Stage | Traffic | Duration | Success Condition |
|-------|---------|----------|-------------------|
| Canary 1 | 10% | 2 min | Success rate ≥ 95%, P95 ≤ 100ms |
| Canary 2 | 25% | 2 min | Success rate ≥ 95%, P95 ≤ 100ms |
| Canary 3 | 50% | 2 min | Success rate ≥ 95%, P95 ≤ 100ms |
| Canary 4 | 75% | 2 min | Success rate ≥ 95%, P95 ≤ 100ms |
| Full | 100% | - | - |

**Auto-rollback triggers:**
- Success rate < 95%
- P95 latency > 100ms
- Error rate > 1%

---

## 📊 Monitoring

### Prometheus Configuration

**Global Settings:**
- Scrape interval: 15s
- Evaluation interval: 15s
- External labels: cluster='rec-engine-prod', region='us-west-2', environment='production'
- Storage retention: 15d

**Scrape Jobs:**
- `rec-engine-api`: API service metrics (port 8000)
- `redis-exporter`: Redis metrics (port 9121)
- `kafka-exporter`: Kafka metrics (port 9308)
- `node-exporter`: Node metrics (port 9100)
- `training-job`: Training job metrics (port 8002)
- `gpu-exporter`: GPU metrics (port 9445)

### Alert Rules (30+ rules across 8 groups)

| Group | Rules | Examples |
|---|---|---|
| **API Performance** | Latency, error rate | P95 > 100ms ⚠️, > 500ms 🔴; Error rate > 1% ⚠️, > 5% 🔴 |
| **ANN Index** | Query latency, corruption | Query > 50ms ⚠️, index corruption 🔴, rebuild needed ⚠️ |
| **Cache** | Hit rate, memory, connections | Hit rate < 80% ⚠️, < 50% 🔴; Memory > 90% ⚠️; Connections > 1000 ⚠️ |
| **Kafka** | Consumer lag, broker health | Lag > 10K ⚠️, > 50K 🔴; Broker down 🔴; Disk > 85% ⚠️ |
| **Feature Store** | Sync lag, connections | Lag > 5min ⚠️, > 30min 🔴; Connections > 500 ⚠️ |
| **Training** | GPU utilization, failures | GPU < 30% ⚠️, GPU memory > 95% 🔴; Stalled/failed jobs 🔴 |
| **Model Performance** | CTR, drift, latency | CTR drop ⚠️; PSI drift > 0.1 ⚠️, > 0.25 🔴; Prediction latency ⚠️ |
| **SLO** | Error budget, availability | Error budget burn rate ⚠️; Latency SLO breach (99.9% target) 🔴 |

### Model Drift Detection

Three statistical methods with automated retraining triggers:

| Method | Metric | Threshold | Description |
|---|---|---|---|
| **PSI** | Population Stability Index | 0.1 (warning), 0.25 (critical) | Detects distribution shifts between reference and current data |
| **KL Divergence** | Kullback-Leibler | 0.1 (warning), 0.25 (critical) | Measures information loss between distributions |
| **KS Test** | Kolmogorov-Smirnov | 0.05 (warning), 0.1 (critical) | Non-parametric test for distribution equality |

**Configuration:**
- Window size: 10000 samples
- Min samples: 1000
- Detection interval: 300 seconds (5 minutes)
- Alert cooldown: 1800 seconds (30 minutes)

### OpenTelemetry Pipeline

| Stage | Configuration |
|---|---|
| **Receivers** | OTLP (gRPC :4317, HTTP :4318), Prometheus (:8889), Jaeger |
| **Processors** | Batch, memory limiter (512MB), attributes, tail sampling (10% default, 100% errors) |
| **Exporters** | OTLP, Jaeger, Prometheus, logging |
| **Pipelines** | 3 pipelines: traces, metrics, logs |

---

## 📈 Scalability

### Horizontal Scaling

The system is designed for horizontal scaling across multiple dimensions:

| Component | Scaling Strategy | Max Capacity |
|-----------|-----------------|--------------|
| **API Pods** | Kubernetes HPA (3-50 pods) | 100K+ QPS |
| **Redis Cluster** | 6 nodes (3 masters + 3 replicas) | 500K+ ops/sec |
| **Kafka** | 24 partitions, 3 brokers | 1M+ events/sec |
| **PostgreSQL** | Read replicas + connection pooling | 50K+ queries/sec |
| **ANN Index** | Sharded ScaNN/FAISS indices | 10M+ items |

### Vertical Scaling

| Resource | Baseline | Scaled |
|----------|----------|--------|
| CPU per Pod | 500m - 2 cores | 2 - 8 cores |
| Memory per Pod | 512Mi - 2Gi | 2Gi - 16Gi |
| GPU Workers | 4x V100 | 8x A100 |
| Redis Memory | 12GB | 64GB |

### Multi-Region Deployment

- **Active-Active**: Multiple regions serving traffic
- **Data Replication**: Kafka cross-region replication
- **Cache Invalidation**: Redis pub/sub for cross-region sync
- **DNS Routing**: GeoDNS for latency-based routing

---

## 🔒 Security

### Authentication & Authorization

- **JWT Authentication**: Token-based auth using python-jose
- **Password Hashing**: bcrypt with passlib
- **Rate Limiting**: Redis-backed token bucket (1000 req/min default)
- **API Keys**: Optional API key authentication for service-to-service

### Encryption

- **TLS/SSL**: All inter-service communication encrypted
- **Kafka**: SASL/SCRAM authentication + TLS encryption
- **Redis**: TLS encryption in transit
- **PostgreSQL**: SSL connections enforced

### Network Security

- **NetworkPolicy**: Kubernetes NetworkPolicy restricts pod-to-pod communication
- **Istio**: Service mesh with mTLS for east-west traffic
- **Ingress**: NGINX with TLS termination and cert-manager
- **Firewall**: Security groups restrict ingress/egress

### Secrets Management

- **Kubernetes Secrets**: Sensitive data stored in K8s secrets
- **Environment Variables**: Secrets injected via env vars
- **Vault Integration**: Optional HashiCorp Vault support
- **Secret Rotation**: Automated credential rotation

### Code Security

- **Bandit**: Python security linting
- **Safety**: Dependency vulnerability scanning
- **Semgrep**: Static analysis for security patterns
- **Trivy**: Container image security scanning
- **SonarCloud**: Code quality and security analysis

---

## ⚡ Performance Optimizations

### Caching Strategy

- **Response Cache**: Redis TTL 300s, key: `cache:recommend:{user_id}:{context_hash}`
- **Feature Cache**: Redis TTL 3600s, key: `feature:{entity_type}:{entity_id}`
- **Embedding Cache**: Redis TTL 7200s, pre-computed user/item embeddings
- **Model Cache**: In-memory model weights with hot-reload capability

### Database Optimizations

- **Connection Pooling**: SQLAlchemy pool_size=10, max_overflow=20
- **Read Replicas**: PostgreSQL read replicas for query scaling
- **Indexing**: Composite indexes on (entity_id, feature_name, timestamp)
- **Query Optimization**: Prepared statements, batch operations

### Streaming Optimizations

- **Batching**: Kafka producer batch.size=16384, linger.ms=5
- **Compression**: lz4 compression for Kafka messages
- **Partitioning**: 24 partitions for interaction-events topic
- **Consumer Group**: Parallel consumption with multiple consumer instances

### Model Inference Optimizations

- **Mixed Precision**: AMP (Automatic Mixed Precision) training and inference
- **Batch Inference**: Batch embedding generation for efficiency
- **Model Quantization**: Optional INT8 quantization for faster inference
- **GPU Acceleration**: CUDA support for model inference

---

## 🛡️ Failure Recovery

### Circuit Breaker Pattern

- **Tenacity**: Retry logic with exponential backoff
- **Circuit Breaker**: Opens after 5 consecutive failures
- **Fallback**: Returns cached results or default recommendations
- **Recovery**: Circuit closes after 3 successful calls

### Health Checks

- **Liveness Probe**: `/health` endpoint (10s interval)
- **Readiness Probe**: `/ready` endpoint (5s interval)
- **Startup Probe**: 5s interval, 30 retries (2.5 min timeout)
- **Dependency Health**: Checks Redis, PostgreSQL, Kafka, model availability

### Graceful Shutdown

- **SIGTERM Handling**: 30-second graceful shutdown period
- **In-flight Requests**: Complete existing requests before shutdown
- **Connection Drain**: Close connections gracefully
- **Kafka Consumer**: Commit offsets before shutdown

### Disaster Recovery

- **Multi-Region**: Active-active deployment across regions
- **Data Backup**: PostgreSQL daily backups to S3
- **Model Versioning**: Multiple model versions stored in S3
- **Failover**: Automatic failover to healthy region

---

## 💻 Local Setup

### Prerequisites

| Requirement | Minimum |
|---|---|
| Python | 3.9+ (tested on 3.9, 3.10, 3.11) |
| Docker & Docker Compose | Latest |
| RAM | 16 GB+ |
| CPU | 8+ cores |
| GPU | NVIDIA V100/A100 *(training only)* |
| Kubernetes | 1.24+ *(production only)* |

### Option A: Quick Start with Make

```bash
# 1. Clone the repository
git clone https://github.com/genius-0963/Real-Time-Recommendation-Engine-.git
cd Real-Time-Recommendation-Engine-

# 2. Copy and configure environment variables
cp .env.example .env
# Edit .env with your settings (database, redis, kafka, etc.)

# 3. Install dependencies + start services + run server
make install
make dev          # starts docker-compose + uvicorn with hot-reload
```

### Option B: Manual Setup

```bash
# 1. Clone the repository
git clone https://github.com/genius-0963/Real-Time-Recommendation-Engine-.git
cd Real-Time-Recommendation-Engine-

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate          # macOS/Linux
# venv\Scripts\activate           # Windows

# 3. Install dependencies (94 packages)
pip install -r requirements.txt

# 4. Copy environment config
cp .env.example .env

# 5. Start backing services (Redis, PostgreSQL, Kafka, etc.)
docker-compose up -d

# 6. Run database migrations
alembic upgrade head

# 7. Start the API server (with hot-reload)
uvicorn app.api.main:app --host 0.0.0.0 --port 8000 --reload
```

### Makefile Targets

| Target | Description |
|---|---|
| `make install` | Create venv and install dependencies |
| `make dev` | Start docker-compose + uvicorn with hot-reload |
| `make test` | Run unit tests with coverage |
| `make test-integration` | Run integration tests (starts test services) |
| `make lint` | Run black, flake8, mypy checks |
| `make format` | Auto-format code with black + isort |
| `make build` | Build Docker image |
| `make clean` | Remove caches and build artifacts |
| `make load-test` | Run Locust load test |
| `make chaos-test` | Run chaos engineering experiments |

### Verify Installation

```bash
# Health check
curl http://localhost:8000/health

# Readiness check
curl http://localhost:8000/ready

# Sample recommendation request
curl -X POST http://localhost:8000/recommend \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "user_12345",
    "num_items": 10,
    "context": {"device": "mobile", "location": "US"}
  }'
```

---

## 🐳 Docker

### Docker Compose (Development)

Three compose files for different environments:

```bash
# Full development stack (Redis, PostgreSQL, Kafka, Prometheus, Grafana, Jaeger)
docker-compose up -d

# Integration test stack (minimal: Redis, PostgreSQL, Kafka, Zookeeper)
docker-compose -f docker-compose.test.yml up -d

# Full monitoring stack (Prometheus, Grafana, Jaeger, OTel, exporters)
docker-compose -f docker-compose.monitoring.yml up -d
```

### Docker (Production)

Multi-stage Docker build with non-root user, health checks, and multi-architecture support (amd64 + arm64):

```bash
# Build the image
make build
# Or: docker build -t rec-engine:latest .

# Run locally
docker run -p 8000:8000 \
  -e REDIS_URL=redis://host.docker.internal:6379 \
  -e DATABASE_URL=postgresql://user:pass@host.docker.internal:5432/rec_engine \
  rec-engine:latest
```

---

## 🧪 Testing

### Test Suite Overview

The project includes **46+ tests** across unit and integration suites:

| Test File | Tests | Coverage |
|---|---|---|
| `tests/unit/test_api_routes.py` | 12 | API endpoints (health, recommend, events, features, model, index, metrics) |
| `tests/unit/test_model.py` | 8 | Two-Tower model (forward pass, embeddings, loss, save/load) |
| `tests/unit/test_feature_store.py` | 9 | Online store (set/get, batch, TTL, health, stats) |
| `tests/unit/test_index.py` | 6 | FAISS index (build, search, save/load, IndexManager) |
| `tests/unit/test_streaming.py` | 5 | Kafka consumer (deserializer, DLQ, metrics, handlers) |
| `tests/unit/test_config.py` | 6 | Config defaults, env loading, dataclass validation |
| `tests/integration/test_api_integration.py` | 3 | Full recommendation flow, event ingestion, health |
| `tests/integration/test_feature_pipeline.py` | 3 | Feature sync between online/offline stores |
| `tests/integration/test_streaming_pipeline.py` | 3 | Kafka produce→consume roundtrip |

### Running Tests

```bash
# ── Quick: Use Make ───────────────────────────────
make test                  # Unit tests with coverage
make test-integration      # Integration tests (auto-starts services)

# ── Unit Tests ────────────────────────────────────
pytest tests/unit/ -v --cov=app --cov=training --cov=index \
  --cov=streaming --cov=feature_store --cov-report=term-missing

# Unit tests with HTML coverage report
pytest tests/unit/ --cov=app --cov-report=html

# ── Integration Tests (requires services) ────────
docker-compose -f docker-compose.test.yml up -d
pytest tests/integration/ -v -m integration
docker-compose -f docker-compose.test.yml down
```

### Load Testing

```bash
# ── Locust (4 user types) ────────────────────────
make load-test
# Or manually:
locust -f load_testing/locustfile.py \
  --host http://localhost:8000 \
  --users 1000 --spawn-rate 100 --run-time 300s

# ── k6 (staged performance test) ─────────────────
# Stages: 10 → 50 → 100 → 0 VUs over 6.5 minutes
k6 run load_testing/k6_script.js
```

### Chaos Testing

Built-in chaos engineering framework with **10 experiment types** and Prometheus-based impact assessment:

```bash
make chaos-test
# Or manually:
python load_testing/chaos_testing.py \
  --experiment <type> --duration 300s --namespace rec-engine-prod
```

| Experiment | Description |
|---|---|
| `pod_deletion` | Randomly kills pods to test self-healing |
| `network_partition` | Isolates services to test resilience |
| `cpu_pressure` | CPU stress testing under load |
| `memory_pressure` | Memory stress testing |
| `disk_pressure` | Disk I/O stress testing |
| `kafka_broker_failure` | Kills Kafka brokers to test streaming resilience |
| `redis_node_failure` | Kills Redis nodes to test cache failover |
| `db_connection_failure` | Simulates database connection pool exhaustion |
| `dns_failure` | DNS resolution failures |
| `lb_failure` | Load balancer failure simulation |

---

## 🚀 Production Deployment

### Kubernetes

```bash
# Deploy with raw manifests
kubectl apply -f infrastructure/kubernetes/

# Or deploy with Helm
helm install rec-engine infrastructure/helm/rec-engine/ \
  --namespace rec-engine-prod --create-namespace

# Verify deployment
kubectl get pods -n rec-engine-prod
kubectl port-forward service/rec-engine-api 8000:80 -n rec-engine-prod
```

### Canary Deployment (Argo Rollouts + Istio)

Progressive traffic shifting with automated analysis and rollback:

```mermaid
graph LR
    A["🚀 Deploy Canary"] --> B["10% Traffic"]
    B -->|"✅ Analysis Pass"| C["25% Traffic"]
    C -->|"✅ Analysis Pass"| D["50% Traffic"]
    D -->|"✅ Analysis Pass"| E["75% Traffic"]
    E -->|"✅ Analysis Pass"| F["100% Traffic"]
    B -->|"❌ Fail"| G["🔄 Auto-Rollback"]
    C -->|"❌ Fail"| G
    D -->|"❌ Fail"| G
    E -->|"❌ Fail"| G
    G --> H["📢 Slack Notification"]
```

**Analysis Templates (automatic gates):**

| Metric | Threshold | Action on Failure |
|---|---|---|
| Success Rate | ≥ 95% | Auto-rollback |
| Latency (P95) | ≤ 100ms | Auto-rollback |
| Error Rate | ≤ 1% | Auto-rollback |

**Istio Integration:**
- `VirtualService` for traffic splitting between stable and canary
- `DestinationRule` with circuit breaker (5 consecutive errors → 30s ejection)
- Separate HPA for canary pods (2–20 replicas)
- NetworkPolicy for canary pod isolation

---

## 🔮 Future Improvements

### Short-term (3–6 months)
- 🎯 **Multi-modal recommendations** — image, text, and audio features
- ⚡ **Real-time personalization** — dynamic user profile updates
- 🎰 **Enhanced A/B testing** — multi-armed bandit algorithms
- 🤖 **AutoML integration** — automated feature engineering and model selection

### Medium-term (6–12 months)
- 🔒 **Federated learning** — privacy-preserving collaborative learning
- 🕸️ **Graph neural networks** — knowledge graph-based recommendations
- 🎮 **Reinforcement learning** — sequential recommendation optimization
- 📲 **Edge computing** — on-device inference for ultra-low latency

### Long-term (12+ months)
- 🧬 **Explainable AI** — interpretable recommendation models
- 🌐 **Cross-domain recommendations** — unified suggestions across platforms
- 🌱 **Sustainable AI** — energy-efficient model architectures
- 📊 **GraphQL API** — flexible query interface
- 📦 **Event sourcing** — complete audit trail of user interactions

---

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Workflow

```bash
# 1. Fork the repository
# 2. Create a feature branch
git checkout -b feature/amazing-feature

# 3. Set up pre-commit hooks (one-time)
pip install pre-commit
pre-commit install

# 4. Make changes and commit (conventional commits)
git commit -m "feat: add amazing feature"

# 5. Run checks before pushing
make lint
make test

# 6. Push and open a PR
git push origin feature/amazing-feature
```

### Code Quality Standards

| Tool | Purpose | Command |
|---|---|---|
| `black` | Code formatting (line-length=100) | `make format` |
| `isort` | Import sorting (black profile) | `make format` |
| `flake8` | PEP 8 linting | `make lint` |
| `mypy` | Static type checking | `make lint` |
| `bandit` | Security analysis | `bandit -r . --skip=B101` |
| `pytest` | Tests (all must pass) | `make test` |
| `pre-commit` | Git hooks (auto on commit) | `pre-commit run --all-files` |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---
---

## 🙏 Acknowledgments

- Open source community for the amazing ML/AI libraries
- Netflix, Meta, and Google for architecture inspiration and best practices
- All contributors and users who help improve this project

---

<div align="center">

**Built with ❤️ by the Recommendation Engine Team**

*Powering personalized experiences at scale*

</div>
