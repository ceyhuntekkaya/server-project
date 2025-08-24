## 10. Proje Teslim Kriterleri

### 10.1 Minimum Viable Product (MVP) Gereksinimler

**Zorunlu Özellikler:**
- ✅ Sesli chat interface (Next.js)
- ✅ Speech-to-text (Whisper API)
- ✅ Text-to-speech yanıtlar
- ✅ Üniversite arama (Elasticsearch)
- ✅ Öğrenci profili analizi (Python + Hugging Face)
- ✅ Akıllı eşleştirme (GPT-4)
- ✅ PostgreSQL veri yönetimi
- ✅ RESTful API (Spring Boot)
- ✅ Python LLM mikro-servis entegrasyonu
- ✅ Docker containerization
- ✅ Circuit breaker ve fallback mekanizmaları
- ✅ Temel güvenlik önlemleri

**Performans Kriterleri:**
- API yanıt süresi < 5 saniye (Python LLM dahil)
- Python LLM service yanıt süresi < 2 saniye
- Ses tanıma doğruluğu > %85
- Elasticsearch sorgu süresi < 500ms
- Sistem uptime > %99
- Concurrent user capacity: 100+
- Python service fallback success rate > %95

### 10.2 Kalite Standartları

**Kod Kalitesi:**
- Test coverage > %80 (Java ve Python)
- SonarQube quality gate: PASS
- Python code quality: flake8, black, isort compliance
- ESLint/Prettier compliance
- Type safety (TypeScript + Python type hints)
- Detailed API documentation

**Güvenlik:**
- OWASP security scan: PASS
- Container security scan: PASS
- Input validation ve sanitization (Java + Python)
- Rate limiting implementation
- Secure credential management
- HTTPS enforcement
- Python service authentication

**Ölçeklenebilirlik:**
- Horizontal scaling support (Java + Python services)
- Database connection pooling
- Redis caching implementation
- Load balancer ready
- GPU resource management
- Auto-scaling configuration
- Monitoring ve alerting

### 10.3 Servis İnterasyon Gereksinimleri

**Java ↔ Python İnterasyon:**
- Circuit breaker implementation
- Retry mechanisms with exponential backoff
- Comprehensive fallback strategies
- Health check endpoints
- Metrics collection
- Error handling ve logging
- Timeout configuration

**Monitoring Gereksinimleri:**
- Python service health monitoring
- Model performance metrics
- GPU utilization tracking
- Inter-service communication metrics
- End-to-end request tracing
- Alert configuration for service## 7. Deployment ve DevOps

### 7.1 CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/ci-cd.yml
name: University Search CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: university-search

jobs:
  test-python-service:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Python 3.11
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    - name: Cache Python dependencies
      uses: actions/cache@v3
      with:
        path: ~/.cache/pip
        key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
    
    - name: Install Python dependencies
      working-directory: ./university-llm-service
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install pytest pytest-asyncio httpx
    
    - name: Run Python tests
      working-directory: ./university-llm-service
      run: |
        pytest tests/ -v --tb=short
        
    - name: Python code quality checks
      working-directory: ./university-llm-service
      run: |
        pip install flake8 black isort
        flake8 app/ --max-line-length=100
        black --check app/
        isort --check-only app/

  test-backend:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: password
          POSTGRES_DB: test_db
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      
      python-llm-mock:
        image: wiremock/wiremock:latest
        ports:
          - 8001:8080

    steps:
    - uses: actions/checkout@v4
    
    - name: Set up JDK 21
      uses: actions/setup-java@v4
      with:
        java-version: '21'
        distribution: 'temurin'
    
    - name: Cache Maven dependencies
      uses: actions/cache@v3
      with:
        path: ~/.m2
        key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
    
    - name: Setup WireMock for Python LLM service
      run: |
        curl -X POST http://localhost:8001/__admin/mappings \
          -H "Content-Type: application/json" \
          -d '{
            "request": {
              "method": "POST",
              "url": "/analyze"
            },
            "response": {
              "status": 200,
              "headers": {
                "Content-Type": "application/json"
              },
              "body": "{\"academic_interests\": [\"test\"], \"confidence_score\": 0.9}"
            }
          }'
    
    - name: Run backend tests
      working-directory: ./university-backend
      env:
        PYTHON_LLM_SERVICE_URL: http://localhost:8001
      run: |
        ./mvnw clean test
        ./mvnw jacoco:report
    
    - name### 5.2 Docker Compose Configuration
```yaml
version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: university-postgres
    environment:
      POSTGRES_DB: university_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-scripts:/docker-entrypoint-initdb.d
    networks:
      - university-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Elasticsearch
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    container_name: university-elasticsearch
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    ports:
      - "9200:9200"
      - "9300:9300"
    volumes:
      - elastic_data:/usr/share/elasticsearch/data
    networks:
      - university-network
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:9200/_cluster/health || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 5

  # Kibana (Optional - for ES management)
  kibana:
    image: docker.elastic.co/kibana/kibana:8.11.0
    container_name: university-kibana
    environment:
      ELASTICSEARCH_HOSTS: http://elasticsearch:9200
    ports:
      - "5601:5601"
    depends_on:
      elasticsearch:
        condition: service_healthy
    networks:
      - university-network

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: university-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - university-network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

  # Python LLM Service
  python-llm-service:
    build:
      context: ./university-llm-service
      dockerfile: Dockerfile
    container_name: university-python-llm
    ports:
      - "8001:8000"
    environment:
      - MODEL_PATH=/app/models/university-advisor-v1
      - LOG_LEVEL=INFO
      - MAX_WORKERS=4
      - CUDA_VISIBLE_DEVICES=0
    volumes:
      - ./models:/app/models:ro
      - ./logs/python-llm:/app/logs
    networks:
      - university-network
    deploy:
      resources:
        limits:
          memory: 4G
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s

  # Spring Boot API
  api:
    build:
      context: ./university-backend
      dockerfile: Dockerfile
    container_name: university-api
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: university_db
      DB_USERNAME: postgres
      DB_PASSWORD: password
      ELASTICSEARCH_HOST: elasticsearch
      ELASTICSEARCH_PORT: 9200
      REDIS_HOST: redis
      REDIS_PORT: 6379
      PYTHON_LLM_SERVICE_URL: http://python-llm-service:8000
      OPENAI_API_KEY: ${OPENAI_API_KEY}
      SPRING_PROFILES_ACTIVE: docker
    ports:
      - "8080:8080"
    depends_on:
      postgres:
        condition: service_healthy
      elasticsearch:
        condition: service_healthy
      redis:
        condition: service_healthy
      python-llm-service:
        condition: service_healthy
    volumes:
      - ./storage:/app/storage
      - ./logs/api:/app/logs
    networks:
      - university-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s

  # Next.js Frontend
  frontend:
    build:
      context: ./university-frontend
      dockerfile: Dockerfile
    container_name: university-frontend
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:8080
      NODE_ENV: production
    ports:
      - "3000:3000"
    depends_on:
      api:
        condition: service_healthy
    networks:
      - university-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Monitoring - Prometheus
  prometheus:
    image: prom/prometheus:latest
    container_name: university-prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=200h'
      - '--web.enable-lifecycle'
    networks:
      - university-network

  # Monitoring - Grafana
  grafana:
    image: grafana/grafana:latest
    container_name: university-grafana
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources
    networks:
      - university-network

volumes:
  postgres_data:
  elastic_data:
  redis_data:
  prometheus_data:
  grafana_data:

networks:
  university-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

### 5.3 Dockerfile - Python LLM Service
```dockerfile
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    g++ \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY app/ ./app/
COPY models/ ./models/

# Create non-root user
RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app && \
    mkdir -p /app/logs && \
    chown -R appuser:appuser /app/logs

USER appuser

# Expose port
EXPOSE 8000

# Set environment variables
ENV PYTHONPATH=/app
ENV MODEL_PATH=/app/models/university-advisor-v1
ENV LOG_LEVEL=INFO

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1

# Run application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "1"]
```

### 5.4 Requirements.txt for Python Service
```txt
# FastAPI and ASGI server
fastapi==0.104.1
uvicorn[standard]==0.24.0

# Machine Learning
transformers==4.35.2
torch==2.1.0
tokenizers==0.15.0
accelerate==0.24.1
safetensors==0.4.0

# Data processing
numpy==1.24.3
pandas==2.1.3

# API and validation
pydantic==2.5.0
python-multipart==0.0.6

# Monitoring and metrics
prometheus-client==0.19.0
prometheus-fastapi-instrumentator==6.1.0

# Utilities
python-dotenv==1.0.0
psutil==5.9.6

# Async support
aiofiles==23.2.1
httpx==0.25.2

# Logging
loguru==0.7.2

# Testing (optional)
pytest==7.4.3
pytest-asyncio==0.21.1
```## 3. Detaylı Servis Tanımları

### 3.1 Frontend - Next.js Application

[Frontend bölümü değişiklik gerektirmiyor - aynı kalıyor]

### 3.2 Backend - Spring Boot Application

[Mevcut Spring Boot yapısına ek olarak Python LLM servisi entegrasyonu]

### 3.3 Python LLM Service - FastAPI Application

#### 3.3.1 Proje Yapısı
```
university-llm-service/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── student_analyzer.py
│   │   ├── schemas.py
│   │   └── model_loader.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── analysis_service.py
│   │   └── preprocessing_service.py
│   ├── utils/
│   │   ├── __init__.py
│   │   # Üniversite Arama Projesi - Detaylı Proje Dökümanı

## 1. Proje Genel Bakış

### 1.1 Proje Tanımı
Sesli chat tabanlı akıllı üniversite önerme sistemi. Kullanıcılar sesli olarak tercihlerini belirtir, sistem LLM tabanlı analiz ile kişiselleştirilmiş üniversite önerileri sunar.

### 1.2 Temel Özellikler
- **Sesli İnterasyon**: Whisper API ile speech-to-text, TTS ile text-to-speech
- **Akıllı Arama**: Elasticsearch tabanlı gelişmiş arama
- **Kişiselleştirilmiş Analiz**: Fine-tuned LLM ile öğrenci profili çıkarımı
- **Eşleştirme Algoritması**: GPT-4 tabanlı üniversite-öğrenci matching
- **Real-time Chat**: Next.js ile responsive chat interface

### 1.3 Teknoloji Stack'i
```
Frontend: Next.js 14, TypeScript, Tailwind CSS, React Query
Backend: Spring Boot 3, Java 21, Maven
LLM Services: Python FastAPI, Hugging Face Transformers
Database: PostgreSQL 15, Elasticsearch 8.x
LLM: OpenAI GPT-4, Custom Fine-tuned Model (HuggingFace), Whisper API
Infrastructure: Docker, Docker Compose, Kubernetes
```

## 2. Sistem Mimarisi

### 2.1 Genel Mimari Diyagramı
```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND LAYER                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Next.js Application                    │   │
│  │  • Voice Input/Output Interface                     │   │
│  │  • Real-time Chat UI                               │   │
│  │  • University Results Display                       │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
                           HTTP/WS
                              │
┌─────────────────────────────────────────────────────────────┐
│                    API GATEWAY LAYER                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │           Spring Boot Application                   │   │
│  │  • REST API Endpoints                              │   │
│  │  • WebSocket for Real-time                         │   │
│  │  • Request/Response Processing                      │   │
│  │  • Service Orchestration                           │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
                          Internal HTTP
                              │
┌─────────────────────────────────────────────────────────────┐
│                   SERVICE LAYER                             │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│ │   Speech    │ │ University  │ │    Python LLM Service  │ │
│ │  Service    │ │   Search    │ │                         │ │
│ │             │ │  Service    │ │• Hugging Face Pipeline  │ │
│ │• Whisper    │ │• Elastic    │ │• Fine-tuned Model       │ │
│ │• TTS        │ │• Postgres   │ │• FastAPI Server         │ │
│ └─────────────┘ └─────────────┘ └─────────────────────────┘ │
│                              │                             │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│ │ Matching    │ │   Cache     │ │      External APIs      │ │
│ │  Service    │ │  Service    │ │                         │ │
│ │             │ │             │ │• OpenAI API             │ │
│ │• GPT-4      │ │• Redis      │ │• TTS Service            │ │
│ │• Algorithm  │ │• Session    │ │• Circuit Breakers       │ │
│ └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    DATA LAYER                               │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│ │ PostgreSQL  │ │Elasticsearch│ │       File Storage      │ │
│ │             │ │             │ │                         │ │
│ │• University │ │• Search     │ │• Audio Files            │ │
│ │• Students   │ │• Indexing   │ │• Model Files            │ │
│ │• Analytics  │ │• Facets     │ │• Logs                   │ │
│ └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Request Flow
```
1. User Speech Input → Frontend (Voice Recording)
2. Audio Data → Speech Service (Whisper API)
3. Transcript → Python LLM Service (Hugging Face Pipeline)
4. Student Profile → University Search Service (Elasticsearch)
5. Search Results + Student Profile → Matching Service (GPT-4)
6. Matched Universities → Response Generation
7. Text Response → Speech Service (TTS)
8. Audio Response → Frontend (Playback)
```

**Detaylı Servis İnteraksiyon Akışı:**
```
┌─────────────┐    HTTP     ┌─────────────┐    HTTP     ┌─────────────┐
│   Next.js   │ ──────────→ │ Spring Boot │ ──────────→ │   Python    │
│  Frontend   │             │ API Gateway │             │ LLM Service │
└─────────────┘             └─────────────┘             └─────────────┘
                                   │                            │
                                   ▼                            ▼
                            ┌─────────────┐            ┌─────────────┐
                            │Elasticsearch│            │ HuggingFace │
                            │   Search    │            │  Pipeline   │
                            └─────────────┘            └─────────────┘
                                   │
                                   ▼
                            ┌─────────────┐
                            │   OpenAI    │
                            │   GPT-4     │
                            └─────────────┘
```

│   ├── utils/
│   │   ├── __init__.py
│   │   ├── text_processing.py
│   │   └── logging_config.py
│   └── config/
│       ├── __init__.py
│       └── settings.py
├── models/  # Fine-tuned model files
│   └── university-advisor-v1/
├── tests/
│   ├── __init__.py
│   ├── test_api.py
│   └── test_analysis.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

#### 3.3.2 FastAPI Application Structure

**Main Application (app/main.py):**
```python
from fastapi import FastAPI, HTTPException, Depends
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from prometheus_fastapi_instrumentator import Instrumentator
import logging
import time
from contextlib import asynccontextmanager

from app.models.schemas import AnalysisRequest, StudentProfile, HealthResponse
from app.services.analysis_service import AnalysisService
from app.config.settings import get_settings
from app.utils.logging_config import setup_logging

# Global variables for model loading
analysis_service = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    global analysis_service
    setup_logging()
    logger = logging.getLogger(__name__)
    
    logger.info("Loading analysis service...")
    analysis_service = AnalysisService()
    await analysis_service.load_model()
    logger.info("Analysis service loaded successfully")
    
    yield
    
    # Shutdown
    logger.info("Shutting down analysis service...")
    if analysis_service:
        await analysis_service.cleanup()

# Create FastAPI app
app = FastAPI(
    title="University LLM Service",
    description="Hugging Face based student analysis service",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc",
    lifespan=lifespan
)

# Middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Configure properly for production
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
app.add_middleware(GZipMiddleware, minimum_size=1000)

# Prometheus metrics
Instrumentator().instrument(app).expose(app)

# Dependency injection
async def get_analysis_service() -> AnalysisService:
    if analysis_service is None:
        raise HTTPException(status_code=503, detail="Analysis service not ready")
    return analysis_service

@app.post("/analyze", response_model=StudentProfile)
async def analyze_student_input(
    request: AnalysisRequest,
    service: AnalysisService = Depends(get_analysis_service)
):
    """Analyze student input text and extract structured profile information."""
    try:
        start_time = time.time()
        
        result = await service.analyze_text(request.text, request.language)
        
        processing_time = time.time() - start_time
        logging.info(f"Analysis completed in {processing_time:.2f} seconds")
        
        return result
        
    except Exception as e:
        logging.error(f"Analysis error: {str(e)}")
        raise HTTPException(status_code=500, detail=f"Analysis failed: {str(e)}")

@app.post("/batch-analyze")
async def batch_analyze_students(
    requests: list[AnalysisRequest],
    service: AnalysisService = Depends(get_analysis_service)
):
    """Batch analyze multiple student inputs."""
    if len(requests) > 10:  # Limit batch size
        raise HTTPException(status_code=400, detail="Batch size limit exceeded (max: 10)")
    
    results = []
    for i, req in enumerate(requests):
        try:
            result = await service.analyze_text(req.text, req.language)
            results.append({"index": i, "success": True, "data": result})
        except Exception as e:
            results.append({"index": i, "success": False, "error": str(e)})
    
    return {"results": results}

@app.get("/health", response_model=HealthResponse)
async def health_check():
    """Health check endpoint."""
    try:
        model_status = analysis_service is not None and analysis_service.is_ready()
        
        return HealthResponse(
            status="healthy" if model_status else "loading",
            model_loaded=model_status,
            service_version="1.0.0",
            timestamp=time.time()
        )
    except Exception as e:
        return HealthResponse(
            status="unhealthy",
            model_loaded=False,
            service_version="1.0.0",
            timestamp=time.time(),
            error=str(e)
        )

@app.get("/metrics/model")
async def get_model_metrics(service: AnalysisService = Depends(get_analysis_service)):
    """Get model performance metrics."""
    return await service.get_metrics()

if __name__ == "__main__":
    import uvicorn
    settings = get_settings()
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

