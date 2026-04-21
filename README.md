# salesagent

# Merchant Sales Analytics AI Agent

> **Agentic AI system for merchant sales performance analysis, forecasting, and strategic decision-making.**
> Built with LangGraph, FastMCP, FastAPI, and GPT-4.1 — fully runnable locally with sample data.

---

## Architecture Overview

The system implements a **Supervisor-Worker multi-agent pattern** using LangGraph, where a routing supervisor dispatches queries to specialist agents, each equipped with FastMCP tools for structured data access.

```
User → FastAPI Gateway → Supervisor Agent (LangGraph)
                              ├── Sales Analysis Agent   → [sales_query, product_analysis, customer_segment]
                              ├── Forecasting Agent      → [forecast_tool, sales_query]
                              └── Insight Agent          → [report_generator, sales_query, customer_segment]
                                        ↓
                              SQLite Sales Database (2,000 transactions, 200 customers, 25 products)
```

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **LLM** | GPT-4.1-mini (OpenAI) | Core language model |
| **Orchestration** | LangGraph 0.4 | Multi-agent state graph |
| **Agent Framework** | LangChain 0.3 | ReAct agents, tool binding |
| **Tool Protocol** | FastMCP 2.5 | Structured tool integration |
| **API** | FastAPI 0.115 | REST microservices + streaming |
| **Database** | SQLite / PostgreSQL | Sales transaction store |
| **Session Memory** | Redis | Conversation history |
| **MLOps** | MLflow 2.22 | Experiment tracking & evaluation |
| **Monitoring** | Prometheus + Grafana | Metrics & alerting |
| **Containerisation** | Docker + Kubernetes | Scalable deployment |
| **Testing** | Pytest + custom eval | Unit, integration, LLM evaluation |

---

## Project Structure

```
merchant-ai-agent/
├── src/
│   ├── agent/
│   │   ├── graph.py          # LangGraph multi-agent orchestration
│   │   └── prompts.py        # Prompt engineering templates & registry
│   ├── api/
│   │   ├── main.py           # FastAPI production server
│   │   └── demo_app.py       # Self-contained demo UI
│   ├── mcp_tools/
│   │   └── merchant_tools.py # FastMCP tool server (5 tools)
│   └── models/
│       └── schemas.py        # Pydantic request/response models
├── data/
│   └── sample/
│       ├── generate_sample_data.py  # Sample data generator
│       └── merchant_sales.db        # SQLite database (auto-generated)
├── tests/
│   └── unit/
│       ├── test_mcp_tools.py  # 15 tool unit tests
│       └── test_prompts.py    # 7 prompt registry tests
├── mlops/
│   └── pipelines/
│       └── evaluation_pipeline.py  # LLM evaluation + MLflow tracking
├── deployment/
│   ├── docker/
│   │   ├── Dockerfile
│   │   └── docker-compose.yml
│   └── kubernetes/
│       └── deployment.yaml
├── docs/
│   └── diagrams/
│       ├── architecture.png   # System architecture diagram
│       ├── agent_flow.png     # LangGraph agent flow
│       └── mlops_pipeline.png # MLOps pipeline diagram
├── scripts/
│   └── run_local.sh           # One-command local runner
├── requirements.txt
└── .env.example
```

---

## Quick Start — Local Setup

### 1. Prerequisites

```bash
python3.11+, pip3, git
```

### 2. Clone and Install

```bash
git clone <repo-url>
cd merchant-ai-agent
pip3 install -r requirements.txt
```

### 3. Configure Environment

```bash
cp .env.example .env
# Edit .env and set your OPENAI_API_KEY
```

### 4. Generate Sample Data

```bash
python3 data/sample/generate_sample_data.py
```

This creates a SQLite database with:
- **25 products** across 5 categories (Electronics, Clothing, Home & Garden, Books, Sports)
- **200 customers** across 5 segments (Premium, VIP, Regular, New, Returning)
- **2,000 sales transactions** over 365 days
- **5 sales channels** (Online, In-Store, Mobile App, Marketplace, Partner)
- **5 regions** (North, South, East, West, Central)

### 5. Run the Demo

