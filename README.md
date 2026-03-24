# Test Student Sentiment API

[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.68.0+-00a393.svg)](https://fastapi.tiangolo.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![Tests](https://img.shields.io/badge/tests-passing-brightgreen.svg)]()
[![Docker](https://img.shields.io/badge/docker-supported-blue.svg)](https://www.docker.com/)

A high-performance sentiment analysis API specifically designed for analyzing student feedback and educational content. Built with custom trained machine learning models and intelligent caching for optimal performance.

## Features

- 🚀 **High Performance**: Built with FastAPI for lightning-fast API responses
- 🧠 **Custom ML Models**: Trained specifically on educational and student feedback data
- 💾 **Intelligent Caching**: Redis-based caching system for frequently analyzed text
- 📊 **Detailed Analytics**: Confidence scores, emotion breakdown, and sentiment trends
- 🔍 **Batch Processing**: Analyze multiple texts in a single request
- 📈 **Real-time Monitoring**: Built-in metrics and health checks
- 🐳 **Docker Ready**: Containerized deployment with Docker Compose
- 📚 **Interactive Documentation**: Auto-generated OpenAPI/Swagger documentation

## Installation

### Prerequisites

- Python 3.8+
- Redis (for caching)
- Docker (optional, for containerized deployment)

### Local Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/test-student-sentiment-api.git
cd test-student-sentiment-api
```

2. Create and activate a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

5. Start Redis server:
```bash
redis-server
```

6. Run the application:
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### Docker Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/test-student-sentiment-api.git
cd test-student-sentiment-api
```

2. Build and run with Docker Compose:
```bash
docker-compose up --build
```

## Usage

### Basic API Usage

The API will be available at `http://localhost:8000`. Interactive documentation is available at `http://localhost:8000/docs`.

#### Analyze Single Text

```bash
curl -X POST "http://localhost:8000/analyze" \
     -H "Content-Type: application/json" \
     -d '{"text": "I really enjoyed this class! The professor was amazing."}'
```

Response:
```json
{
  "sentiment": "positive",
  "confidence": 0.92,
  "score": 0.85,
  "emotions": {
    "joy": 0.78,
    "trust": 0.65,
    "surprise": 0.12,
    "fear": 0.02,
    "sadness": 0.01,
    "disgust": 0.01,
    "anger": 0.01,
    "anticipation": 0.45
  },
  "processing_time": 0.023
}
```

#### Batch Analysis

```bash
curl -X POST "http://localhost:8000/analyze/batch" \
     -H "Content-Type: application/json" \
     -d '{
       "texts": [
         "The homework was too difficult",
         "Great learning experience!",
         "Could use more examples in lectures"
       ]
     }'
```

#### Python Client Example

```python
import requests
import json

# Single text analysis
response = requests.post(
    "http://localhost:8000/analyze",
    json={"text": "This course exceeded my expectations!"}
)
result = response.json()
print(f"Sentiment: {result['sentiment']} (confidence: {result['confidence']:.2f})")

# Batch analysis
texts = [
    "The material was well-organized",
    "Too much reading required",
    "Interactive sessions were helpful"
]
batch_response = requests.post(
    "http://localhost:8000/analyze/batch",
    json={"texts": texts}
)
results = batch_response.json()
for i, result in enumerate(results['analyses']):
    print(f"Text {i+1}: {result['sentiment']} ({result['score']:.2f})")
```

### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/analyze` | POST | Analyze sentiment of a single text |
| `/analyze/batch` | POST | Analyze sentiment of multiple texts |
| `/health` | GET | Health check endpoint |
| `/metrics` | GET | API usage metrics |
| `/docs` | GET | Interactive API documentation |

## Architecture

### System Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client App    │───▶│   FastAPI App   │───▶│   ML Pipeline   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │                         │
                              ▼                         ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │  Redis Cache    │    │ Custom Models   │
                       └─────────────────┘    └