**Pydantic Schemas (app/models/schemas.py):**
```python
from pydantic import BaseModel, Field, validator
from typing import List, Dict, Optional
import time

class AnalysisRequest(BaseModel):
    text: str = Field(..., min_length=1, max_length=5000, description="Student input text")
    language: str = Field(default="tr", description="Language code")
    additional_context: Optional[Dict[str, str]] = Field(default=None)
    
    @validator('text')
    def text_must_not_be_empty(cls, v):
        if not v.strip():
            raise ValueError('Text cannot be empty')
        return v.strip()

class StudentProfile(BaseModel):
    academic_interests: List[str] = Field(default_factory=list)
    preferred_cities: List[str] = Field(default_factory=list)
    university_type: str = Field(default="her ikisi")
    budget_range: str = Field(default="orta")
    score_range: Dict[str, int] = Field(default_factory=lambda: {"min": 300, "max": 600})
    social_preferences: List[str] = Field(default_factory=list)
    career_goals: List[str] = Field(default_factory=list)
    confidence_score: float = Field(default=0.5, ge=0.0, le=1.0)
    
    class Config:
        json_encoders = {
            # Custom encoders if needed
        }

class HealthResponse(BaseModel):
    status: str
    model_loaded: bool
    service_version: str
    timestamp: float
    error: Optional[str] = None

class ModelMetrics(BaseModel):
    total_requests: int
    average_processing_time: float
    success_rate: float
    error_count: int
    memory_usage_mb: float
```

**Analysis Service (app/services/analysis_service.py):**
```python
import asyncio
import logging
import time
import torch
import psutil
from typing import Dict, List, Optional
from transformers import (
    AutoTokenizer, 
    AutoModelForSequenceClassification, 
    pipeline,
    TrainingArguments,
    Trainer
)
from datetime import datetime, timedelta
import re

from app.models.schemas import StudentProfile
from app.services.preprocessing_service import PreprocessingService
from app.config.settings import get_settings

class AnalysisService:
    def __init__(self):
        self.settings = get_settings()
        self.model = None
        self.tokenizer = None
        self.pipeline = None
        self.preprocessing_service = PreprocessingService()
        
        # Metrics
        self.metrics = {
            "total_requests": 0,
            "total_processing_time": 0.0,
            "successful_requests": 0,
            "failed_requests": 0,
            "start_time": time.time()
        }
        
        # Cache for frequent patterns
        self.pattern_cache = {}
        
        self.logger = logging.getLogger(__name__)
    
    async def load_model(self):
        """Load the fine-tuned model and tokenizer."""
        try:
            self.logger.info(f"Loading model from {self.settings.model_path}")
            
            # Load tokenizer
            self.tokenizer = AutoTokenizer.from_pretrained(self.settings.model_path)
            
            # Load model
            self.model = AutoModelForSequenceClassification.from_pretrained(
                self.settings.model_path,
                torch_dtype=torch.float16 if torch.cuda.is_available() else torch.float32,
                device_map="auto" if torch.cuda.is_available() else None
            )
            
            # Create pipeline
            device = 0 if torch.cuda.is_available() else -1
            self.pipeline = pipeline(
                "text-classification",
                model=self.model,
                tokenizer=self.tokenizer,
                device=device,
                return_all_scores=True,
                truncation=True,
                max_length=512
            )
            
            # Warm up model
            await self._warmup_model()
            
            self.logger.info("Model loaded and warmed up successfully")
            
        except Exception as e:
            self.logger.error(f"Failed to load model: {str(e)}")
            raise
    
    async def _warmup_model(self):
        """Warm up the model with dummy input."""
        dummy_texts = [
            "Bilgisayar mühendisliği okumak istiyorum",
            "İstanbul'da tıp fakültesi tercih ederim",
            "Ankara'da devlet üniversitesi arıyorum"
        ]
        
        for text in dummy_texts:
            _ = self.pipeline(text)
        
        self.logger.info("Model warmup completed")
    
    async def analyze_text(self, text: str, language: str = "tr") -> StudentProfile:
        """Analyze student input text and return structured profile."""
        start_time = time.time()
        
        try:
            self.metrics["total_requests"] += 1
            
            # Preprocess text
            cleaned_text = await self.preprocessing_service.clean_text(text, language)
            
            # Run inference
            predictions = await self._run_inference(cleaned_text)
            
            # Extract structured information
            profile = await self._extract_profile(predictions, cleaned_text, text)
            
            # Update metrics
            processing_time = time.time() - start_time
            self.metrics["total_processing_time"] += processing_time
            self.metrics["successful_requests"] += 1
            
            self.logger.debug(f"Analysis completed in {processing_time:.2f}s")
            
            return profile
            
        except Exception as e:
            self.metrics["failed_requests"] += 1
            self.logger.error(f"Analysis failed: {str(e)}")
            raise
    
    async def _run_inference(self, text: str) -> List[Dict]:
        """Run model inference on preprocessed text."""
        try:
            # Check cache first
            text_hash = hash(text)
            if text_hash in self.pattern_cache:
                return self.pattern_cache[text_hash]
            
            # Run inference
            loop = asyncio.get_event_loop()
            predictions = await loop.run_in_executor(None, self.pipeline, text)
            
            # Cache result
            if len(self.pattern_cache) < 1000:  # Limit cache size
                self.pattern_cache[text_hash] = predictions
            
            return predictions
            
        except Exception as e:
            self.logger.error(f"Inference failed: {str(e)}")
            raise
    
    async def _extract_profile(self, predictions: List[Dict], cleaned_text: str, original_text: str) -> StudentProfile:
        """Extract structured profile from model predictions and text analysis."""
        
        # Combine model predictions with rule-based extraction
        academic_interests = self._extract_academic_interests(original_text, predictions)
        preferred_cities = self._extract_cities(original_text)
        university_type = self._extract_university_type(original_text, predictions)
        budget_range = self._extract_budget_range(original_text, predictions)
        score_range = self._extract_score_range(original_text)
        social_preferences = self._extract_social_preferences(original_text)
        career_goals = self._extract_career_goals(original_text)
        confidence_score = self._calculate_confidence(predictions, original_text)
        
        return StudentProfile(
            academic_interests=academic_interests,
            preferred_cities=preferred_cities,
            university_type=university_type,
            budget_range=budget_range,
            score_range=score_range,
            social_preferences=social_preferences,
            career_goals=career_goals,
            confidence_score=confidence_score
        )
    
    def _extract_academic_interests(self, text: str, predictions: List[Dict]) -> List[str]:
        """Extract academic interests from text and predictions."""
        interests = []
        text_lower = text.lower()
        
        # Academic field keywords
        interest_patterns = {
            "bilgisayar mühendisliği": ["bilgisayar", "software", "yazılım", "programming"],
            "elektrik mühendisliği": ["elektrik", "elektronik", "electrical"],
            "makine mühendisliği": ["makine", "mechanical", "otomotiv"],
            "endüstri mühendisliği": ["endüstri", "industrial", "üretim"],
            "tıp": ["tıp", "medicine", "doctor", "hekim", "sağlık"],
            "hukuk": ["hukuk", "law", "avukat", "legal"],
            "işletme": ["işletme", "business", "yönetim", "management"],
            "iktisat": ["iktisat", "economics", "ekonomi"],
            "mimarlık": ["mimarlık", "architecture", "design"],
            "matematik": ["matematik", "mathematics", "statistics"],
            "fizik": ["fizik", "physics"],
            "kimya": ["kimya", "chemistry"],
            "biyoloji": ["biyoloji", "biology", "bio"]
        }
        
        for interest, keywords in interest_patterns.items():
            if any(keyword in text_lower for keyword in keywords):
                interests.append(interest)
        
        return interests if interests else ["genel"]
    
    def _extract_cities(self, text: str) -> List[str]:
        """Extract preferred cities from text."""
        cities = []
        text_lower = text.lower()
        
        city_patterns = {
            "istanbul": ["istanbul", "İstanbul"],
            "ankara": ["ankara", "Ankara"],
            "izmir": ["izmir", "İzmir"],
            "bursa": ["bursa", "Bursa"],
            "antalya": ["antalya", "Antalya"],
            "adana": ["adana", "Adana"],
            "konya": ["konya", "Konya"],
            "gaziantep": ["gaziantep", "Gaziantep"],
            "kayseri": ["kayseri", "Kayseri"],
            "eskişehir": ["eskişehir", "Eskişehir"]
        }
        
        for city, patterns in city_patterns.items():
            if any(pattern in text for pattern in patterns):
                cities.append(city)
        
        return cities if cities else ["herhangi"]
    
    def _extract_university_type(self, text: str, predictions: List[Dict]) -> str:
        """Extract university type preference."""
        text_lower = text.lower()
        
        if "devlet" in text_lower and "özel" not in text_lower:
            return "devlet"
        elif "özel" in text_lower and "devlet" not in text_lower:
            return "özel"
        else:
            return "her ikisi"
    
    def _extract_budget_range(self, text: str, predictions: List[Dict]) -> str:
        """Extract budget range from text."""
        text_lower = text.lower()
        
        high_budget_keywords = ["pahalı", "yüksek", "özel", "premium"]
        low_budget_keywords = ["ucuz", "düşük", "ekonomik", "devlet", "burslu"]
        
        if any(keyword in text_lower for keyword in high_budget_keywords):
            return "yüksek"
        elif any(keyword in text_lower for keyword in low_budget_keywords):
            return "düşük"
        else:
            return "orta"
    
    def _extract_score_range(self, text: str) -> Dict[str, int]:
        """Extract score range from text."""
        # Find numbers that could be scores
        score_pattern = r'\b(\d{3})\b'
        scores = [int(match) for match in re.findall(score_pattern, text)]
        scores = [s for s in scores if 200 <= s <= 600]  # Valid score range
        
        if scores:
            return {"min": min(scores), "max": max(scores)}
        else:
            return {"min": 300, "max": 600}  # Default range
    
    def _extract_social_preferences(self, text: str) -> List[str]:
        """Extract social activity preferences."""
        preferences = []
        text_lower = text.lower()
        
        social_patterns = {
            "spor": ["spor", "futbol", "basketbol", "voleybol", "fitness"],
            "sanat": ["sanat", "müzik", "resim", "tiyatro", "dans"],
            "kulüp": ["kulüp", "dernek", "topluluk", "aktivite"],
            "sosyal": ["sosyal", "arkadaş", "parti", "etkinlik"]
        }
        
        for pref, keywords in social_patterns.items():
            if any(keyword in text_lower for keyword in keywords):
                preferences.append(pref)
        
        return preferences
    
    def _extract_career_goals(self, text: str) -> List[str]:
        """Extract career goals from text."""
        goals = []
        text_lower = text.lower()
        
        career_patterns = {
            "yazılım geliştirici": ["yazılım", "developer", "programmer", "kod"],
            "doktor": ["doktor", "hekim", "tıp", "hasta"],
            "avukat": ["avukat", "hukuk", "mahkeme", "dava"],
            "öğretmen": ["öğretmen", "eğitim", "ders", "okul"],
            "mimar": ["mimar", "tasarım", "bina", "yapı"],
            "mühendis": ["mühendis", "teknik", "proje", "sistem"]
        }
        
        for goal, keywords in career_patterns.items():
            if any(keyword in text_lower for keyword in keywords):
                goals.append(goal)
        
        return goals
    
    def _calculate_confidence(self, predictions: List[Dict], text: str) -> float:
        """Calculate confidence score for the analysis."""
        if not predictions:
            return 0.5
        
        # Base confidence from model predictions
        if predictions and len(predictions) > 0:
            scores = [item.get('score', 0) for item in predictions[0] if isinstance(item, dict)]
            model_confidence = max(scores) if scores else 0.5
        else:
            model_confidence = 0.5
        
        # Text length factor
        text_length_factor = min(len(text.split()) / 20, 1.0)  # More words = higher confidence
        
        # Keyword match factor
        keyword_count = len(re.findall(r'\b(üniversite|okul|eğitim|fakülte|bölüm)\b', text.lower()))
        keyword_factor = min(keyword_count / 3, 1.0)
        
        # Combined confidence
        final_confidence = (model_confidence * 0.6 + 
                          text_length_factor * 0.2 + 
                          keyword_factor * 0.2)
        
        return round(final_confidence, 2)
    
    def is_ready(self) -> bool:
        """Check if the service is ready to handle requests."""
        return self.model is not None and self.pipeline is not None
    
    async def get_metrics(self) -> Dict:
        """Get service performance metrics."""
        uptime = time.time() - self.metrics["start_time"]
        avg_processing_time = (self.metrics["total_processing_time"] / 
                             max(self.metrics["total_requests"], 1))
        success_rate = (self.metrics["successful_requests"] / 
                       max(self.metrics["total_requests"], 1))
        
        # Memory usage
        process = psutil.Process()
        memory_usage = process.memory_info().rss / 1024 / 1024  # MB
        
        return {
            "uptime_seconds": uptime,
            "total_requests": self.metrics["total_requests"],
            "successful_requests": self.metrics["successful_requests"],
            "failed_requests": self.metrics["failed_requests"],
            "average_processing_time": avg_processing_time,
            "success_rate": success_rate,
            "memory_usage_mb": memory_usage,
            "cache_size": len(self.pattern_cache)
        }
    
    async def cleanup(self):
        """Cleanup resources."""
        if torch.cuda.is_available():
            torch.cuda.empty_cache()
        self.logger.info("Service cleanup completed")
```

### 3.4 Data Layer

[Database bölümü aynı kalıyor, sadece monitoring için Python service health check tablosu eklenebilir]
```
university-frontend/
├── src/
│   ├── app/
│   │   ├── chat/
│   │   │   ├── page.tsx
│   │   │   └── components/
│   │   │       ├── VoiceChat.tsx
│   │   │       ├── ChatMessage.tsx
│   │   │       ├── UniversityCard.tsx
│   │   │       └── AudioControls.tsx
│   │   ├── api/
│   │   │   └── chat/
│   │   │       └── route.ts
│   │   ├── globals.css
│   │   └── layout.tsx
│   ├── components/
│   │   ├── ui/
│   │   └── shared/
│   ├── hooks/
│   │   ├── useVoiceRecognition.ts
│   │   ├── useSpeechSynthesis.ts
│   │   └── useChat.ts
│   ├── lib/
│   │   ├── api.ts
│   │   ├── audio.ts
│   │   └── utils.ts
│   └── types/
│       ├── chat.ts
│       ├── university.ts
│       └── api.ts
├── public/
├── package.json
└── tailwind.config.js
```

#### 3.1.2 Ana Bileşenler

**VoiceChat Component:**
```typescript
interface VoiceChatProps {
  onMessageSent: (message: ChatMessage) => void;
  onUniversitiesReceived: (universities: University[]) => void;
}

const VoiceChat: React.FC<VoiceChatProps> = ({
  onMessageSent,
  onUniversitiesReceived
}) => {
  // Voice recording logic
  // API communication
  // Real-time updates
};
```

**Custom Hooks:**
```typescript
// useVoiceRecognition.ts
export const useVoiceRecognition = () => {
  const [isRecording, setIsRecording] = useState(false);
  const [transcript, setTranscript] = useState('');
  
  const startRecording = async () => { /* Implementation */ };
  const stopRecording = async () => { /* Implementation */ };
  
  return { isRecording, transcript, startRecording, stopRecording };
};

// useSpeechSynthesis.ts
export const useSpeechSynthesis = () => {
  const speak = (text: string, voice?: string) => { /* Implementation */ };
  const cancel = () => { /* Implementation */ };
  
  return { speak, cancel };
};

// useChat.ts
export const useChat = () => {
  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  
  const sendMessage = async (content: string) => { /* Implementation */ };
  
  return { messages, isLoading, sendMessage };
};
```

#### 3.1.3 API Routes
```typescript
// app/api/chat/route.ts
export async function POST(request: Request) {
  const { message, audioData } = await request.json();
  
  // Transcript audio if provided
  let transcript = message;
  if (audioData) {
    transcript = await transcribeAudio(audioData);
  }
  
  // Send to backend
  const response = await fetch(`${process.env.BACKEND_URL}/api/chat`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ message: transcript })
  });
  
  const data = await response.json();
  return Response.json(data);
}
```

### 3.2 Backend - Spring Boot Application

#### 3.2.1 Proje Yapısı
```
university-backend/
├── src/main/java/com/university/search/
│   ├── UniversitySearchApplication.java
│   ├── config/
│   │   ├── ElasticsearchConfig.java
│   │   ├── OpenAIConfig.java
│   │   ├── WebSocketConfig.java
│   │   ├── WebClientConfig.java
│   │   └── CorsConfig.java
│   ├── controller/
│   │   ├── ChatController.java
│   │   ├── UniversityController.java
│   │   └── WebSocketController.java
│   ├── service/
│   │   ├── SpeechService.java
│   │   ├── StudentAnalysisService.java
│   │   ├── UniversitySearchService.java
│   │   ├── MatchingService.java
│   │   ├── CacheService.java
│   │   └── ServiceOrchestrator.java
│   ├── client/
│   │   ├── PythonLLMClient.java
│   │   └── OpenAIClient.java
│   ├── model/
│   │   ├── entity/
│   │   │   ├── University.java
│   │   │   ├── Student.java
│   │   │   └── ChatSession.java
│   │   ├── dto/
│   │   │   ├── ChatRequest.java
│   │   │   ├── ChatResponse.java
│   │   │   ├── UniversitySearchRequest.java
│   │   │   ├── StudentProfile.java
│   │   │   ├── LLMAnalysisRequest.java
│   │   │   └── LLMAnalysisResponse.java
│   │   └── elasticsearch/
│   │       └── UniversityDocument.java
│   ├── repository/
│   │   ├── UniversityRepository.java
│   │   ├── StudentRepository.java
│   │   └── elasticsearch/
│   │       └── UniversityElasticsearchRepository.java
│   ├── exception/
│   │   ├── LLMServiceException.java
│   │   └── ServiceUnavailableException.java
│   └── util/
│       ├── AudioUtils.java
│       └── TextProcessingUtils.java
├── src/main/resources/
│   ├── application.yml
│   ├── application-dev.yml
│   ├── application-prod.yml
│   ├── elasticsearch/
│   │   └── mappings/
│   │       └── university-mapping.json
│   └── db/migration/
│       ├── V1__Create_university_table.sql
│       └── V2__Create_student_table.sql
└── pom.xml
```

#### 3.2.2 Ana Controller'lar