```bash
# Interactive demo UI (no API key required for demo mode)
./scripts/run_local.sh demo
# → Open http://localhost:8080

# Full API server with LLM (requires OPENAI_API_KEY)
./scripts/run_local.sh api
# → Open http://localhost:8000/docs

# Run all tests
./scripts/run_local.sh test

# Run LLM evaluation pipeline (requires OPENAI_API_KEY)
./scripts/run_local.sh eval
```

---

## FastMCP Tools

The system exposes 5 structured tools via FastMCP:

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `sales_query_tool` | Revenue, profit, orders, channel metrics | `start_date`, `end_date`, `channel`, `category` |
| `product_analysis_tool` | Top products, category breakdown, margins | `start_date`, `end_date`, `top_n`, `sort_by` |
| `customer_segment_tool` | Segment analysis, top customers, regions | `start_date`, `end_date`, `segment` |
| `forecast_tool` | Moving-average revenue/profit forecast | `forecast_days`, `metric` |
| `report_generator_tool` | Executive summary, weekly/monthly reports | `report_type`, `start_date`, `end_date` |

---

## Agentic Orchestration — LangGraph

The system uses a **Supervisor-Worker pattern**:

```python
# Supervisor routes based on intent
{"agent": "sales_agent", "reasoning": "Query mentions revenue and channel performance"}

# Each specialist agent follows Chain-of-Thought:
# 1. Identify time period → 2. Select tools → 3. Execute → 4. Synthesise → 5. Recommend
```

**Agent Routing Logic:**
- `sales_agent` → queries containing: revenue, sales, orders, transactions, products, customers
- `forecast_agent` → queries containing: forecast, predict, next week/month, trend, projection
- `insight_agent` → queries containing: recommend, strategy, summary, report, insight, why

---

## Prompt Engineering Best Practices

All prompts follow these principles:

1. **Role Specification** — explicit domain expertise (e.g., "Senior Sales Analytics Specialist with 10+ years")
2. **Chain-of-Thought** — numbered reasoning steps for complex queries
3. **Output Format Constraints** — structured markdown with tables
4. **Few-Shot Examples** — 2 examples per agent for query-response patterns
5. **Guardrails** — explicit rules against hallucination, fabricated figures, and financial guarantees
6. **Version Registry** — all prompts versioned (v1.0) and retrievable by name

---

## MLOps & Evaluation Framework

### Evaluation Metrics

| Metric | Description | Target |
|--------|-------------|--------|
| **Pass Rate** | % of test cases scoring ≥ 60 | ≥ 80% |
| **Routing Accuracy** | Correct agent selection | ≥ 90% |
| **Keyword Coverage** | Expected terms in response | ≥ 70% |
| **Latency Budget** | Response within time limit | ≤ 15s |
| **Hallucination Rate** | Fabricated data signals | ≤ 5% |
| **Bias Rate** | Biased language detection | ≤ 2% |

### Test Suite (8 Test Cases)

| ID | Category | Expected Agent |
|----|----------|---------------|
| TC-001 | Sales Analysis | sales_agent |
| TC-002 | Product Analysis | sales_agent |
| TC-003 | Forecasting | forecast_agent |
| TC-004 | Customer Analysis | sales_agent |
| TC-005 | Strategic Insight | insight_agent |
| TC-006 | Channel Analysis | sales_agent |
| TC-007 | Trend Analysis | forecast_agent |
| TC-008 | Report Generation | insight_agent |

### Running Evaluation

```bash
# Run evaluation pipeline (logs to MLflow)
python3 mlops/pipelines/evaluation_pipeline.py

# View results in MLflow UI
mlflow ui --port 5000
# → http://localhost:5000
```

---

## API Reference

### Chat Endpoint

```bash
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Authorization: Bearer demo-merchant-key-2024" \
  -H "Content-Type: application/json" \
  -d '{"message": "What was our revenue last month?", "session_id": "demo-001"}'
```

**Response:**
```json
{
  "response": "## Sales Performance — Last 30 Days\n...",
  "agent_used": "sales_agent",
  "routing_reasoning": "Query mentions revenue and time period",
  "session_id": "demo-001",
  "latency_ms": 2341.5
}
```

### Analytics Endpoints

