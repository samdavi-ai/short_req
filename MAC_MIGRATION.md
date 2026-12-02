# MacBook Pro M5 (Apple Silicon ARM64) Migration Guide

## 1. Project Description
Airport Surveillance Platform (`short_req`) — Real-time CV & monitoring platform (YOLOv8, Re-ID/Milvus, FastAPI, Celery/Redis, PostgreSQL, React/Three.js).

## 2. Supported Operating Systems
macOS (Apple Silicon ARM64) with Docker Desktop + MPS/CPU; Linux x86_64 with NVIDIA GPU (`docker-compose.gpu.yml`).

## 3. Python Version
Python 3.11–3.12

## 4. Node.js Version
Node.js 20+ LTS (`frontend/` + root `pptxgenjs`)

## 5. Dependencies
Backend: FastAPI, SQLAlchemy, PostgreSQL (`psycopg`), Redis, Celery, Prometheus. Processing: `ultralytics`, `onnxruntime`, `pymilvus`, `torch`, `torchvision`, `lap`. Frontend: React 18, Three.js / R3F, Recharts.

## 6. Installation Commands
```bash
cd backend && python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
cd ../frontend && npm install
```

## 7. Environment Configuration
Copy `.env.example` to `.env` for PostgreSQL, Redis, Milvus, and JWT keys.

## 8. Database Setup
PostgreSQL (`config/postgresql/init.sql`, `schema_dump.sql`), Redis, Milvus vector DB.

## 9. Docker Requirements
Use `docker-compose.yml` on macOS ARM64; do NOT use `docker-compose.gpu.yml` (NVIDIA Container Toolkit required).

## 10. Hardware Requirements
16+ GB RAM recommended for Docker + PostgreSQL + Redis + Milvus + CV workers.

## 11. Model Download Instructions
YOLOv8 weights download via `ultralytics`; ONNX runtime runs on CPU/CoreML on macOS.

## 12. Execution Commands
```bash
docker compose up -d
cd frontend && npm run dev
```

## 13. Testing Commands
```bash
pytest tests/
```

## 14. Known Migration Limitations
`docker-compose.gpu.yml` requires NVIDIA CUDA/Linux. On MacBook Pro M5 run `processing/` natively with PyTorch `mps` or CPU Docker containers; `lap` may require `xcode-select --install` to compile.