**ChatController:**
```java
@RestController
@RequestMapping("/api/chat")
@CrossOrigin(origins = "http://localhost:3000")
public class ChatController {
    
    @Autowired
    private SpeechService speechService;
    
    @Autowired
    private StudentAnalysisService studentAnalysisService;
    
    @Autowired
    private UniversitySearchService universitySearchService;
    
    @Autowired
    private MatchingService matchingService;
    
    @PostMapping
    public ResponseEntity<ChatResponse> processChat(@RequestBody ChatRequest request) {
        try {
            // 1. Transcript audio if provided
            String transcript = request.getMessage();
            if (request.getAudioData() != null) {
                transcript = speechService.transcribeAudio(request.getAudioData());
            }
            
            // 2. Analyze student preferences using Python LLM service
            StudentProfile profile = studentAnalysisService.analyzeStudentInput(transcript);
            
            // 3. Search universities
            List<UniversityDocument> universities = universitySearchService
                .searchUniversities(profile.getPreferences());
            
            // 4. Match and rank universities
            List<University> matchedUniversities = matchingService
                .findBestMatches(profile, universities);
            
            // 5. Generate response
            String responseText = matchingService.generateResponse(profile, matchedUniversities);
            
            // 6. Convert to speech
            String audioUrl = speechService.textToSpeech(responseText);
            
            return ResponseEntity.ok(ChatResponse.builder()
                .message(responseText)
                .audioUrl(audioUrl)
                .universities(matchedUniversities)
                .studentProfile(profile)
                .build());
                
        } catch (Exception e) {
            log.error("Error processing chat request", e);
            return ResponseEntity.status(500)
                .body(ChatResponse.error("İsteğinizi işlerken bir hata oluştu."));
        }
    }
}
```

#### 3.2.3 Servis Katmanı

**SpeechService:**
```java
@Service
public class SpeechService {
    
    @Value("${openai.api.key}")
    private String openAIApiKey;
    
    @Value("${speech.storage.path}")
    private String audioStoragePath;
    
    public String transcribeAudio(String audioBase64) {
        try {
            // Convert base64 to audio file
            byte[] audioBytes = Base64.getDecoder().decode(audioBase64);
            File tempFile = File.createTempFile("audio", ".wav");
            Files.write(tempFile.toPath(), audioBytes);
            
            // Call Whisper API
            OpenAIApi openAIApi = new OpenAIApi(openAIApiKey);
            CreateTranscriptionRequest request = CreateTranscriptionRequest.builder()
                .model("whisper-1")
                .audioFile(tempFile)
                .language("tr")
                .build();
                
            CreateTranscriptionResponse response = openAIApi.createTranscription(request);
            
            // Cleanup
            tempFile.delete();
            
            return response.getText();
            
        } catch (Exception e) {
            log.error("Error transcribing audio", e);
            throw new RuntimeException("Ses dönüştürme hatası", e);
        }
    }
    
    public String textToSpeech(String text) {
        try {
            // Call TTS API (OpenAI TTS or alternative)
            OpenAIApi openAIApi = new OpenAIApi(openAIApiKey);
            CreateSpeechRequest request = CreateSpeechRequest.builder()
                .model("tts-1")
                .voice("nova")
                .input(text)
                .build();
                
            byte[] audioData = openAIApi.createSpeech(request);
            
            // Save audio file
            String fileName = UUID.randomUUID().toString() + ".mp3";
            Path audioPath = Paths.get(audioStoragePath, fileName);
            Files.write(audioPath, audioData);
            
            return "/api/audio/" + fileName;
            
        } catch (Exception e) {
            log.error("Error generating speech", e);
            throw new RuntimeException("Ses üretme hatası", e);
        }
    }
}
```

**StudentAnalysisService (Updated for Python Integration):**
```java
@Service
public class StudentAnalysisService {
    
    private final PythonLLMClient pythonLLMClient;
    
    @Autowired
    public StudentAnalysisService(PythonLLMClient pythonLLMClient) {
        this.pythonLLMClient = pythonLLMClient;
    }
    
    @CircuitBreaker(name = "python-llm-service", fallbackMethod = "fallbackAnalysis")
    @Retryable(value = {Exception.class}, maxAttempts = 3, backoff = @Backoff(delay = 1000))
    public StudentProfile analyzeStudentInput(String input) {
        try {
            LLMAnalysisRequest request = LLMAnalysisRequest.builder()
                .text(input)
                .language("tr")
                .build();
            
            return pythonLLMClient.analyzeStudent(request);
            
        } catch (Exception e) {
            log.error("Error analyzing student input", e);
            throw new LLMServiceException("Student analysis failed", e);
        }
    }
    
    public StudentProfile fallbackAnalysis(String input, Exception ex) {
        log.warn("Using fallback analysis due to: {}", ex.getMessage());
        
        // Simple rule-based fallback when Python service is unavailable
        return StudentProfile.builder()
            .academicInterests(extractSimpleInterests(input))
            .preferredCities(extractSimpleCities(input))
            .universityType(extractUniversityType(input))
            .budgetRange("orta")
            .scoreRange(Map.of("min", 300, "max", 600))
            .socialPreferences(List.of())
            .careerGoals(List.of())
            .confidenceScore(0.3) // Low confidence for fallback
            .build();
    }
    
    private List<String> extractSimpleInterests(String input) {
        String lowerInput = input.toLowerCase();
        List<String> interests = new ArrayList<>();
        
        if (lowerInput.contains("mühendislik") || lowerInput.contains("engineering")) {
            interests.add("mühendislik");
        }
        if (lowerInput.contains("tıp") || lowerInput.contains("medicine")) {
            interests.add("tıp");
        }
        if (lowerInput.contains("hukuk") || lowerInput.contains("law")) {
            interests.add("hukuk");
        }
        
        return interests.isEmpty() ? List.of("genel") : interests;
    }
    
    private List<String> extractSimpleCities(String input) {
        String lowerInput = input.toLowerCase();
        List<String> cities = new ArrayList<>();
        
        if (lowerInput.contains("istanbul")) cities.add("istanbul");
        if (lowerInput.contains("ankara")) cities.add("ankara");
        if (lowerInput.contains("izmir")) cities.add("izmir");
        
        return cities.isEmpty() ? List.of("herhangi") : cities;
    }
    
    private String extractUniversityType(String input) {
        String lowerInput = input.toLowerCase();
        
        if (lowerInput.contains("devlet")) return "devlet";
        if (lowerInput.contains("özel")) return "özel";
        
        return "her ikisi";
    }
}
```

**PythonLLMClient:**
```java
@Component
public class PythonLLMClient {
    
    private final WebClient webClient;
    
    @Value("${llm.python.service.url:http://python-llm-service:8000}")
    private String pythonServiceUrl;
    
    @Value("${llm.python.service.timeout:30}")
    private int timeoutSeconds;
    
    public PythonLLMClient(WebClient.Builder webClientBuilder) {
        this.webClient = webClientBuilder
            .baseUrl(pythonServiceUrl)
            .codecs(configurer -> configurer
                .defaultCodecs()
                .maxInMemorySize(1024 * 1024)) // 1MB buffer
            .build();
    }
    
    public StudentProfile analyzeStudent(LLMAnalysisRequest request) {
        try {
            return webClient.post()
                .uri("/analyze")
                .bodyValue(request)
                .retrieve()
                .onStatus(HttpStatus::isError, response -> {
                    log.error("Python LLM service error: {} - {}", 
                        response.statusCode(), response.statusText());
                    return Mono.error(new LLMServiceException(
                        "Python LLM service returned error: " + response.statusCode()));
                })
                .bodyToMono(StudentProfile.class)
                .timeout(Duration.ofSeconds(timeoutSeconds))
                .doOnSuccess(profile -> log.debug("Successfully analyzed student profile"))
                .doOnError(error -> log.error("Failed to analyze student profile", error))
                .block();
                
        } catch (WebClientException e) {
            log.error("Network error calling Python LLM service", e);
            throw new ServiceUnavailableException("Python LLM service unavailable", e);
        } catch (Exception e) {
            log.error("Unexpected error calling Python LLM service", e);
            throw new LLMServiceException("Student analysis failed", e);
        }
    }
    
    public CompletableFuture<StudentProfile> analyzeStudentAsync(LLMAnalysisRequest request) {
        return webClient.post()
            .uri("/analyze")
            .bodyValue(request)
            .retrieve()
            .bodyToMono(StudentProfile.class)
            .timeout(Duration.ofSeconds(timeoutSeconds))
            .toFuture();
    }
    
    @EventListener
    public void handleHealthCheck(ApplicationReadyEvent event) {
        // Health check on startup
        try {
            ResponseEntity<Map> healthResponse = webClient.get()
                .uri("/health")
                .retrieve()
                .toEntity(Map.class)
                .timeout(Duration.ofSeconds(5))
                .block();
                
            if (healthResponse.getStatusCode().is2xxSuccessful()) {
                log.info("Python LLM service is healthy");
            } else {
                log.warn("Python LLM service health check failed");
            }
        } catch (Exception e) {
            log.warn("Python LLM service is not available during startup: {}", e.getMessage());
        }
    }
}
```

**New DTOs for Python Integration:**
```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class LLMAnalysisRequest {
    private String text;
    private String language;
    
    @JsonProperty("additional_context")
    private Map<String, Object> additionalContext;
}

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class LLMAnalysisResponse {
    @JsonProperty("academic_interests")
    private List<String> academicInterests;
    
    @JsonProperty("preferred_cities")
    private List<String> preferredCities;
    
    @JsonProperty("university_type")
    private String universityType;
    
    @JsonProperty("budget_range")
    private String budgetRange;
    
    @JsonProperty("score_range")
    private Map<String, Integer> scoreRange;
    
    @JsonProperty("social_preferences")
    private List<String> socialPreferences;
    
    @JsonProperty("career_goals")
    private List<String> careerGoals;
    
    @JsonProperty("confidence_score")
    private Double confidenceScore;
    
    // Convert to StudentProfile
    public StudentProfile toStudentProfile() {
        return StudentProfile.builder()
            .academicInterests(this.academicInterests)
            .preferredCities(this.preferredCities)
            .universityType(this.universityType)
            .budgetRange(this.budgetRange)
            .scoreRange(this.scoreRange)
            .socialPreferences(this.socialPreferences)
            .careerGoals(this.careerGoals)
            .confidenceScore(this.confidenceScore)
            .build();
    }
}
```

**WebClient Configuration:**
```java
@Configuration
public class WebClientConfig {
    
    @Bean
    @Primary
    public WebClient.Builder webClientBuilder() {
        return WebClient.builder()
            .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
            .defaultHeader(HttpHeaders.ACCEPT, MediaType.APPLICATION_JSON_VALUE)
            .clientConnector(new ReactorClientHttpConnector(
                HttpClient.create()
                    .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 10000)
                    .responseTimeout(Duration.ofSeconds(30))
                    .doOnConnected(conn -> 
                        conn.addHandlerLast(new ReadTimeoutHandler(30))
                            .addHandlerLast(new WriteTimeoutHandler(30)))
            ))
            .filter(ExchangeFilterFunction.ofRequestProcessor(clientRequest -> {
                log.debug("Request: {} {}", clientRequest.method(), clientRequest.url());
                return Mono.just(clientRequest);
            }))
            .filter(ExchangeFilterFunction.ofResponseProcessor(clientResponse -> {
                log.debug("Response: {}", clientResponse.statusCode());
                return Mono.just(clientResponse);
            }));
    }
    
    @Bean
    @Qualifier("pythonLLMWebClient")
    public WebClient pythonLLMWebClient(WebClient.Builder webClientBuilder,
                                       @Value("${llm.python.service.url}") String baseUrl) {
        return webClientBuilder
            .baseUrl(baseUrl)
            .build();
    }
}
```
```

**UniversitySearchService:**
```java
@Service
public class UniversitySearchService {
    
    @Autowired
    private UniversityElasticsearchRepository elasticsearchRepository;
    
    @Autowired
    private ElasticsearchRestTemplate elasticsearchTemplate;
    
    public List<UniversityDocument> searchUniversities(StudentPreferences preferences) {
        try {
            // Build Elasticsearch query
            BoolQueryBuilder queryBuilder = QueryBuilders.boolQuery();
            
            // Academic interests matching
            if (!preferences.getAcademicInterests().isEmpty()) {
                queryBuilder.should(QueryBuilders.termsQuery("faculties", 
                    preferences.getAcademicInterests()));
            }
            
            // City preferences
            if (!preferences.getPreferredCities().isEmpty()) {
                queryBuilder.should(QueryBuilders.termsQuery("city", 
                    preferences.getPreferredCities()));
            }
            
            // University type
            if (!"her ikisi".equals(preferences.getUniversityType())) {
                queryBuilder.must(QueryBuilders.termQuery("type", 
                    preferences.getUniversityType()));
            }
            
            // Score range
            if (preferences.getScoreRange() != null) {
                queryBuilder.must(QueryBuilders.rangeQuery("minAdmissionScore")
                    .lte(preferences.getScoreRange().getMax()));
            }
            
            // Execute search
            SearchSourceBuilder searchSourceBuilder = new SearchSourceBuilder()
                .query(queryBuilder)
                .size(50)
                .sort("_score", SortOrder.DESC);
            
            SearchRequest searchRequest = new SearchRequest("universities")
                .source(searchSourceBuilder);
                
            SearchResponse response = elasticsearchTemplate
                .getClient()
                .search(searchRequest, RequestOptions.DEFAULT);
            
            return Arrays.stream(response.getHits().getHits())
                .map(hit -> {
                    try {
                        return objectMapper.readValue(hit.getSourceAsString(), 
                            UniversityDocument.class);
                    } catch (Exception e) {
                        log.error("Error parsing university document", e);
                        return null;
                    }
                })
                .filter(Objects::nonNull)
                .collect(Collectors.toList());
                
        } catch (Exception e) {
            log.error("Error searching universities", e);
            throw new RuntimeException("Üniversite arama hatası", e);
        }
    }
}
```

**MatchingService:**
```java
@Service
public class MatchingService {
    
    @Value("${openai.api.key}")
    private String openAIApiKey;
    
    public List<University> findBestMatches(StudentProfile profile, 
                                          List<UniversityDocument> universities) {
        try {
            // Prepare matching prompt for GPT-4
            String prompt = buildMatchingPrompt(profile, universities);
            
            // Call GPT-4 for intelligent matching
            OpenAIApi openAIApi = new OpenAIApi(openAIApiKey);
            CreateChatCompletionRequest request = CreateChatCompletionRequest.builder()
                .model("gpt-4")
                .messages(List.of(
                    new ChatMessage(ChatMessageRole.SYSTEM, getSystemPrompt()),
                    new ChatMessage(ChatMessageRole.USER, prompt)
                ))
                .maxTokens(1500)
                .temperature(0.3)
                .build();
                
            CreateChatCompletionResponse response = openAIApi.createChatCompletion(request);
            String gptResponse = response.getChoices().get(0).getMessage().getContent();
            
            // Parse GPT response and rank universities
            return parseAndRankUniversities(gptResponse, universities);
            
        } catch (Exception e) {
            log.error("Error matching universities", e);
            // Fallback to simple scoring
            return simpleMatching(profile, universities);
        }
    }
    
    private String getSystemPrompt() {
        return """
            Sen bir üniversite danışmanısın. Öğrenci profiline göre en uygun üniversiteleri 
            belirlemen gerekiyor. Şu kriterleri dikkate al:
            
            1. Akademik uyumluluk (40%)
            2. Lokasyon tercihi (20%)
            3. Bütçe uygunluğu (20%)
            4. Sosyal olanaklar (10%)
            5. Kariyer fırsatları (10%)
            
            Her üniversite için 0-100 arası skor ver ve sebebini açıkla.
            """;
    }
    