```bash
# Direct sales query
POST /api/v1/analytics/sales
# Forecast
POST /api/v1/analytics/forecast
# Report
POST /api/v1/analytics/report
# Products
GET  /api/v1/analytics/products
# Customers
GET  /api/v1/analytics/customers
```

---

## Docker Deployment

```bash
# Build and run all services
cd deployment/docker
docker-compose up -d

# Services:
# - merchant-api:   http://localhost:8000  (FastAPI + LLM agent)
# - merchant-demo:  http://localhost:8080  (Demo UI)
# - mlflow:         http://localhost:5000  (Experiment tracking)
# - redis:          localhost:6379         (Session memory)
```

---

## Kubernetes Deployment

```bash
# Apply all manifests
kubectl apply -f deployment/kubernetes/deployment.yaml

# Check status
kubectl get pods -n merchant-ai
kubectl get services -n merchant-ai

# Scale API pods
kubectl scale deployment merchant-api --replicas=5 -n merchant-ai
```

---

## Sample Queries to Try

| Query | Expected Agent |
|-------|---------------|
| "What was our total revenue last month?" | sales_agent |
| "Which products are our top 5 performers?" | sales_agent |
| "Forecast our revenue for the next 30 days" | forecast_agent |
| "Is our revenue trending up or down?" | forecast_agent |
| "Give me an executive summary of our business" | insight_agent |
| "What are your strategic recommendations?" | insight_agent |
| "Which sales channel drives the most revenue?" | sales_agent |
| "Who are our most valuable customers?" | sales_agent |
| "Generate a monthly business report" | insight_agent |

---

## Testing

```bash
# Run all unit tests (22 tests)
pytest tests/unit/ -v

# Run with coverage
pytest tests/unit/ --cov=src --cov-report=html

# Run specific test class
pytest tests/unit/test_mcp_tools.py::TestSalesQueryTool -v
```

---

AWS:

| Component            | Files                           | Description                                                         |
| -------------------- | ------------------------------- | ------------------------------------------------------------------- |
| **Terraform IaC**    | 18 `.tf` files across 7 modules | VPC, ECS/Fargate, RDS, ElastiCache, S3, Secrets Manager, CloudWatch |
| **AWS CDK**          | 6 Python stacks                 | Type-safe alternative to Terraform — one `cdk deploy --all`         |
| **CI/CD Pipelines**  | 2 GitHub Actions workflows      | Auto-test → build → push ECR → deploy ECS → smoke test              |
| **Database Layer**   | `database.py`                   | Auto-detects SQLite (local) vs PostgreSQL (AWS RDS)                 |
| **Observability**    | `observability.py`              | Prometheus + CloudWatch + X-Ray + cost tracking                     |
| **Middleware**       | `aws_middleware.py`             | X-Ray tracing, structured JSON logs, Redis sessions                 |
| **Deploy Script**    | `deploy.sh`                     | 7-step one-command deploy with smoke tests                          |
| **Migration Script** | `migrate_to_rds.py`             | Export SQLite → CSV → import to RDS                                 |

One-Command AWS Deployment
Bash
# Set credentials
export OPENAI_API_KEY="sk-your-key"
export AWS_REGION="us-east-1"

# Deploy to dev (~15 min)
./deployment/aws/scripts/deploy.sh dev

# Deploy to prod
./deployment/aws/scripts/deploy.sh prod
AWS Architecture Highlights
3-tier VPC — Public (ALB), Private (ECS), Isolated (RDS + Redis)
ECS Fargate — Serverless containers with auto-scaling (CPU/Memory triggers)
RDS PostgreSQL 15 — Multi-AZ in prod, auto-backup, Performance Insights
ElastiCache Redis 7 — Session store with failover in prod
Secrets Manager — All credentials auto-rotated, never in code
CloudWatch — Pre-built dashboard, 6 alarms, SNS email alerts
AWS X-Ray — Distributed tracing on every API request
CI/CD — Push to main → auto-deploy to prod (with approval gate)

Cost
| Environment    | Monthly Estimate |
| -------------- | ---------------- |
| **Dev**        | \~$68/month      |
| **Production** | \~$270/month     |

Use FARGATE_SPOT for dev to cut compute costs by up to 70%.
========================================