    public String generateResponse(StudentProfile profile, List<University> universities) {
        // Generate personalized response explaining recommendations
        return String.format("""
            Profilinize göre %d üniversite öneririm:
            
            %s
            
            Bu öneriler akademik ilgi alanlarınız, lokasyon tercihiniz ve 
            diğer kriterleriniz göz önünde bulundurularak hazırlandı.
            """, 
            universities.size(),
            universities.stream()
                .limit(3)
                .map(u -> String.format("• %s - %s", u.getName(), u.getCity()))
                .collect(Collectors.joining("\n"))
        );
    }
}
```

### 3.3 Data Layer

#### 3.3.1 PostgreSQL Schema
```sql
-- universities table
CREATE TABLE universities (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,
    district VARCHAR(100),
    type VARCHAR(50) NOT NULL, -- 'devlet' or 'özel'
    establishment_year INTEGER,
    student_count INTEGER,
    faculty_count INTEGER,
    
    -- Academic info
    faculties TEXT[], -- Array of faculty names
    departments TEXT[], -- Array of department names
    languages TEXT[] DEFAULT '{Türkçe}', -- Teaching languages
    
    -- Admission info
    min_admission_score INTEGER,
    max_admission_score INTEGER,
    quota INTEGER,
    
    -- Financial info
    tuition_fee DECIMAL(10,2), -- For private universities
    scholarship_rate DECIMAL(5,2), -- Percentage
    
    -- Facilities
    has_dormitory BOOLEAN DEFAULT FALSE,
    has_library BOOLEAN DEFAULT TRUE,
    has_sports_center BOOLEAN DEFAULT FALSE,
    has_hospital BOOLEAN DEFAULT FALSE,
    
    -- Location
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    
    -- SEO and search
    description TEXT,
    keywords TEXT[],
    website_url VARCHAR(500),
    
    -- Metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

-- students table (for analytics)
CREATE TABLE students (
    id BIGSERIAL PRIMARY KEY,
    session_id VARCHAR(255) UNIQUE,
    
    -- Extracted preferences
    academic_interests TEXT[],
    preferred_cities TEXT[],
    university_type VARCHAR(50),
    budget_range VARCHAR(50),
    score_range_min INTEGER,
    score_range_max INTEGER,
    
    -- Interaction data
    original_query TEXT,
    processed_query TEXT,
    recommended_universities BIGINT[],
    
    -- Metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ip_address INET,
    user_agent TEXT
);

-- chat_sessions table
CREATE TABLE chat_sessions (
    id BIGSERIAL PRIMARY KEY,
    session_id VARCHAR(255) UNIQUE NOT NULL,
    student_id BIGINT REFERENCES students(id),
    
    messages JSONB[], -- Array of chat messages
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_activity TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_completed BOOLEAN DEFAULT FALSE
);

-- Indexes for better performance
CREATE INDEX idx_universities_city ON universities(city);
CREATE INDEX idx_universities_type ON universities(type);
CREATE INDEX idx_universities_score_range ON universities(min_admission_score, max_admission_score);
CREATE INDEX idx_universities_faculties ON universities USING GIN(faculties);
CREATE INDEX idx_universities_active ON universities(is_active) WHERE is_active = TRUE;

-- Full-text search index
CREATE INDEX idx_universities_fts ON universities 
    USING GIN(to_tsvector('turkish', name || ' ' || COALESCE(description, '')));

-- Students indexes
CREATE INDEX idx_students_session ON students(session_id);
CREATE INDEX idx_students_created_at ON students(created_at);
CREATE INDEX idx_students_interests ON students USING GIN(academic_interests);
```

#### 3.3.2 Elasticsearch Mapping
```json
{
  "mappings": {
    "properties": {
      "id": {
        "type": "long"
      },
      "name": {
        "type": "text",
        "analyzer": "turkish",
        "fields": {
          "keyword": {
            "type": "keyword"
          },
          "suggest": {
            "type": "completion"
          }
        }
      },
      "city": {
        "type": "keyword",
        "fields": {
          "text": {
            "type": "text",
            "analyzer": "turkish"
          }
        }
      },
      "district": {
        "type": "keyword"
      },
      "type": {
        "type": "keyword"
      },
      "faculties": {
        "type": "keyword",
        "fields": {
          "text": {
            "type": "text",
            "analyzer": "turkish"
          }
        }
      },
      "departments": {
        "type": "keyword",
        "fields": {
          "text": {
            "type": "text",
            "analyzer": "turkish"
          }
        }
      },
      "languages": {
        "type": "keyword"
      },
      "min_admission_score": {
        "type": "integer"
      },
      "max_admission_score": {
        "type": "integer"
      },
      "tuition_fee": {
        "type": "double"
      },
      "scholarship_rate": {
        "type": "double"
      },
      "facilities": {
        "type": "nested",
        "properties": {
          "dormitory": {"type": "boolean"},
          "library": {"type": "boolean"},
          "sports_center": {"type": "boolean"},
          "hospital": {"type": "boolean"}
        }
      },
      "location": {
        "type": "geo_point"
      },
      "description": {
        "type": "text",
        "analyzer": "turkish"
      },
      "keywords": {
        "type": "keyword"
      },
      "established_year": {
        "type": "integer"
      },
      "student_count": {
        "type": "integer"
      },
      "popularity_score": {
        "type": "double"
      },
      "created_at": {
        "type": "date"
      },
      "updated_at": {
        "type": "date"
      }
    }
  },
  "settings": {
    "analysis": {
      "analyzer": {
        "turkish": {
          "tokenizer": "standard",
          "filter": [
            "turkish_lowercase",
            "turkish_stop",
            "turkish_stemmer"
          ]
        }
      },
      "filter": {
        "turkish_stop": {
          "type": "stop",
          "stopwords": "_turkish_"
        },
        "turkish_lowercase": {
          "type": "lowercase",
          "language": "turkish"
        },
        "turkish_stemmer": {
          "type": "stemmer",
          "language": "turkish"
        }
      }
    },
    "number_of_shards": 1,
    "number_of_replicas": 1
  }
}
```

## 4. API Spesifikasyonları

### 4.1 Chat API Endpoints

#### POST /api/chat
**Request:**
```json
{
  "message": "string (optional)",
  "audioData": "string (base64, optional)",
  "sessionId": "string (optional)",
  "preferences": {
    "language": "tr|en"
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "message": "string",
    "audioUrl": "string",
    "sessionId": "string",
    "universities": [
      {
        "id": 1,
        "name": "İstanbul Teknik Üniversitesi",
        "city": "İstanbul",
        "type": "devlet",
        "faculties": ["Mühendislik", "Mimarlık"],
        "minAdmissionScore": 450,
        "maxAdmissionScore": 520,
        "tuitionFee": null,
        "scholarshipRate": 15.5,
        "facilities": {
          "dormitory": true,
          "library": true,
          "sportsCenter": true,
          "hospital": false
        },
        "matchScore": 95,
        "matchReason": "Mühendislik programları ve İstanbul lokasyonu tercihinizle mükemmel uyum"
      }
    ],
    "studentProfile": {
      "academicInterests": ["bilgisayar mühendisliği", "teknoloji"],
      "preferredCities": ["istanbul", "ankara"],
      "universityType": "devlet",
      "budgetRange": "orta",
      "scoreRange": {
        "min": 400,
        "max": 500
      },
      "socialPreferences": ["spor", "kulüp aktiviteleri"],
      "careerGoals": ["yazılım geliştirici", "proje yöneticisi"],
      "confidenceScore": 0.89
    }
  },
  "timestamp": "2024-08-21T10:30:00Z"
}
```

### 4.2 Python LLM Service API

#### POST /analyze
**Request:**
```json
{
  "text": "Bilgisayar mühendisliği okumak istiyorum, İstanbul'da devlet üniversitesi tercih ederim",
  "language": "tr",
  "additional_context": {
    "user_id": "optional",
    "session_id": "optional"
  }
}
```

**Response:**
```json
{
  "academic_interests": ["bilgisayar mühendisliği"],
  "preferred_cities": ["istanbul"],
  "university_type": "devlet",
  "budget_range": "orta",
  "score_range": {
    "min": 300,
    "max": 600
  },
  "social_preferences": [],
  "career_goals": ["yazılım geliştirici"],
  "confidence_score": 0.87
}
```

#### POST /batch-analyze
**Request:**
```json
{
  "requests": [
    {
      "text": "Mühendislik okumak istiyorum",
      "language": "tr"
    },
    {
      "text": "Tıp fakültesi arıyorum",
      "language": "tr"
    }
  ]
}
```

**Response:**
```json
{
  "results": [
    {
      "index": 0,
      "success": true,
      "data": {
        "academic_interests": ["mühendislik"],
        // ... rest of profile
      }
    },
    {
      "index": 1,
      "success": true,
      "data": {
        "academic_interests": ["tıp"],
        // ... rest of profile
      }
    }
  ]
}
```

#### GET /health
**Response:**
```json
{
  "status": "healthy",
  "model_loaded": true,
  "service_version": "1.0.0",
  "timestamp": 1692611400.123,
  "error": null
}
```

#### GET /metrics/model
**Response:**
```json
{
  "uptime_seconds": 3600,
  "total_requests": 1250,
  "successful_requests": 1198,
  "failed_requests": 52,
  "average_processing_time": 0.45,
  "success_rate": 0.958,
  "memory_usage_mb": 2048.5,
  "cache_size": 245
}
```
```

**Error Response:**
```json
{
  "success": false,
  "error": {
    "code": "TRANSCRIPTION_FAILED",
    "message": "Ses dosyası işlenirken hata oluştu",
    "details": "Audio format not supported"
  },
  "timestamp": "2024-08-21T10:30:00Z"
}
```

#### GET /api/chat/history/{sessionId}
**Response:**
```json
{
  "success": true,
  "data": {
    "sessionId": "uuid",
    "messages": [
      {
        "id": 1,
        "type": "user",
        "content": "Mühendislik okumak istiyorum",
        "audioUrl": "/api/audio/user-audio-1.wav",
        "timestamp": "2024-08-21T10:25:00Z"
      },
      {
        "id": 2,
        "type": "assistant",
        "content": "Hangi mühendislik alanı sizi daha çok ilgilendiriyor?",
        "audioUrl": "/api/audio/response-1.mp3",
        "timestamp": "2024-08-21T10:25:15Z"
      }
    ]
  }
}
```

### 4.2 University Search API

#### POST /api/universities/search
**Request:**
```json
{
  "query": "string",
  "filters": {
    "cities": ["istanbul", "ankara"],
    "type": "devlet|özel|all",
    "faculties": ["mühendislik", "tıp"],
    "scoreRange": {
      "min": 400,
      "max": 500
    },
    "budgetRange": {
      "min": 0,
      "max": 50000
    },
    "facilities": {
      "dormitory": true,
      "library": true,
      "sportsCenter": false
    }
  },
  "pagination": {
    "page": 1,
    "size": 20
  },
  "sorting": {
    "field": "matchScore|name|admissionScore",
    "order": "asc|desc"
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "universities": [...],
    "pagination": {
      "page": 1,
      "size": 20,
      "totalElements": 156,
      "totalPages": 8
    },
    "aggregations": {
      "cities": {
        "istanbul": 45,
        "ankara": 32,
        "izmir": 28
      },
      "types": {
        "devlet": 98,
        "özel": 58
      },
      "scoreRanges": {
        "300-400": 23,
        "400-500": 67,
        "500+": 66
      }
    }
  }
}
```

#### GET /api/universities/{id}
**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "İstanbul Teknik Üniversitesi",
    "city": "İstanbul",
    "district": "Maslak",
    "type": "devlet",
    "establishmentYear": 1773,
    "studentCount": 38000,
    "facultyCount": 13,
    "faculties": [
      {
        "name": "Mühendislik Fakültesi",
        "departments": [
          "Bilgisayar Mühendisliği",
          "Elektrik-Elektronik Mühendisliği",
          "Makine Mühendisliği"
        ]
      }
    ],
    "admissionInfo": {
      "minScore": 450,
      "maxScore": 520,
      "quota": 5000,
      "languages": ["Türkçe", "İngilizce"]
    },
    "financialInfo": {
      "tuitionFee": null,
      "scholarshipRate": 15.5,
      "averageLivingCost": 2500
    },
    "facilities": {
      "dormitory": true,
      "library": true,
      "sportsCenter": true,
      "hospital": false,
      "cafeterias": 12,
      "studyRooms": 45
    },
    "location": {
      "latitude": 41.1063,
      "longitude": 29.0289,
      "address": "Maslak, İstanbul"
    },
    "contact": {
      "website": "https://www.itu.edu.tr",
      "phone": "+90 212 285 30 00",
      "email": "info@itu.edu.tr"
    },
    "socialMedia": {
      "instagram": "@ituofficial",
      "twitter": "@itu1773",
      "youtube": "ITUofficial"
    },
    "rankings": {
      "national": 3,
      "international": 401,
      "subject_rankings": {
        "engineering": 2,
        "computer_science": 1
      }
    }
  }
}
```

### 4.3 Audio API

#### POST /api/audio/transcribe
**Request:** (multipart/form-data)
```
audio: file (wav, mp3, m4a)
language: string (optional, default: "tr")
```

**Response:**
```json
{
  "success": true,
  "data": {
    "transcript": "Merhaba, bilgisayar mühendisliği okumak istiyorum",
    "confidence": 0.95,
    "language": "tr",
    "duration": 3.2
  }
}
```

#### POST /api/audio/synthesize
**Request:**
```json
{
  "text": "Merhaba! Size yardımcı olmaktan mutluluk duyarım.",
  "voice": "nova|alloy|echo|fable|onyx|shimmer",
  "language": "tr",
  "speed": 1.0
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "audioUrl": "/api/audio/generated/uuid.mp3",
    "duration": 4.1,
    "format": "mp3"
  }
}
```

#### GET /api/audio/{filename}
**Response:** Audio file stream

## 5. Konfigürasyon Dosyaları

### 5.1 application.yml
```yaml
server:
  port: 8080

spring:
  application:
    name: university-search-api
  
  datasource:
    url: jdbc:postgresql://localhost:5432/university_db
    username: ${DB_USERNAME:postgres}
    password: ${DB_PASSWORD:password}
    driver-class-name: org.postgresql.Driver
  
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        format_sql: true
  
  flyway:
    enabled: true
    locations: classpath:db/migration
  
  elasticsearch:
    uris: http://localhost:9200
    username: ${ELASTIC_USERNAME:}
    password: ${ELASTIC_PASSWORD:}
    connection-timeout: 5s
    socket-timeout: 60s
  
  redis:
    host: localhost
    port: 6379
    password: ${REDIS_PASSWORD:}
    timeout: 2000ms
    lettuce:
      pool:
        max-active: 10
        max-idle: 5
        min-idle: 1

# OpenAI Configuration
openai:
  api:
    key: ${OPENAI_API_KEY}
    base-url: https://api.openai.com/v1
  models:
    chat: gpt-4
    transcription: whisper-1
    tts: tts-1
  rate-limits:
    requests-per-minute: 500
    tokens-per-minute: 40000

# Custom LLM Configuration
llm:
  python:
    service:
      url: ${PYTHON_LLM_SERVICE_URL:http://python-llm-service:8000}
      timeout: ${PYTHON_LLM_TIMEOUT:30}
      retry:
        max-attempts: 3
        delay: 1000
      circuit-breaker:
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30000
        sliding-window-size: 10

# Resilience4j Configuration
resilience4j:
  circuitbreaker:
    instances:
      python-llm-service:
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        sliding-window-size: 10
        minimum-number-of-calls: 5
  retry:
    instances:
      python-llm-service:
        max-attempts: 3
        wait-duration: 1s
        exponential-backoff-multiplier: 2
  timelimiter:
    instances:
      python-llm-service:
        timeout-duration: 30s

# File Storage
file-storage:
  audio:
    path: ${AUDIO_STORAGE_PATH:./storage/audio}
    max-size: 10MB
    allowed-formats: wav,mp3,m4a,webm
  models:
    path: ${MODEL_STORAGE_PATH:./storage/models}

# Caching
cache:
  ttl:
    university-search: 3600  # 1 hour
    student-profile: 1800    # 30 minutes
    audio-files: 86400       # 24 hours

# Logging
logging:
  level:
    com.university.search: DEBUG
    org.springframework.web: INFO
    org.elasticsearch: WARN
  pattern:
    file: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"
  file:
    name: logs/university-search.log
    max-size: 100MB
    max-history: 30

# CORS Configuration
cors:
  allowed-origins: 
    - http://localhost:3000
    - https://university-search.com
  allowed-methods: GET,POST,PUT,DELETE,OPTIONS
  allowed-headers: "*"
  allow-credentials: true

# Rate Limiting
rate-limit:
  enabled: true
  requests-per-hour: 1000
  requests-per-minute: 60

# Monitoring
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always
  metrics:
    export:
      prometheus:
        enabled: true
```

### 5.2 Docker Compose Configuration
```yaml
version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: university-postgres
    environment:
      POSTGRES_DB: university_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-scripts:/docker-entrypoint-initdb.d
    networks:
      - university-network

  # Elasticsearch
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    container_name: university-elasticsearch
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    ports:
      - "9200:9200"
      - "9300:9300"
    volumes:
      - elastic_data:/usr/share/elasticsearch/data
    networks:
      - university-network

  # Kibana (Optional - for ES management)
  kibana:
    image: docker.elastic.co/kibana/kibana:8.11.0
    container_name: university-kibana
    environment:
      ELASTICSEARCH_HOSTS: http://elasticsearch:9200
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
    networks:
      - university-network

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: university-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - university-network

  # Spring Boot Application
  api:
    build:
      context: ./university-backend
      dockerfile: Dockerfile
    container_name: university-api
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: university_db
      DB_USERNAME: postgres
      DB_PASSWORD: password
      ELASTICSEARCH_HOST: elasticsearch
      ELASTICSEARCH_PORT: 9200
      REDIS_HOST: redis
      REDIS_PORT: 6379
      OPENAI_API_KEY: ${OPENAI_API_KEY}
      CUSTOM_LLM_ENDPOINT: ${CUSTOM_LLM_ENDPOINT}
    ports:
      - "8080:8080"
    depends_on:
      - postgres
      - elasticsearch
      - redis
    volumes:
      - ./storage:/app/storage
    networks:
      - university-network

  # Next.js Frontend
  frontend:
    build:
      context: ./university-frontend
      dockerfile: Dockerfile
    container_name: university-frontend
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:8080
    ports:
      - "3000:3000"
    depends_on:
      - api
    networks:
      - university-network

  # Custom LLM Server (Optional - if self-hosted)
  custom-llm:
    build:
      context: ./custom-llm-server
      dockerfile: Dockerfile
    container_name: university-custom-llm
    environment:
      MODEL_PATH: /app/models/university-advisor-v1
      MAX_TOKENS: 2048
      TEMPERATURE: 0.3
    ports:
      - "8000:8000"
    volumes:
      - ./models:/app/models
    networks:
      - university-network
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

volumes:
  postgres_data:
  elastic_data:
  redis_data:

networks:
  university-network:
    driver: bridge
```

### 5.3 Dockerfile - Spring Boot
```dockerfile
FROM openjdk:21-jdk-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy Maven files
COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .

# Download dependencies
RUN ./mvnw dependency:go-offline -B

# Copy source code
COPY src src

# Build application
RUN ./mvnw clean package -DskipTests

# Create storage directories
RUN mkdir -p /app/storage/audio /app/storage/models /app/logs

# Expose port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
  CMD curl -f http://localhost:8080/actuator/health || exit 1

# Run application
ENTRYPOINT ["java", "-jar", "target/university-search-0.0.1-SNAPSHOT.jar"]
```

### 5.4 Dockerfile - Next.js
```dockerfile
FROM node:18-alpine AS deps

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production

FROM node:18-alpine AS builder

WORKDIR /app
COPY . .
COPY --from=deps /app/node_modules ./node_modules
RUN npm run build

FROM node:18-alpine AS runner

WORKDIR /app

ENV NODE_ENV production

RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

CMD ["node", "server.js"]
```

## 6. Test Stratejisi

### 6.1 Unit Tests

**Backend Unit Tests:**
```java
@ExtendWith(MockitoExtension.class)
class StudentAnalysisServiceTest {
    
    @Mock
    private PythonLLMClient pythonLLMClient;
    
    @InjectMocks
    private StudentAnalysisService studentAnalysisService;
    
    @Test
    void shouldAnalyzeStudentInput_WhenValidInput() {
        // Given
        String input = "Bilgisayar mühendisliği okumak istiyorum, İstanbul'da devlet üniversitesi tercih ederim";
        StudentProfile mockProfile = StudentProfile.builder()
            .academicInterests(List.of("bilgisayar mühendisliği"))
            .preferredCities(List.of("istanbul"))
            .universityType("devlet")
            .confidenceScore(0.89)
            .build();
        
        when(pythonLLMClient.analyzeStudent(any(LLMAnalysisRequest.class)))
            .thenReturn(mockProfile);
        
        // When
        StudentProfile result = studentAnalysisService.analyzeStudentInput(input);
        
        // Then
        assertThat(result.getAcademicInterests()).contains("bilgisayar mühendisliği");
        assertThat(result.getPreferredCities()).contains("istanbul");
        assertThat(result.getUniversityType()).isEqualTo("devlet");
        assertThat(result.getConfidenceScore()).isGreaterThan(0.8);
        
        verify(pythonLLMClient).analyzeStudent(argThat(request -> 
            request.getText().equals(input) && 
            request.getLanguage().equals("tr")
        ));
    }
    
    @Test
    void shouldUseFallbackAnalysis_WhenPythonServiceFails() {
        // Given
        String input = "Mühendislik okumak istiyorum";
        when(pythonLLMClient.analyzeStudent(any()))
            .thenThrow(new LLMServiceException("Service unavailable"));
        
        // When
        StudentProfile result = studentAnalysisService.fallbackAnalysis(input, 
            new LLMServiceException("Service unavailable"));
        
        // Then
        assertThat(result.getConfidenceScore()).isLessThan(0.5);
        assertThat(result.getAcademicInterests()).isNotEmpty();
    }
}

@ExtendWith(MockitoExtension.class)
class PythonLLMClientTest {
    
    @Mock
    private WebClient webClient;
    
    @Mock
    private WebClient.RequestBodyUriSpec requestBodyUriSpec;
    
    @Mock
    private WebClient.RequestBodySpec requestBodySpec;
    
    @Mock
    private WebClient.ResponseSpec responseSpec;
    
    @InjectMocks
    private PythonLLMClient pythonLLMClient;
    
    @Test
    void shouldAnalyzeStudent_WhenServiceRespondsSuccessfully() {
        // Given
        LLMAnalysisRequest request = LLMAnalysisRequest.builder()
            .text("Test input")
            .language("tr")
            .build();
        
        StudentProfile expectedProfile = StudentProfile.builder()
            .academicInterests(List.of("test"))
            .confidenceScore(0.9)
            .build();
        
        when(webClient.post()).thenReturn(requestBodyUriSpec);
        when(requestBodyUriSpec.uri("/analyze")).thenReturn(requestBodySpec);
        when(requestBodySpec.bodyValue(any())).thenReturn(requestBodySpec);
        when(requestBodySpec.retrieve()).thenReturn(responseSpec);
        when(responseSpec.onStatus(any(), any())).thenReturn(responseSpec);
        when(responseSpec.bodyToMono(StudentProfile.class))
            .thenReturn(Mono.just(expectedProfile));
        
        // When
        StudentProfile result = pythonLLMClient.analyzeStudent(request);
        
        // Then
        assertThat(result).isEqualTo(expectedProfile);
    }
}
```

**Python Service Unit Tests:**
```python
# tests/test_analysis_service.py
import pytest
from unittest.mock import Mock, AsyncMock
from app.services.analysis_service import AnalysisService
from app.models.schemas import StudentProfile

@pytest.fixture
async def analysis_service():
    service = AnalysisService()
    # Mock model loading for tests
    service.model = Mock()
    service.tokenizer = Mock()
    service.pipeline = Mock()
    return service

@pytest.mark.asyncio
async def test_analyze_text_success(analysis_service):
    # Given
    input_text = "Bilgisayar mühendisliği okumak istiyorum"
    
    # Mock pipeline response
    analysis_service.pipeline.return_value = [
        {"label": "bilgisayar_muhendisligi", "score": 0.9}
    ]
    
    # When
    result = await analysis_service.analyze_text(input_text)
    
    # Then
    assert isinstance(result, StudentProfile)
    assert "bilgisayar mühendisliği" in result.academic_interests
    assert result.confidence_score > 0.5

@pytest.mark.asyncio
async def test_extract_academic_interests():
    service = AnalysisService()
    
    # Test cases
    test_cases = [
        ("Bilgisayar mühendisliği okumak istiyorum", ["bilgisayar mühendisliği"]),
        ("Tıp fakültesi tercih ederim", ["tıp"]),
        ("Hukuk ve işletme arasında kararsızım", ["hukuk", "işletme"])
    ]
    
    for text, expected in test_cases:
        result = service._extract_academic_interests(text, [])
        assert all(interest in result for interest in expected)

# tests/test_api.py
import pytest
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health_endpoint():
    response = client.get("/health")
    assert response.status_code == 200
    data = response.json()
    assert "status" in data
    assert "model_loaded" in data

def test_analyze_endpoint():
    response = client.post(
        "/analyze",
        json={
            "text": "Bilgisayar mühendisliği okumak istiyorum",
            "language": "tr"
        }
    )
    assert response.status_code == 200
    data = response.json()
    assert "academic_interests" in data
    assert "confidence_score" in data
    assert isinstance(data["confidence_score"], float)

def test_analyze_invalid_input():
    response = client.post(
        "/analyze",
        json={
            "text": "",  # Empty text
            "language": "tr"
        }
    )
    assert response.status_code == 422  # Validation error
```

### 6.2 Integration Tests

**Spring Boot Integration Tests:**
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class ChatControllerIntegrationTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15")
            .withDatabaseName("test_db")
            .withUsername("test")
            .withPassword("test");
    
    @Container
    static ElasticsearchContainer elasticsearch = new ElasticsearchContainer(
            "docker.elastic.co/elasticsearch/elasticsearch:8.11.0")
            .withExposedPorts(9200);
    
    @Container
    static GenericContainer<?> pythonLLMService = new GenericContainer<>("university-python-llm:test")
            .withExposedPorts(8000)
            .withEnv("MODEL_PATH", "/app/test-models");
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @MockBean
    private SpeechService speechService;
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.elasticsearch.uris", 
            () -> "http://localhost:" + elasticsearch.getFirstMappedPort());
        registry.add("llm.python.service.url", 
            () -> "http://localhost:" + pythonLLMService.getFirstMappedPort());
    }
    
    @Test
    void shouldProcessChatRequest_WhenValidInput() {
        // Given
        ChatRequest request = ChatRequest.builder()
            .message("Bilgisayar mühendisliği okumak istiyorum")
            .build();
        
        when(speechService.transcribeAudio(any())).thenReturn("transcript");
        
        // When
        ResponseEntity<ChatResponse> response = restTemplate.postForEntity(
            "/api/chat", request, ChatResponse.class);
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody().isSuccess()).isTrue();
        assertThat(response.getBody().getData().getUniversities()).isNotEmpty();
        assertThat(response.getBody().getData().getStudentProfile().getConfidenceScore())
            .isGreaterThan(0.5);
    }
    
    @Test
    void shouldHandlePythonServiceFailure_WithFallback() {
        // Given - Python service is down
        pythonLLMService.stop();
        
        ChatRequest request = ChatRequest.builder()
            .message("Mühendislik okumak istiyorum")
            .build();
        
        // When
        ResponseEntity<ChatResponse> response = restTemplate.postForEntity(
            "/api/chat", request, ChatResponse.class);
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody().getData().getStudentProfile().getConfidenceScore())
            .isLessThan(0.5); // Indicates fallback was used
    }
}
```

**Python Service Integration Tests:**
```python
# tests/test_integration.py
import pytest
import httpx
import asyncio
from testcontainers.postgres import PostgreSqlContainer
from testcontainers.elasticsearch import ElasticSearchContainer

@pytest.fixture(scope="session")
def event_loop():
    loop = asyncio.get_event_loop_policy().new_event_loop()
    yield loop
    loop.close()

@pytest.fixture(scope="session")
async def test_app():
    # Start test containers
    postgres = PostgreSqlContainer("postgres:15")
    elasticsearch = ElasticSearchContainer("elasticsearch:8.11.0")
    
    postgres.start()
    elasticsearch.start()
    
    # Import and configure app with test settings
    from app.main import app
    
    yield app
    
    # Cleanup
    postgres.stop()
    elasticsearch.stop()

@pytest.mark.asyncio
async def test_full_analysis_pipeline(test_app):
    async with httpx.AsyncClient(app=test_app, base_url="http://test") as client:
        # Test realistic student input
        response = await client.post(
            "/analyze",
            json={
                "text": "Bilgisayar mühendisliği okumak istiyorum, İstanbul veya Ankara'da devlet üniversitesi tercih ederim. Spor yapmayı seviyorum.",
                "language": "tr"
            }
        )
        
        assert response.status_code == 200
        data = response.json()
        
        # Verify extracted information
        assert "bilgisayar mühendisliği" in data["academic_interests"]
        assert any(city in ["istanbul", "ankara"] for city in data["preferred_cities"])
        assert data["university_type"] == "devlet"
        assert "spor" in data["social_preferences"]
        assert 0.0 <= data["confidence_score"] <= 1.0
```

### 6.3 End-to-End Tests

**Cypress E2E Tests:**
```typescript
// cypress/e2e/university-search-flow.cy.ts
describe('University Search Complete Flow', () => {
  beforeEach(() => {
    // Mock external services
    cy.intercept('POST', '/api/chat', { fixture: 'chat-response.json' }).as('chatRequest');
    cy.intercept('GET', '/health', { fixture: 'health-response.json' }).as('healthCheck');
    
    cy.visit('/chat');
  });

  it('should complete voice search flow with Python LLM integration', () => {
    // Mock microphone permissions
    cy.window().then((win) => {
      cy.stub(win.navigator.mediaDevices, 'getUserMedia').resolves({
        getTracks: () => [{stop: cy.stub()}]
      });
    });

    // Start voice recording
    cy.get('[data-testid="mic-button"]').click();
    cy.get('[data-testid="recording-indicator"]').should('be.visible');

    // Stop recording (simulate voice input)
    cy.get('[data-testid="mic-button"]').click();
    
    // Wait for analysis
    cy.wait('@chatRequest').then((interception) => {
      expect(interception.request.body).to.have.property('message');
    });

    // Check for results
    cy.get('[data-testid="university-results"]').should('be.visible');
    cy.get('[data-testid="university-card"]').should('have.length.greaterThan', 0);
    
    // Verify student profile display
    cy.get('[data-testid="student-profile"]').should('be.visible');
    cy.get('[data-testid="confidence-score"]').should('contain.text', '%');
    
    // Verify academic interests are displayed
    cy.get('[data-testid="academic-interests"]').should('not.be.empty');
  });

  it('should handle Python service error gracefully', () => {
    // Mock Python service error
    cy.intercept('POST', '/api/chat', {
      statusCode: 200,
      body: {
        success: true,
        data: {
          studentProfile: {
            academicInterests: ['genel'],
            confidenceScore: 0.3 // Low confidence indicates fallback
          },
          universities: []
        }
      }
    }).as('fallbackResponse');

    cy.get('[data-testid="text-input"]').type('Mühendislik okumak istiyorum{enter}');
    
    cy.wait('@fallbackResponse');
    
    // Should show fallback message
    cy.get('[data-testid="fallback-notice"]').should('be.visible');
    cy.get('[data-testid="confidence-score"]').should('contain.text', '30%');
  });

  it('should display Python LLM service metrics in admin panel', () => {
    cy.visit('/admin/metrics');
    
    // Check Python service health
    cy.get('[data-testid="python-service-status"]').should('contain.text', 'healthy');
    cy.get('[data-testid="model-loaded"]').should('contain.text', 'true');
    
    // Check performance metrics
    cy.get('[data-testid="total-requests"]').should('exist');
    cy.get('[data-testid="success-rate"]').should('exist');
    cy.get('[data-testid="avg-processing-time"]').should('exist');
  });
});

// cypress/fixtures/chat-response.json
{
  "success": true,
  "data": {
    "message": "Size uygun üniversiteleri buldum!",
    "universities": [
      {
        "id": 1,
        "name": "İstanbul Teknik Üniversitesi",
        "city": "İstanbul",
        "matchScore": 95
      }
    ],
    "studentProfile": {
      "academicInterests": ["bilgisayar mühendisliği"],
      "preferredCities": ["istanbul"],
      "universityType": "devlet",
      "confidenceScore": 0.89
    }
  }
}
```

@DataJpaTest
class UniversityRepositoryTest {
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Autowired
    private UniversityRepository universityRepository;
    
    @Test
    void shouldFindUniversitiesByCity() {
        // Given
        University itu = University.builder()
            .name("İstanbul Teknik Üniversitesi")
            .city("İstanbul")
            .type("devlet")
            .build();
        entityManager.persistAndFlush(itu);
        
        // When
        List<University> results = universityRepository.findByCity("İstanbul");
        
        // Then
        assertThat(results).hasSize(1);
        assertThat(results.get(0).getName()).isEqualTo("İstanbul Teknik Üniversitesi");
    }
}
```

**Frontend Unit Tests:**
```typescript
// __tests__/components/VoiceChat.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { VoiceChat } from '@/components/VoiceChat';

// Mock Web APIs
const mockMediaRecorder = {
  start: jest.fn(),
  stop: jest.fn(),
  addEventListener: jest.fn(),
  removeEventListener: jest.fn(),
  state: 'inactive'
};

Object.defineProperty(window, 'MediaRecorder', {
  writable: true,
  value: jest.fn().mockImplementation(() => mockMediaRecorder)
});

describe('VoiceChat Component', () => {
  const mockProps = {
    onMessageSent: jest.fn(),
    onUniversitiesReceived: jest.fn()
  };

  beforeEach(() => {
    jest.clearAllMocks();
  });

  test('should start recording when mic button is clicked', async () => {
    render(<VoiceChat {...mockProps} />);
    
    const micButton = screen.getByRole('button', { name: /start recording/i });
    fireEvent.click(micButton);
    
    await waitFor(() => {
      expect(mockMediaRecorder.start).toHaveBeenCalled();
    });
  });

  test('should send message after recording stops', async () => {
    // Test implementation
  });
});

// __tests__/hooks/useVoiceRecognition.test.ts
import { renderHook, act } from '@testing-library/react';
import { useVoiceRecognition } from '@/hooks/useVoiceRecognition';

describe('useVoiceRecognition Hook', () => {
  test('should initialize with correct default values', () => {
    const { result } = renderHook(() => useVoiceRecognition());
    
    expect(result.current.isRecording).toBe(false);
    expect(result.current.transcript).toBe('');
  });

  test('should toggle recording state', async () => {
    const { result } = renderHook(() => useVoiceRecognition());
    
    await act(async () => {
      await result.current.startRecording();
    });
    
    expect(result.current.isRecording).toBe(true);
  });
});
```

### 6.2 Integration Tests

**API Integration Tests:**
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class ChatControllerIntegrationTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15")
            .withDatabaseName("test_db")
            .withUsername("test")
            .withPassword("test");
    
    @Container
    static ElasticsearchContainer elasticsearch = new ElasticsearchContainer(
            "docker.elastic.co/elasticsearch/elasticsearch:8.11.0")
            .withExposedPorts(9200);
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @MockBean
    private SpeechService speechService;
    
    @Test
    void shouldProcessChatRequest_WhenValidInput() {
        // Given
        ChatRequest request = ChatRequest.builder()
            .message("Bilgisayar mühendisliği okumak istiyorum")
            .build();
        
        when(speechService.transcribeAudio(any())).thenReturn("transcript");
        
        // When
        ResponseEntity<ChatResponse> response = restTemplate.postForEntity(
            "/api/chat", request, ChatResponse.class);
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody().isSuccess()).isTrue();
        assertThat(response.getBody().getData().getUniversities()).isNotEmpty();
    }
}
```

### 6.3 End-to-End Tests

**Cypress E2E Tests:**
```typescript
// cypress/e2e/university-search.cy.ts
describe('University Search Flow', () => {
  beforeEach(() => {
    cy.visit('/chat');
  });

  it('should complete voice search flow', () => {
    // Mock microphone permissions
    cy.window().then((win) => {
      cy.stub(win.navigator.mediaDevices, 'getUserMedia').resolves({
        getTracks: () => []
      });
    });

    // Start voice recording
    cy.get('[data-testid="mic-button"]').click();
    cy.get('[data-testid="recording-indicator"]').should('be.visible');

    // Simulate voice input
    cy.get('[data-testid="mic-button"]').click(); // Stop recording
    
    // Check for results
    cy.get('[data-testid="university-results"]').should('be.visible');
    cy.get('[data-testid="university-card"]').should('have.length.greaterThan', 0);
  });

  it('should handle text input', () => {
    cy.get('[data-testid="text-input"]').type('Mühendislik okumak istiyorum{enter}');
    
    cy.get('[data-testid="loading-spinner"]').should('be.visible');
    cy.get('[data-testid="university-results"]').should('be.visible');
  });
});
```

### 6.4 Performance Tests

**JMeter Test Plan:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<jmeterTestPlan version="1.2">
  <hashTree>
    <TestPlan>
      <stringProp name="TestPlan.comments">University Search Performance Test</stringProp>
      <elementProp name="TestPlan.arguments" elementType="Arguments" guiclass="ArgumentsPanel">
        <collectionProp name="Arguments.arguments"/>
      </elementProp>
      <stringProp name="TestPlan.user_define_classpath"></stringProp>
    </TestPlan>
    
    <hashTree>
      <ThreadGroup>
        <stringProp name="ThreadGroup.num_threads">100</stringProp>
        <stringProp name="ThreadGroup.ramp_time">60</stringProp>
        <stringProp name="ThreadGroup.duration">300</stringProp>
        
        <hashTree>
          <HTTPSamplerProxy>
            <stringProp name="HTTPSampler.domain">localhost</stringProp>
            <stringProp name="HTTPSampler.port">8080</stringProp>
            <stringProp name="HTTPSampler.path">/api/chat</stringProp>
            <stringProp name="HTTPSampler.method">POST</stringProp>
            <stringProp name="HTTPSampler.postBodyRaw">{
              "message": "Bilgisayar mühendisliği okumak istiyorum"
            }</stringProp>
          </HTTPSamplerProxy>
        </hashTree>
      </ThreadGroup>
    </hashTree>
  </hashTree>
</jmeterTestPlan>
```

## 7. Deployment ve DevOps

### 7.1 CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: university-search

jobs:
  test-backend:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: password
          POSTGRES_DB: test_db
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
    - uses: actions/checkout@v4
    
    - name: Set up JDK 21
      uses: actions/setup-java@v4
      with:
        java-version: '21'
        distribution: 'temurin'
    
    - name: Cache Maven dependencies
      uses: actions/cache@v3
      with:
        path: ~/.m2
        key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
    
    - name: Upload backend test results
      uses: actions/upload-artifact@v3
      with:
        name: backend-test-results
        path: university-backend/target/surefire-reports/

  test-frontend:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '18'
        cache: 'npm'
        cache-dependency-path: university-frontend/package-lock.json
    
    - name: Install dependencies
      working-directory: ./university-frontend
      run: npm ci
    
    - name: Run frontend tests
      working-directory: ./university-frontend
      run: |
        npm run test:coverage
        npm run lint
        npm run type-check
    
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
      with:
        directory: ./university-frontend/coverage

  integration-tests:
    runs-on: ubuntu-latest
    needs: [test-python-service, test-backend, test-frontend]
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Create test environment
      run: |
        # Create test-specific docker-compose
        cp docker-compose.yml docker-compose.test.yml
        
        # Modify for testing (smaller resources, test data)
        sed -i 's/university-advisor-v1/test-model/g' docker-compose.test.yml
        sed -i 's/4G/1G/g' docker-compose.test.yml
    
    - name: Build test images
      run: |
        docker-compose -f docker-compose.test.yml build
    
    - name: Start test services
      run: |
        docker-compose -f docker-compose.test.yml up -d
        
        # Wait for services to be ready
        timeout 300s bash -c 'until curl -f http://localhost:8001/health; do sleep 5; done'
        timeout 300s bash -c 'until curl -f http://localhost:8080/actuator/health; do sleep 5; done'
    
    - name: Run integration tests
      run: |
        # Test Python LLM service
        curl -X POST http://localhost:8001/analyze \
          -H "Content-Type: application/json" \
          -d '{"text": "test input", "language": "tr"}' | jq .
        
        # Test full chat flow
        curl -X POST http://localhost:8080/api/chat \
          -H "Content-Type: application/json" \
          -d '{"message": "Bilgisayar mühendisliği okumak istiyorum"}' | jq .
    
    - name: Run E2E tests
      run: |
        npm install -g cypress
        cd university-frontend
        npx cypress run --config baseUrl=http://localhost:3000
    
    - name: Collect logs
      if: failure()
      run: |
        docker-compose -f docker-compose.test.yml logs > test-logs.txt
    
    - name: Upload test logs
      if: failure()
      uses: actions/upload-artifact@v3
      with:
        name: test-logs
        path: test-logs.txt
    
    - name: Stop test services
      if: always()
      run: docker-compose -f docker-compose.test.yml down -v

  security-scan:
    runs-on: ubuntu-latest
    needs: [test-python-service, test-backend]
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Run Trivy vulnerability scanner - Python
      uses: aquasecurity/trivy-action@master
      with:
        scan-type: 'fs'
        scan-ref: './university-llm-service'
        format: 'sarif'
        output: 'trivy-python-results.sarif'
    
    - name: Run Trivy vulnerability scanner - Java
      uses: aquasecurity/trivy-action@master
      with:
        scan-type: 'fs'
        scan-ref: './university-backend'
        format: 'sarif'
        output: 'trivy-java-results.sarif'
    
    - name: Upload Trivy scan results to GitHub Security tab
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: 'trivy-python-results.sarif'

  build-and-push:
    runs-on: ubuntu-latest
    needs: [integration-tests, security-scan]
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3
    
    - name: Log in to Container Registry
      uses: docker/login-action@v3
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    
    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
        tags: |
          type=ref,event=branch
          type=sha,prefix={{branch}}-
          type=raw,value=latest,enable={{is_default_branch}}
    
    - name: Build and push Python LLM service
      uses: docker/build-push-action@v5
      with:
        context: ./university-llm-service
        push: true
        tags: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}-python-llm:${{ github.sha }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
    
    - name: Build and push Java API
      uses: docker/build-push-action@v5
      with:
        context: ./university-backend
        push: true
        tags: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}-api:${{ github.sha }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
    
    - name: Build and push Frontend
      uses: docker/build-push-action@v5
      with:
        context: ./university-frontend
        push: true
        tags: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}-frontend:${{ github.sha }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max

  deploy-staging:
    runs-on: ubuntu-latest
    needs: build-and-push
    if: github.ref == 'refs/heads/main'
    
    environment:
      name: staging
      url: https://staging.university-search.com
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1
    
    - name: Deploy to EKS staging
      run: |
        aws eks update-kubeconfig --region us-east-1 --name university-search-staging
        
        # Update image tags in K8s manifests
        sed -i 's|IMAGE_TAG|${{ github.sha }}|g' k8s/staging/*.yaml
        
        # Apply manifests
        kubectl apply -f k8s/staging/
        
        # Wait for rollout
        kubectl rollout status deployment/python-llm-service -n staging
        kubectl rollout status deployment/university-api -n staging
        kubectl rollout status deployment/university-frontend -n staging
    
    - name: Run smoke tests
      run: |
        # Wait for services to be ready
        sleep 60
        
        # Test health endpoints
        curl -f https://staging-api.university-search.com/actuator/health
        curl -f https://staging-python.university-search.com/health
        
        # Test basic functionality
        curl -X POST https://staging-api.university-search.com/api/chat \
          -H "Content-Type: application/json" \
          -d '{"message": "test"}' | jq .success

  deploy-production:
    runs-on: ubuntu-latest
    needs: deploy-staging
    if: github.ref == 'refs/heads/main'
    
    environment:
      name: production
      url: https://university-search.com
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1
    
    - name: Blue-Green Deployment to Production
      run: |
        aws eks update-kubeconfig --region us-east-1 --name university-search-prod
        
        # Update image tags
        sed -i 's|IMAGE_TAG|${{ github.sha }}|g' k8s/production/*.yaml
        
        # Deploy to green environment
        kubectl apply -f k8s/production/ --namespace=green
        
        # Wait for green deployment
        kubectl rollout status deployment/python-llm-service -n green
        kubectl rollout status deployment/university-api -n green
        kubectl rollout status deployment/university-frontend -n green
        
        # Run production smoke tests
        kubectl run smoke-test --image=curlimages/curl --rm -i --restart=Never -- \
          curl -f http://university-api-service.green:8080/actuator/health
        
        # Switch traffic to green (blue-green switch)
        kubectl patch service university-frontend-service -p '{"spec":{"selector":{"version":"green"}}}'
        kubectl patch service university-api-service -p '{"spec":{"selector":{"version":"green"}}}'
        
        # Cleanup old blue deployment after successful switch
        sleep 300  # Wait 5 minutes
        kubectl delete namespace blue --ignore-not-found=true
        kubectl create namespace blue
```

### 7.2 Kubernetes Deployment

**Python LLM Service Deployment:**
```yaml
# k8s/python-llm-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: python-llm-service
  labels:
    app: python-llm-service
    version: green
spec:
  replicas: 2
  selector:
    matchLabels:
      app: python-llm-service
      version: green
  template:
    metadata:
      labels:
        app: python-llm-service
        version: green
    spec:
      containers:
      - name: python-llm-service
        image: ghcr.io/university-search-python-llm:IMAGE_TAG
        ports:
        - containerPort: 8000
        env:
        - name: MODEL_PATH
          value: "/app/models/university-advisor-v1"
        - name: LOG_LEVEL
          value: "INFO"
        - name: MAX_WORKERS
          value: "4"
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
            nvidia.com/gpu: 1
          limits:
            memory: "4Gi"
            cpu: "2000m"
            nvidia.com/gpu: 1
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 60
          periodSeconds: 30
          timeoutSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
        volumeMounts:
        - name: model-storage
          mountPath: /app/models
          readOnly: true
        - name: cache-volume
          mountPath: /app/cache
      volumes:
      - name: model-storage
        persistentVolumeClaim:
          claimName: model-storage-pvc
      - name: cache-volume
        emptyDir:
          sizeLimit: 1Gi
      nodeSelector:
        accelerator: nvidia-tesla-t4  # GPU nodes
      tolerations:
      - key: nvidia.com/gpu
        operator: Exists
        effect: NoSchedule

---
apiVersion: v1
kind: Service
metadata:
  name: python-llm-service
spec:
  selector:
    app: python-llm-service
    version: green
  ports:
  - port: 8000
    targetPort: 8000
  type: ClusterIP

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: model-storage-pvc
spec:
  accessModes:
    - ReadOnlyMany
  resources:
    requests:
      storage: 10Gi
  storageClassName: efs-sc  # EFS for shared model storage

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: python-llm-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: python-llm-service
  minReplicas: 2
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

**Updated Backend Deployment:**
```yaml
# k8s/backend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: university-api
  labels:
    app: university-api
    version: green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: university-api
      version: green
  template:
    metadata:
      labels:
        app: university-api
        version: green
    spec:
      containers:
      - name: university-api
        image: ghcr.io/university-search-api:IMAGE_TAG
        ports:
        - containerPort: 8080
        env:
        - name: DB_HOST
          value: "postgres-service"
        - name: ELASTICSEARCH_HOST
          value: "elasticsearch-service"
        - name: REDIS_HOST
          value: "redis-service"
        - name: PYTHON_LLM_SERVICE_URL
          value: "http://python-llm-service:8000"
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: openai-secret
              key: api-key
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        volumeMounts:
        - name: audio-storage
          mountPath: /app/storage/audio
      volumes:
      - name: audio-storage
        persistentVolumeClaim:
          claimName: audio-storage-pvc
      initContainers:
      - name: wait-for-dependencies
        image: busybox:1.35
        command: ['sh', '-c']
        args:
        - |
          until nc -z postgres-service 5432; do echo "Waiting for postgres..."; sleep 2; done;
          until nc -z elasticsearch-service 9200; do echo "Waiting for elasticsearch..."; sleep 2; done;
          until nc -z redis-service 6379; do echo "Waiting for redis..."; sleep 2; done;
          until nc -z python-llm-service 8000; do echo "Waiting for python-llm..."; sleep 2; done;
          echo "All dependencies are ready!";
```: Upload test results
      uses: actions/upload-artifact@v3
      with:
        name: backend-test-results
        path: university-backend/target/surefire-reports/

  test-frontend:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '18'
        cache: 'npm'
        cache-dependency-path: university-frontend/package-lock.json
    
    - name: Install dependencies
      working-directory: ./university-frontend
      run: npm ci
    
    - name: Run frontend tests
      working-directory: ./university-frontend
      run: |
        npm run test:coverage
        npm run lint
        npm run type-check
    
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
      with:
        directory: ./university-frontend/coverage

  e2e-tests:
    runs-on: ubuntu-latest
    needs: [test-backend, test-frontend]
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Start services
      run: |
        docker-compose -f docker-compose.test.yml up -d
        sleep 30
    
    - name: Run E2E tests
      run: |
        npm install -g cypress
        cypress run --config baseUrl=http://localhost:3000
    
    - name: Stop services
      run: docker-compose -f docker-compose.test.yml down

  build-and-push:
    runs-on: ubuntu-latest
    needs: [test-backend, test-frontend, e2e-tests]
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Log in to Container Registry
      uses: docker/login-action@v3
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    
    - name: Build and push Docker images
      run: |
        # Backend
        docker build -t ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}-api:${{ github.sha }} ./university-backend
        docker push ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}-api:${{ github.sha }}
        
        # Frontend
        docker build -t ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}-frontend:${{ github.sha }} ./university-frontend
        docker push ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}-frontend:${{ github.sha }}

  deploy:
    runs-on: ubuntu-latest
    needs: build-and-push
    if: github.ref == 'refs/heads/main'
    
    steps:
    - name: Deploy to production
      run: |
        # Add deployment logic here
        echo "Deploying to production..."
```

### 7.2 Kubernetes Deployment

**Backend Deployment:**
```yaml
# k8s/backend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: university-api
  labels:
    app: university-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: university-api
  template:
    metadata:
      labels:
        app: university-api
    spec:
      containers:
      - name: university-api
        image: ghcr.io/university-search-api:latest
        ports:
        - containerPort: 8080
        env:
        - name: DB_HOST
          value: "postgres-service"
        - name: DB_PORT
          value: "5432"
        - name: DB_NAME
          value: "university_db"
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: username
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        - name: ELASTICSEARCH_HOST
          value: "elasticsearch-service"
        - name: REDIS_HOST
          value: "redis-service"
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: openai-secret
              key: api-key
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        volumeMounts:
        - name: audio-storage
          mountPath: /app/storage/audio
      volumes:
      - name: audio-storage
        persistentVolumeClaim:
          claimName: audio-storage-pvc

---
apiVersion: v1
kind: Service
metadata:
  name: university-api-service
spec:
  selector:
    app: university-api
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: university-api-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
    - api.university-search.com
    secretName: api-tls-secret
  rules:
  - host: api.university-search.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: university-api-service
            port:
              number: 80
```

**Database Deployment:**
```yaml
# k8s/postgres-deployment.yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
type: Opaque
data:
  username: cG9zdGdyZXM=  # postgres (base64)
  password: cGFzc3dvcmQ=  # password (base64)

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15-alpine
        env:
        - name: POSTGRES_DB
          value: university_db
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "200m"
      volumes:
      - name: postgres-storage
        persistentVolumeClaim:
          claimName: postgres-pvc

---
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
spec:
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
```

**Elasticsearch Deployment:**
```yaml
# k8s/elasticsearch-deployment.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: elasticsearch-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 50Gi

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elasticsearch
spec:
  replicas: 1
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
      - name: elasticsearch
        image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
        env:
        - name: discovery.type
          value: single-node
        - name: xpack.security.enabled
          value: "false"
        - name: ES_JAVA_OPTS
          value: "-Xms2g -Xmx2g"
        ports:
        - containerPort: 9200
        - containerPort: 9300
        volumeMounts:
        - name: elasticsearch-storage
          mountPath: /usr/share/elasticsearch/data
        resources:
          requests:
            memory: "2Gi"
            cpu: "500m"
          limits:
            memory: "4Gi"
            cpu: "1000m"
      volumes:
      - name: elasticsearch-storage
        persistentVolumeClaim:
          claimName: elasticsearch-pvc

---
apiVersion: v1
kind: Service
metadata:
  name: elasticsearch-service
spec:
  selector:
    app: elasticsearch
  ports:
  - port: 9200
    targetPort: 9200
```

### 7.3 Monitoring ve Logging

**Updated Prometheus Configuration:**
```yaml
# monitoring/prometheus-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
      evaluation_interval: 15s
    
    rule_files:
      - "/etc/prometheus/rules/*.yml"
    
    scrape_configs:
    - job_name: 'university-api'
      static_configs:
      - targets: ['university-api-service:8080']
      metrics_path: '/actuator/prometheus'
      scrape_interval: 30s
    
    - job_name: 'python-llm-service'
      static_configs:
      - targets: ['python-llm-service:8000']
      metrics_path: '/metrics'
      scrape_interval: 30s
    
    - job_name: 'elasticsearch'
      static_configs:
      - targets: ['elasticsearch-service:9200']
      metrics_path: '/_prometheus/metrics'
    
    - job_name: 'postgres'
      static_configs:
      - targets: ['postgres-exporter:9187']
    
    - job_name: 'redis'
      static_configs:
      - targets: ['redis-exporter:9121']

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-rules
data:
  university-search-rules.yml: |
    groups:
    - name: university-search-alerts
      rules:
      - alert: PythonLLMServiceDown
        expr: up{job="python-llm-service"} == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Python LLM Service is down"
          description: "Python LLM Service has been down for more than 2 minutes."
      
      - alert: HighPythonLLMResponseTime
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{job="python-llm-service"}[5m])) > 5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High Python LLM response time"
          description: "95th percentile response time is {{ $value }}s"
      
      - alert: LowPythonLLMSuccessRate
        expr: rate(http_requests_total{job="python-llm-service",status=~"2.."}[5m]) / rate(http_requests_total{job="python-llm-service"}[5m]) < 0.95
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Low Python LLM success rate"
          description: "Success rate is {{ $value | humanizePercentage }}"
      
      - alert: HighMemoryUsagePythonLLM
        expr: process_memory_usage_bytes{job="python-llm-service"} / 1024 / 1024 > 3000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage in Python LLM service"
          description: "Memory usage is {{ $value }}MB"
      
      - alert: GPUUtilizationHigh
        expr: nvidia_gpu_utilization_gpu > 90
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "High GPU utilization"
          description: "GPU utilization is {{ $value }}%"
```

**Enhanced Grafana Dashboard:**
```json
{
  "dashboard": {
    "title": "University Search System - Enhanced Monitoring",
    "panels": [
      {
        "title": "Service Health Overview",
        "type": "stat",
        "targets": [
          {
            "expr": "up{job=\"university-api\"}",
            "legendFormat": "Java API"
          },
          {
            "expr": "up{job=\"python-llm-service\"}",
            "legendFormat": "Python LLM"
          },
          {
            "expr": "up{job=\"elasticsearch\"}",
            "legendFormat": "Elasticsearch"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "color": {"mode": "thresholds"},
            "thresholds": {
              "steps": [
                {"color": "red", "value": 0},
                {"color": "green", "value": 1}
              ]
            }
          }
        }
      },
      {
        "title": "Python LLM Service Response Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.50, rate(http_request_duration_seconds_bucket{job=\"python-llm-service\"}[5m]))",
            "legendFormat": "P50"
          },
          {
            "expr": "histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{job=\"python-llm-service\"}[5m]))",
            "legendFormat": "P95"
          },
          {
            "expr": "histogram_quantile(0.99, rate(http_request_duration_seconds_bucket{job=\"python-llm-service\"}[5m]))",
            "legendFormat": "P99"
          }
        ]
      },
      {
        "title": "Model Inference Metrics",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(model_inference_total{job=\"python-llm-service\"}[5m])",
            "legendFormat": "Inferences/sec"
          },
          {
            "expr": "model_cache_hit_rate{job=\"python-llm-service\"}",
            "legendFormat": "Cache Hit Rate"
          }
        ]
      },
      {
        "title": "GPU Utilization",
        "type": "graph",
        "targets": [
          {
            "expr": "nvidia_gpu_utilization_gpu",
            "legendFormat": "GPU {{gpu}}"
          },
          {
            "expr": "nvidia_gpu_memory_used_bytes / nvidia_gpu_memory_total_bytes * 100",
            "legendFormat": "GPU Memory {{gpu}}"
          }
        ]
      },
      {
        "title": "Service Integration Success Rate",
        "type": "stat",
        "targets": [
          {
            "expr": "rate(python_llm_requests_success_total[5m]) / rate(python_llm_requests_total[5m]) * 100",
            "legendFormat": "Java → Python Success Rate"
          }
        ]
      },
      {
        "title": "End-to-End Request Flow",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total{job=\"university-api\",endpoint=\"/api/chat\"}[5m])",
            "legendFormat": "Chat Requests"
          },
          {
            "expr": "rate(http_requests_total{job=\"python-llm-service\",endpoint=\"/analyze\"}[5m])",
            "legendFormat": "Analysis Requests"
          }
        ]
      }
    ]
  }
}
```

**Python LLM Service Metrics Implementation:**
```python
# app/utils/metrics.py
import time
from prometheus_client import Counter, Histogram, Gauge, Info
from functools import wraps

# Metrics
REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)

REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration',
    ['method', 'endpoint']
)

MODEL_INFERENCE_COUNT = Counter(
    'model_inference_total',
    'Total model inferences',
    ['model_name']
)

MODEL_INFERENCE_DURATION = Histogram(
    'model_inference_duration_seconds',
    'Model inference duration',
    ['model_name']
)

CACHE_HIT_RATE = Gauge(
    'model_cache_hit_rate',
    'Model cache hit rate'
)

MEMORY_USAGE = Gauge(
    'process_memory_usage_bytes',
    'Process memory usage in bytes'
)

MODEL_INFO = Info(
    'model_info',
    'Model information'
)

def track_request_metrics(func):
    """Decorator to track request metrics."""
    @wraps(func)
    async def wrapper(*args, **kwargs):
        start_time = time.time()
        
        try:
            result = await func(*args, **kwargs)
            REQUEST_COUNT.labels(method='POST', endpoint='/analyze', status='200').inc()
            return result
        except Exception as e:
            REQUEST_COUNT.labels(method='POST', endpoint='/analyze', status='500').inc()
            raise
        finally:
            REQUEST_DURATION.labels(method='POST', endpoint='/analyze').observe(
                time.time() - start_time
            )
    
    return wrapper

def track_inference_metrics(func):
    """Decorator to track model inference metrics."""
    @wraps(func)
    async def wrapper(*args, **kwargs):
        start_time = time.time()
        
        try:
            result = await func(*args, **kwargs)
            MODEL_INFERENCE_COUNT.labels(model_name='university-advisor-v1').inc()
            return result
        finally:
            MODEL_INFERENCE_DURATION.labels(model_name='university-advisor-v1').observe(
                time.time() - start_time
            )
    
    return wrapper

# Updated analysis service with metrics
class AnalysisService:
    def __init__(self):
        # ... existing init code ...
        
        # Set model info
        MODEL_INFO.info({
            'model_name': 'university-advisor-v1',
            'model_version': '1.0.0',
            'framework': 'transformers',
            'device': 'cuda' if torch.cuda.is_available() else 'cpu'
        })
    
    @track_request_metrics
    @track_inference_metrics
    async def analyze_text(self, text: str, language: str = "tr") -> StudentProfile:
        # Update memory usage metric
        import psutil
        process = psutil.Process()
        MEMORY_USAGE.set(process.memory_info().rss)
        
        # Update cache hit rate
        cache_hits = getattr(self, '_cache_hits', 0)
        cache_total = getattr(self, '_cache_total', 0)
        if cache_total > 0:
            CACHE_HIT_RATE.set(cache_hits / cache_total)
        
        # ... existing analysis code ...
        
        return profile
```

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      containers:
      - name: prometheus
        image: prom/prometheus:latest
        ports:
        - containerPort: 9090
        volumeMounts:
        - name: prometheus-config
          mountPath: /etc/prometheus
        command:
        - '/bin/prometheus'
        - '--config.file=/etc/prometheus/prometheus.yml'
        - '--storage.tsdb.path=/prometheus/'
        - '--web.console.libraries=/etc/prometheus/console_libraries'
        - '--web.console.templates=/etc/prometheus/consoles'
        - '--web.enable-lifecycle'
      volumes:
      - name: prometheus-config
        configMap:
          name: prometheus-config
```

**Grafana Dashboard:**
```json
{
  "dashboard": {
    "title": "University Search System Monitoring",
    "panels": [
      {
        "title": "API Response Time",
        "type": "stat",
        "targets": [
          {
            "expr": "avg(http_request_duration_seconds_sum{job=\"university-api\"} / http_request_duration_seconds_count{job=\"university-api\"})",
            "legendFormat": "Average Response Time"
          }
        ]
      },
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total{job=\"university-api\"}[5m])",
            "legendFormat": "Requests/sec"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "stat",
        "targets": [
          {
            "expr": "rate(http_requests_total{job=\"university-api\",status=~\"5..\"}[5m]) / rate(http_requests_total{job=\"university-api\"}[5m]) * 100",
            "legendFormat": "Error Rate %"
          }
        ]
      },
      {
        "title": "Elasticsearch Query Performance",
        "type": "graph",
        "targets": [
          {
            "expr": "elasticsearch_indices_search_query_time_seconds",
            "legendFormat": "Search Query Time"
          }
        ]
      },
      {
        "title": "Database Connection Pool",
        "type": "graph",
        "targets": [
          {
            "expr": "hikaricp_connections_active{job=\"university-api\"}",
            "legendFormat": "Active Connections"
          },
          {
            "expr": "hikaricp_connections_idle{job=\"university-api\"}",
            "legendFormat": "Idle Connections"
          }
        ]
      }
    ]
  }
}
```

**Logging Configuration (ELK Stack):**
```yaml
# logging/logstash-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: logstash-config
data:
  logstash.conf: |
    input {
      beats {
        port => 5044
      }
    }
    
    filter {
      if [fields][service] == "university-api" {
        grok {
          match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} \[%{DATA:thread}\] %{LOGLEVEL:level} %{DATA:logger} - %{GREEDYDATA:message}" }
        }
        
        date {
          match => [ "timestamp", "yyyy-MM-dd HH:mm:ss" ]
        }
        
        if [level] == "ERROR" {
          mutate {
            add_tag => [ "error" ]
          }
        }
      }
    }
    
    output {
      elasticsearch {
        hosts => ["elasticsearch-service:9200"]
        index => "university-logs-%{+YYYY.MM.dd}"
      }
    }
```

## 8. Güvenlik Önlemleri

### 8.1 API Security

**JWT Authentication:**
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**", "/actuator/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthenticationConverter()))
            );
        
        return http.build();
    }
    
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        configuration.setAllowedOriginPatterns(Arrays.asList("https://*.university-search.com"));
        configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        configuration.setAllowedHeaders(Arrays.asList("*"));
        configuration.setAllowCredentials(true);
        
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", configuration);
        return source;
    }
}
```

**Rate Limiting:**
```java
@Component
public class RateLimitingFilter implements Filter {
    
    private final RedisTemplate<String, String> redisTemplate;
    private final RateLimitProperties rateLimitProperties;
    
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) 
            throws IOException, ServletException {
        
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        String clientId = getClientId(httpRequest);
        
        if (isRateLimited(clientId)) {
            HttpServletResponse httpResponse = (HttpServletResponse) response;
            httpResponse.setStatus(429);
            httpResponse.getWriter().write("{\"error\":\"Rate limit exceeded\"}");
            return;
        }
        
        chain.doFilter(request, response);
    }
    
    private boolean isRateLimited(String clientId) {
        String key = "rate_limit:" + clientId;
        String count = redisTemplate.opsForValue().get(key);
        
        if (count == null) {
            redisTemplate.opsForValue().set(key, "1", Duration.ofHours(1));
            return false;
        }
        
        int currentCount = Integer.parseInt(count);
        if (currentCount >= rateLimitProperties.getRequestsPerHour()) {
            return true;
        }
        
        redisTemplate.opsForValue().increment(key);
        return false;
    }
}
```

**Input Validation:**
```java
@RestController
@Validated
public class ChatController {
    
    @PostMapping("/api/chat")
    public ResponseEntity<ChatResponse> processChat(
            @Valid @RequestBody ChatRequest request,
            HttpServletRequest httpRequest) {
        
        // Sanitize input
        String sanitizedMessage = sanitizeInput(request.getMessage());
        
        // Validate audio data size
        if (request.getAudioData() != null && request.getAudioData().length() > MAX_AUDIO_SIZE) {
            throw new ValidationException("Audio file too large");
        }
        
        // Process request...
    }
    
    private String sanitizeInput(String input) {
        if (input == null) return null;
        
        // Remove potential XSS patterns
        return input.replaceAll("<script[^>]*>.*?</script>", "")
                   .replaceAll("<[^>]+>", "")
                   .trim();
    }
}

// Request validation
public class ChatRequest {
    
    @NotBlank(message = "Message or audio data is required")
    @Size(max = 5000, message = "Message too long")
    private String message;
    
    @Pattern(regexp = "^[A-Za-z0-9+/]*={0,2}$", message = "Invalid audio data format")
    private String audioData;
    
    @Pattern(regexp = "^[a-f0-9-]{36}$", message = "Invalid session ID format")
    private String sessionId;
    
    // getters, setters...
}
```

### 8.2 Data Protection

**Database Security:**
```sql
-- Create read-only user for analytics
CREATE USER analytics_user WITH PASSWORD 'secure_password';
GRANT CONNECT ON DATABASE university_db TO analytics_user;
GRANT USAGE ON SCHEMA public TO analytics_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO analytics_user;

-- Encrypt sensitive data
CREATE EXTENSION IF NOT EXISTS pgcrypto;

ALTER TABLE students 
ADD COLUMN encrypted_data BYTEA;

-- Function to encrypt PII
CREATE OR REPLACE FUNCTION encrypt_pii(data TEXT)
RETURNS BYTEA AS $
BEGIN
    RETURN pgp_sym_encrypt(data, current_setting('app.encryption_key'));
END;
$ LANGUAGE plpgsql SECURITY DEFINER;
```

**Environment Variables Security:**
```yaml
# k8s/secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: university-secrets
type: Opaque
data:
  openai-api-key: <base64-encoded-key>
  database-password: <base64-encoded-password>
  jwt-secret: <base64-encoded-secret>
  encryption-key: <base64-encoded-key>

---
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-secrets-manager
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        secretRef:
          accessKeyID:
            name: aws-secret
            key: access-key-id
          secretAccessKey:
            name: aws-secret
            key: secret-access-key
```

## 9. Performans Optimizasyonu

### 9.1 Caching Strategy

**Redis Cache Configuration:**
```java
@Configuration
@EnableCaching
public class CacheConfig {
    
    @Bean
    public CacheManager cacheManager(RedisConnectionFactory redisConnectionFactory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofHours(1))
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer()));
        
        return RedisCacheManager.builder(redisConnectionFactory)
            .cacheDefaults(config)
            .transactionAware()
            .build();
    }
    
    @Bean
    @Primary
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());
        template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }
}

@Service
public class UniversitySearchService {
    
    @Cacheable(value = "university-search", key = "#preferences.hashCode()")
    public List<UniversityDocument> searchUniversities(StudentPreferences preferences) {
        // Expensive search operation
        return performElasticsearchQuery(preferences);
    }
    
    @CacheEvict(value = "university-search", allEntries = true)
    public void refreshUniversityCache() {
        // Called when university data is updated
    }
}
```

**Frontend Caching:**
```typescript
// lib/cache.ts
class APICache {
  private cache = new Map<string, { data: any; expiry: number }>();
  private defaultTTL = 5 * 60 * 1000; // 5 minutes

  set(key: string, data: any, ttl: number = this.defaultTTL): void {
    this.cache.set(key, {
      data,
      expiry: Date.now() + ttl
    });
  }

  get(key: string): any | null {
    const item = this.cache.get(key);
    
    if (!item) return null;
    
    if (Date.now() > item.expiry) {
      this.cache.delete(key);
      return null;
    }
    
    return item.data;
  }
}

export const apiCache = new APICache();

// hooks/useUniversitySearch.ts
export const useUniversitySearch = () => {
  return useQuery({
    queryKey: ['universities'],
    queryFn: async () => {
      const cached = apiCache.get('universities');
      if (cached) return cached;
      
      const data = await api.searchUniversities();
      apiCache.set('universities', data);
      return data;
    },
    staleTime: 5 * 60 * 1000, // 5 minutes
    gcTime: 10 * 60 * 1000, // 10 minutes
  });
};
```

### 9.2 Database Optimization

**Query Optimization:**
```sql
-- Optimized university search query
CREATE INDEX CONCURRENTLY idx_universities_composite 
ON universities (type, city, min_admission_score) 
WHERE is_active = true;

-- Partial index for active universities
CREATE INDEX CONCURRENTLY idx_universities_active_faculties 
ON universities USING GIN(faculties) 
WHERE is_active = true;

-- Optimized search function
CREATE OR REPLACE FUNCTION search_universities(
    p_cities TEXT[] DEFAULT NULL,
    p_type VARCHAR(50) DEFAULT NULL,
    p_min_score INTEGER DEFAULT NULL,
    p_max_score INTEGER DEFAULT NULL,
    p_faculties TEXT[] DEFAULT NULL,
    p_limit INTEGER DEFAULT 50,
    p_offset INTEGER DEFAULT 0
) RETURNS TABLE (
    id BIGINT,
    name VARCHAR(255),
    city VARCHAR(100),
    type VARCHAR(50),
    min_admission_score INTEGER,
    relevance_score NUMERIC
) AS $
BEGIN
    RETURN QUERY
    SELECT 
        u.id,
        u.name,
        u.city,
        u.type,
        u.min_admission_score,
        (
            CASE WHEN p_cities IS NULL OR u.city = ANY(p_cities) THEN 1.0 ELSE 0.0 END +
            CASE WHEN p_faculties IS NULL OR u.faculties && p_faculties THEN 1.0 ELSE 0.0 END +
            CASE WHEN p_min_score IS NULL OR u.min_admission_score >= p_min_score THEN 1.0 ELSE 0.0 END
        ) as relevance_score
    FROM universities u
    WHERE u.is_active = true
        AND (p_type IS NULL OR u.type = p_type)
        AND (p_cities IS NULL OR u.city = ANY(p_cities))
        AND (p_min_score IS NULL OR u.min_admission_score >= p_min_score)
        AND (p_max_score IS NULL OR u.min_admission_score <= p_max_score)
        AND (p_faculties IS NULL OR u.faculties && p_faculties)
    ORDER BY relevance_score DESC, u.name
    LIMIT p_limit
    OFFSET p_offset;
END;
$ LANGUAGE plpgsql STABLE;
```

**Connection Pooling:**
```yaml
# application.yml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 20000
      idle-timeout: 300000
      max-lifetime: 1200000
      leak-detection-threshold: 60000
      pool-name: UniversityHikariPool
      data-source-properties:
        cachePrepStmts: true
        prepStmtCacheSize: 250
        prepStmtCacheSqlLimit: 2048
        useServerPrepStmts: true
        useLocalSessionState: true
        rewriteBatchedStatements: true
        cacheResultSetMetadata: true
        cacheServerConfiguration: true
        elideSetAutoCommits: true
        maintainTimeStats: false
```

### 9.3 Elasticsearch Optimization

**Index Templates:**
```json
{
  "index_templates": [
    {
      "name": "university-template",
      "index_patterns": ["universities*"],
      "template": {
        "settings": {
          "number_of_shards": 1,
          "number_of_replicas": 1,
          "index.max_result_window": 50000,
          "analysis": {
            "analyzer": {
              "turkish_analyzer": {
                "tokenizer": "standard",
                "filter": [
                  "lowercase",
                  "turkish_stop",
                  "turkish_stemmer"
                ]
              }
            }
          }
        },
        "mappings": {
          "dynamic": "strict",
          "properties": {
            "suggest": {
              "type": "completion",
              "analyzer": "turkish_analyzer",
              "contexts": [
                {
                  "name": "city",
                  "type": "category"
                }
              ]
            }
          }
        }
      }
    }
  ]
}
```

**Search Optimization:**
```java
@Service
public class OptimizedUniversitySearchService {
    
    public SearchResponse searchWithAggregations(StudentPreferences preferences) {
        SearchSourceBuilder searchSourceBuilder = new SearchSourceBuilder();
        
        // Use function score for relevance boosting
        FunctionScoreQueryBuilder functionScoreQuery = QueryBuilders
            .functionScoreQuery(buildBaseQuery(preferences))
            .add(ScoreFunctionBuilders.fieldValueFactorFunction("popularity_score")
                .factor(1.2f)
                .modifier(FieldValueFactorFunction.Modifier.SQRT))
            .add(ScoreFunctionBuilders.gaussDecayFunction("location", 
                preferences.getPreferredLocation())
                .setDecay(0.5)
                .setScale("50km"))
            .scoreMode(FunctionScoreQuery.ScoreMode.MULTIPLY)
            .boostMode(CombineFunction.MULTIPLY);
        
        searchSourceBuilder
            .query(functionScoreQuery)
            .size(20)
            .from(0)
            .timeout(TimeValue.timeValueSeconds(5))
            .trackTotalHits(false); // Performance optimization
        
        // Add aggregations for faceted search
        searchSourceBuilder
            .aggregation(AggregationBuilders.terms("cities").field("city.keyword").size(10))
            .aggregation(AggregationBuilders.terms("types").field("type").size(5))
            .aggregation(AggregationBuilders.range("score_ranges")
                .field("min_admission_score")
                .addRange("low", 0, 400)
                .addRange("medium", 400, 500)
                .addRange("high", 500, 600));
        
        return performSearch(searchSourceBuilder);
    }
}
```

## 10. Proje Teslim Kriterleri

### 10.1 Minimum Viable Product (MVP) Gereksinimler

**Zorunlu Özellikler:**
- ✅ Sesli chat interface (Next.js)
- ✅ Speech-to-text (Whisper API)
- ✅ Text-to-speech yanıtlar
- ✅ Üniversite arama (Elasticsearch)
- ✅ Öğrenci profili analizi (Fine-tuned LLM)
- ✅ Akıllı eşleştirme (GPT-4)
- ✅ PostgreSQL veri yönetimi
- ✅ RESTful API (Spring Boot)
- ✅ Docker containerization
- ✅ Temel güvenlik önlemleri

**Performans Kriterleri:**
- API yanıt süresi < 3 saniye
- Ses tanıma doğruluğu > %85
- Elasticsearch sorgu süresi < 500ms
- Sistem uptime > %99
- Concurrent user capacity: 100+

### 10.2 Kalite Standartları

**Kod Kalitesi:**
- Test coverage > %80
- SonarQube quality gate: PASS
- ESLint/Prettier compliance
- Type safety (TypeScript)
- Detailed API documentation

**Güvenlik:**
- OWASP security scan: PASS
- Input validation ve sanitization
- Rate limiting implementation
- Secure credential management
- HTTPS enforcement

**Ölçeklenebilirlik:**
- Horizontal scaling support
- Database connection pooling
- Redis caching implementation
- Load balancer ready
- Monitoring ve alerting

### 10.3 Dokümantasyon Gereksinimleri

**Teknik Dokümantasyon:**
- API documentation (OpenAPI/Swagger)
- Database schema documentation
- Deployment guide
- Architecture decision records
- Troubleshooting guide

**Kullanıcı Dokümantasyonu:**
- User manual
- FAQ section
- Video tutorials
- Support contact information

### 10.4 Teslim Edilecek Çıktılar

**Kaynak Kod:**
```
university-search-project/
├── README.md
├── docker-compose.yml
├── .github/workflows/
├── university-frontend/
├── university-backend/
├── infrastructure/
│   ├── k8s/
│   ├── monitoring/
│   └── scripts/
├── docs/
│   ├── api/
│   ├── architecture/
│   └── deployment/
└── tests/
    ├── e2e/
    ├── performance/
    └── security/
```

**Deployment Paketleri:**
- Docker images (tagged versions)
- Kubernetes manifests
- Helm charts
- Database migration scripts
- Configuration templates

**Test Sonuçları:**
- Unit test reports
- Integration test results
- E2E test screenshots/videos
- Performance test reports
- Security scan results

**Operasyonel Dokümantasyon:**
- Monitoring dashboards export
- Alerting rules configuration
- Backup/restore procedures
- Incident response playbook
- Capacity planning guide

### 10.5 Go-Live Checklist

**Pre-Production:**
- [ ] All tests passing
- [ ] Security audit completed
- [ ] Performance benchmarks met
- [ ] Data migration tested
- [ ] Backup procedures verified
- [ ] Monitoring setup validated
- [ ] SSL certificates configured
- [ ] DNS configuration completed

**Production Deployment:**
- [ ] Blue-green deployment executed
- [ ] Health checks passing
- [ ] Monitoring alerts configured
- [ ] Log aggregation working
- [ ] CDN configuration active
- [ ] Rate limiting active
- [ ] User acceptance testing completed
- [ ] Support team trained

**Post-Deployment:**
- [ ] Performance monitoring active
- [ ] Error tracking configured
- [ ] User feedback collection setup
- [ ] Analytics tracking enabled
- [ ] Support documentation available
- [ ] Incident response team ready

## 11. Sürdürülebilirlik ve Geliştirme

### 11.1 Roadmap

**Faz 1 (MVP - 4 hafta):**
- Temel chat functionality
- Basit üniversite arama
- Prototype deployment

**Faz 2 (Enhanced Features - 3 hafta):**
- Gelişmiş LLM entegrasyonu
- Performance optimizations
- Mobile responsiveness

**Faz 3 (Scale & Polish - 3 hafta):**
- Production deployment
- Advanced monitoring
- User feedback integration

**Faz 4 (Future Enhancements - Ongoing):**
- Multi-language support
- Advanced analytics
- Machine learning improvements
- Mobile app development

### 11.2 Maintenance Plan

**Daily Operations:**
- System health monitoring
- Performance metrics review
- Error log analysis
- User feedback processing

**Weekly Tasks:**
- Security patch updates
- Database maintenance
- Cache optimization
- Backup verification

**Monthly Activities:**
- Performance review
- Cost optimization
- Feature usage analysis
- Capacity planning

Bu proje dokümantasyonu, üniversite arama sisteminin her aşamasını detaylandırmaktadır. Projenin başarılı bir şekilde tamamlanması için tüm ekip üyelerinin bu dökümanı referans alması önerilir.

## 12. Ekler

### 12.1 Sample Data

**Universities Sample Data:**
```sql
INSERT INTO universities (name, city, type, faculties, min_admission_score, max_admission_score, description) VALUES
('İstanbul Teknik Üniversitesi', 'İstanbul', 'devlet', 
 ARRAY['Mühendislik', 'Mimarlık', 'Fen-Edebiyat'], 
 450, 520, 'Türkiye''nin en köklü teknik üniversitelerinden biri'),
 
('Boğaziçi Üniversitesi', 'İstanbul', 'devlet',
 ARRAY['Mühendislik', 'İktisadi ve İdari Bilimler', 'Fen-Edebiyat'],
 480, 550, 'İngilizce eğitim veren prestijli üniversite'),
 
('Orta Doğu Teknik Üniversitesi', 'Ankara', 'devlet',
 ARRAY['Mühendislik', 'Mimarlık', 'İktisadi ve İdari Bilimler'],
 460, 530, 'Teknik alanında uluslararası tanınırlığa sahip'),
 
('Koç Üniversitesi', 'İstanbul', 'özel',
 ARRAY['Mühendislik', 'İktisadi ve İdari Bilimler', 'Tıp'],
 420, 480, 'Özel sektörün önde gelen üniversitesi');
```

**Elasticsearch Bulk Data:**
```json
POST /_bulk
{"index":{"_index":"universities","_id":"1"}}
{"id":1,"name":"İstanbul Teknik Üniversitesi","city":"İstanbul","type":"devlet","faculties":["Mühendislik","Mimarlık"],"min_admission_score":450,"location":{"lat":41.1063,"lon":29.0289},"suggest":{"input":["İTU","İstanbul Teknik","Teknik Üniversite"],"contexts":{"city":["İstanbul"]}}}
{"index":{"_index":"universities","_id":"2"}}
{"id":2,"name":"Boğaziçi Üniversitesi","city":"İstanbul","type":"devlet","faculties":["Mühendislik","İktisadi ve İdari Bilimler"],"min_admission_score":480,"location":{"lat":41.0766,"lon":29.0469},"suggest":{"input":["Boğaziçi","BOUN"],"contexts":{"city":["İstanbul"]}}}
```

### 12.2 Environment Template

**.env.example:**
```bash
# Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_NAME=university_db
DB_USERNAME=postgres
DB_PASSWORD=your_password_here

# Elasticsearch Configuration
ELASTICSEARCH_HOST=localhost
ELASTICSEARCH_PORT=9200
ELASTICSEARCH_USERNAME=
ELASTICSEARCH_PASSWORD=

# Redis Configuration
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# OpenAI API Configuration
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_ORG_ID=your_org_id_here

# Custom LLM Configuration
CUSTOM_LLM_ENDPOINT=http://localhost:8000
CUSTOM_LLM_API_KEY=your_custom_llm_key_here
CUSTOM_LLM_MODEL=university-advisor-v1

# File Storage
AUDIO_STORAGE_PATH=./storage/audio
MODEL_STORAGE_PATH=./storage/models
MAX_AUDIO_FILE_SIZE=10MB

# Security
JWT_SECRET=your_jwt_secret_here
ENCRYPTION_KEY=your_encryption_key_here
CORS_ALLOWED_ORIGINS=http://localhost:3000,https://university-search.com

# Monitoring
PROMETHEUS_ENABLED=true
GRAFANA_ADMIN_PASSWORD=admin_password_here

# Rate Limiting
RATE_LIMIT_REQUESTS_PER_HOUR=1000
RATE_LIMIT_REQUESTS_PER_MINUTE=60

# Logging
LOG_LEVEL=INFO
LOG_FILE_PATH=./logs/application.log
```

### 12.3 API Testing Examples

**Postman Collection:**
```json
{
  "info": {
    "name": "University Search API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Chat API",
      "item": [
        {
          "name": "Process Chat Message",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"message\": \"Bilgisayar mühendisliği okumak istiyorum, İstanbul'da devlet üniversitesi tercih ederim\",\n  \"sessionId\": \"{{$guid}}\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/api/chat",
              "host": ["{{base_url}}"],
              "path": ["api", "chat"]
            }
          }
        },
        {
          "name": "Get Chat History",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/api/chat/history/{{session_id}}",
              "host": ["{{base_url}}"],
              "path": ["api", "chat", "history", "{{session_id}}"]
            }
          }
        }
      ]
    },
    {
      "name": "University Search",
      "item": [
        {
          "name": "Search Universities",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"query\": \"mühendislik\",\n  \"filters\": {\n    \"cities\": [\"istanbul\", \"ankara\"],\n    \"type\": \"devlet\",\n    \"scoreRange\": {\n      \"min\": 400,\n      \"max\": 500\n    }\n  },\n  \"pagination\": {\n    \"page\": 1,\n    \"size\": 20\n  }\n}"
            },
            "url": {
              "raw": "{{base_url}}/api/universities/search",
              "host": ["{{base_url}}"],
              "path": ["api", "universities", "search"]
            }
          }
        }
      ]
    }
  ],
  "variable": [
    {
      "key": "base_url",
      "value": "http://localhost:8080"
    }
  ]
}
```

### 12.4 Troubleshooting Guide

**Common Issues ve Solutions:**

**1. Elasticsearch Connection Issues:**
```bash
# Check Elasticsearch status
curl -X GET "localhost:9200/_cluster/health"

# Common solutions:
- Verify Elasticsearch is running: docker ps | grep elasticsearch
- Check network connectivity: telnet localhost 9200
- Verify index exists: curl -X GET "localhost:9200/universities/_mapping"
- Recreate index if needed: ./scripts/setup-elasticsearch.sh
```

**2. Database Connection Problems:**
```sql
-- Check PostgreSQL connections
SELECT * FROM pg_stat_activity WHERE datname = 'university_db';

-- Check connection pool status
SELECT state, count(*) FROM pg_stat_activity GROUP BY state;

-- Common solutions:
-- Restart PostgreSQL: docker restart university-postgres
-- Check connection string in application.yml
-- Verify user permissions: GRANT ALL ON DATABASE university_db TO postgres;
```

**3. OpenAI API Issues:**
```bash
# Test API key
curl -H "Authorization: Bearer $OPENAI_API_KEY" \
     https://api.openai.com/v1/models

# Common solutions:
- Verify API key is valid and not expired
- Check rate limits: https://platform.openai.com/account/usage
- Monitor error logs for specific error codes
- Implement exponential backoff for rate limiting
```

**4. Audio Processing Problems:**
```bash
# Check audio file format
file storage/audio/sample.wav

# Test Whisper API
curl -X POST \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@audio.wav" \
  -F "model=whisper-1" \
  https://api.openai.com/v1/audio/transcriptions

# Common solutions:
- Verify audio format is supported (wav, mp3, m4a)
- Check file size limits (25MB max)
- Ensure proper encoding (16-bit PCM recommended)
```

### 12.5 Performance Benchmarks

**Expected Performance Metrics:**

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| API Response Time | < 3s | Load testing with JMeter |
| Database Query Time | < 500ms | PostgreSQL slow query log |
| Elasticsearch Query | < 200ms | Elasticsearch slow log |
| Speech Recognition | < 5s | End-to-end timing |
| Text-to-Speech | < 3s | OpenAI API metrics |
| Concurrent Users | 100+ | Load testing |
| Memory Usage | < 2GB | Container monitoring |
| CPU Usage | < 70% | System monitoring |

**Load Testing Script:**
```bash
#!/bin/bash

# JMeter load test
jmeter -n -t tests/performance/university-search-load-test.jmx \
       -l results/load-test-results.jtl \
       -e -o results/load-test-report

# Analyze results
echo "Performance Test Results:"
echo "========================="
grep "summary" results/load-test-results.jtl | tail -1
```

### 12.6 Backup ve Recovery

**Database Backup Script:**
```bash
#!/bin/bash

# PostgreSQL backup
BACKUP_DIR="/backups/postgres"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="university_db"

mkdir -p $BACKUP_DIR

# Full database backup
pg_dump -h localhost -U postgres -d $DB_NAME \
        --verbose --clean --no-owner --no-privileges \
        > $BACKUP_DIR/university_db_$DATE.sql

# Compress backup
gzip $BACKUP_DIR/university_db_$DATE.sql

# Keep only last 30 days of backups
find $BACKUP_DIR -name "*.sql.gz" -mtime +30 -delete

echo "Backup completed: university_db_$DATE.sql.gz"
```

**Elasticsearch Backup:**
```bash
#!/bin/bash

# Create snapshot repository
curl -X PUT "localhost:9200/_snapshot/backup_repo" \
     -H 'Content-Type: application/json' \
     -d '{
       "type": "fs",
       "settings": {
         "location": "/usr/share/elasticsearch/backups"
       }
     }'

# Create snapshot
DATE=$(date +%Y%m%d_%H%M%S)
curl -X PUT "localhost:9200/_snapshot/backup_repo/snapshot_$DATE" \
     -H 'Content-Type: application/json' \
     -d '{
       "indices": "universities",
       "ignore_unavailable": true,
       "include_global_state": false
     }'
```

### 12.7 Code Quality Scripts

**Pre-commit Hook:**
```bash
#!/bin/sh
# .git/hooks/pre-commit

echo "Running pre-commit checks..."

# Backend checks
cd university-backend
echo "Running backend tests..."
./mvnw test
if [ $? -ne 0 ]; then
    echo "Backend tests failed!"
    exit 1
fi

echo "Running backend code quality checks..."
./mvnw spotbugs:check
if [ $? -ne 0 ]; then
    echo "Backend code quality check failed!"
    exit 1
fi

# Frontend checks
cd ../university-frontend
echo "Running frontend tests..."
npm test -- --watchAll=false
if [ $? -ne 0 ]; then
    echo "Frontend tests failed!"
    exit 1
fi

echo "Running linting..."
npm run lint
if [ $? -ne 0 ]; then
    echo "Linting failed!"
    exit 1
fi

echo "Running type checking..."
npm run type-check
if [ $? -ne 0 ]; then
    echo "Type checking failed!"
    exit 1
fi

echo "All checks passed!"
exit 0
```

### 12.8 Gösterge Paneli (Dashboard) Örnekleri

**Key Performance Indicators (KPIs):**

1. **System Health:**
   - API uptime (%)
   - Response time percentiles (P50, P95, P99)
   - Error rate (%)
   - Active user sessions

2. **Business Metrics:**
   - Daily active users
   - Search queries per day
   - University recommendation accuracy
   - User satisfaction score

3. **Technical Metrics:**
   - Database performance
   - Elasticsearch query performance
   - Cache hit rate
   - OpenAI API usage and costs

**Grafana Dashboard JSON:**
```json
{
  "dashboard": {
    "title": "University Search System Overview",
    "panels": [
      {
        "title": "System Uptime",
        "type": "stat",
        "targets": [
          {
            "expr": "up{job=\"university-api\"}",
            "legendFormat": "API Status"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "color": {
              "mode": "thresholds"
            },
            "thresholds": {
              "steps": [
                {"color": "red", "value": 0},
                {"color": "green", "value": 1}
              ]
            }
          }
        }
      }
    ]
  }
}
```

## 13. Sonuç ve Öneriler

Bu kapsamlı proje dokümantasyonu, üniversite arama sisteminin başarılı bir şekilde geliştirilmesi, deploy edilmesi ve sürdürülmesi için gerekli tüm bilgileri içermektedir.

### 13.1 Kritik Başarı Faktörleri

1. **Teknoloji Stack Uyumu:** Seçilen teknolojilerin birbirleriyle uyumlu çalışması
2. **Performance Optimizasyonu:** Elasticsearch ve veritabanı optimizasyonları
3. **Güvenlik:** API güvenliği ve veri koruma önlemleri
4. **Kullanıcı Deneyimi:** Sesli arayüzün doğal ve hızlı çalışması
5. **Ölçeklenebilirlik:** Artan kullanıcı yükünü karşılayabilme

### 13.2 Risk Azaltma Stratejileri

1. **LLM API Bağımlılığı:** Fallback mekanizmaları ve caching
2. **Performance Darboğazları:** Load testing ve monitoring
3. **Veri Kalitesi:** Veri validasyonu ve temizleme süreçleri
4. **Güvenlik Açıkları:** Regular security audits ve penetration testing

### 13.3 Gelecek Geliştirmeler

1. **Yapay Zeka İyileştirmeleri:**
   - Daha gelişmiş doğal dil işleme
   - Kişiselleştirilmiş öneriler
   - Sentiment analysis entegrasyonu

2. **Platform Genişletmeleri:**
   - Mobile uygulama geliştirme
   - Multi-language support
   - Social media entegrasyonları

3. **Analytics ve İntelligence:**
   - Advanced user behavior analytics
   - Predictive modeling
   - A/B testing framework

Bu proje dokümantasyonu, development team'inin projeyi başarılı bir şekilde tamamlaması için roadmap görevi görmektedir. Herhangi bir teknik sorun ya da belirsizlik durumunda bu dokümana referans olarak başvurulabilir.