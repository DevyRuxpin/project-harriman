# Project Harriman - Technical Architecture
**Date:** December 8, 2025

---

## 🏛️ System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │   Web App    │  │  Mobile App  │  │  API Client  │        │
│  │  (Next.js)   │  │  (Future)    │  │  (Future)    │        │
│  └──────────────┘  └──────────────┘  └──────────────┘        │
└────────────────────────────┬───────────────────────────────────┘
                             │ HTTPS/REST API
┌────────────────────────────▼───────────────────────────────────┐
│                      API Gateway Layer                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              FastAPI Application                          │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │  │
│  │  │  Auth    │  │  Rate    │  │  CORS    │              │  │
│  │  │  Middleware│ │  Limiter │  │  Handler │              │  │
│  │  └──────────┘  └──────────┘  └──────────┘              │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────┬───────────────────────────────────┘
                             │
┌────────────────────────────▼───────────────────────────────────┐
│                      Service Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │   AI Service │  │  Financial   │  │  Portfolio   │        │
│  │              │  │   Service    │  │   Service    │        │
│  │  - Ollama    │  │              │  │              │        │
│  │  - FinWorld  │  │  - Data Fetch│  │  - Optimization│      │
│  │  - FinRobot  │  │  - Analysis  │  │  - Risk Calc │        │
│  └──────────────┘  └──────────────┘  └──────────────┘        │
│  ┌──────────────┐  ┌──────────────┐                          │
│  │  Prospectus  │  │   Market     │                          │
│  │   Service    │  │   Service    │                          │
│  │              │  │              │                          │
│  │  - Template  │  │  - Real-time │                          │
│  │  - PDF Gen   │  │  - Historical│                          │
│  └──────────────┘  └──────────────┘                          │
└────────────────────────────┬───────────────────────────────────┘
                             │
┌────────────────────────────▼───────────────────────────────────┐
│                      Data Layer                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │  PostgreSQL  │  │   Redis      │  │  File Store  │        │
│  │              │  │   (Cache)    │  │              │        │
│  │  - User Data │  │              │  │  - PDFs      │        │
│  │  - Portfolios│  │  - API Cache │  │  - Documents │        │
│  │  - History   │  │  - Sessions  │  │              │        │
│  └──────────────┘  └──────────────┘  └──────────────┘        │
└────────────────────────────┬───────────────────────────────────┘
                             │
┌────────────────────────────▼───────────────────────────────────┐
│                   External Services                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │ Alpha Vantage│  │   Finnhub    │  │  Marketstack│        │
│  │   API        │  │     API      │  │     API     │        │
│  └──────────────┘  └──────────────┘  └──────────────┘        │
│  ┌──────────────┐  ┌──────────────┐                          │
│  │ Open Exchange│  │   CoinGecko  │                          │
│  │    Rates     │  │     API      │                          │
│  └──────────────┘  └──────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔌 API Design

### RESTful API Structure

#### Base URL
```
https://api.project-harriman.com/v1
```

#### Endpoints

##### Financial Advisor
```
POST   /api/v1/advisor/chat
GET    /api/v1/advisor/session/{session_id}
POST   /api/v1/advisor/analyze
GET    /api/v1/advisor/recommendations
```

##### Portfolio Management
```
GET    /api/v1/portfolios
POST   /api/v1/portfolios
GET    /api/v1/portfolios/{id}
PUT    /api/v1/portfolios/{id}
DELETE /api/v1/portfolios/{id}
POST   /api/v1/portfolios/{id}/optimize
GET    /api/v1/portfolios/{id}/performance
POST   /api/v1/portfolios/{id}/rebalance
```

##### Prospectus
```
POST   /api/v1/prospectus/generate
GET    /api/v1/prospectus/{id}
GET    /api/v1/prospectus/{id}/download
```

##### Market Data
```
GET    /api/v1/market/quote/{symbol}
GET    /api/v1/market/historical/{symbol}
GET    /api/v1/market/etf/{symbol}
GET    /api/v1/market/search
GET    /api/v1/market/trending
```

##### Financial Planning
```
POST   /api/v1/planning/analyze
POST   /api/v1/planning/goals
GET    /api/v1/planning/recommendations
```

### Request/Response Examples

#### Advisor Chat
```json
// Request
POST /api/v1/advisor/chat
{
  "message": "What's a good portfolio for a 30-year-old with moderate risk tolerance?",
  "context": {
    "age": 30,
    "risk_tolerance": "moderate",
    "investment_goals": ["retirement", "wealth_building"]
  }
}

// Response
{
  "response": "Based on your profile, I recommend...",
  "session_id": "abc123",
  "recommendations": [...],
  "confidence": 0.85
}
```

#### Portfolio Creation
```json
// Request
POST /api/v1/portfolios
{
  "name": "Retirement Portfolio",
  "risk_tolerance": "moderate",
  "investment_amount": 100000,
  "goals": ["retirement"],
  "time_horizon": 30
}

// Response
{
  "id": "port_123",
  "name": "Retirement Portfolio",
  "allocations": [
    {"asset": "SPY", "percentage": 40, "amount": 40000},
    {"asset": "BND", "percentage": 30, "amount": 30000},
    ...
  ],
  "expected_return": 0.08,
  "risk_score": 0.65
}
```

---

## 🗄️ Database Schema

### Core Tables

#### Users
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    preferences JSONB
);
```

#### Portfolios
```sql
CREATE TABLE portfolios (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    name VARCHAR(255) NOT NULL,
    risk_tolerance VARCHAR(50),
    total_value DECIMAL(15, 2),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Portfolio Holdings
```sql
CREATE TABLE portfolio_holdings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    portfolio_id UUID REFERENCES portfolios(id),
    symbol VARCHAR(20) NOT NULL,
    quantity DECIMAL(15, 6),
    purchase_price DECIMAL(15, 2),
    current_price DECIMAL(15, 2),
    allocation_percentage DECIMAL(5, 2),
    asset_type VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### Advisor Sessions
```sql
CREATE TABLE advisor_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    session_data JSONB,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Prospectus Documents
```sql
CREATE TABLE prospectus_documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    portfolio_id UUID REFERENCES portfolios(id),
    file_path VARCHAR(500),
    generated_at TIMESTAMP DEFAULT NOW(),
    version INTEGER DEFAULT 1
);
```

#### Market Data Cache
```sql
CREATE TABLE market_data_cache (
    symbol VARCHAR(20) PRIMARY KEY,
    data JSONB NOT NULL,
    cached_at TIMESTAMP DEFAULT NOW(),
    expires_at TIMESTAMP NOT NULL
);
```

---

## 🔄 Data Flow

### Portfolio Creation Flow

```
User Input
    │
    ▼
Frontend Form
    │
    ▼
POST /api/v1/portfolios
    │
    ▼
Portfolio Service
    │
    ├──► Fetch Market Data (cached)
    ├──► Risk Assessment
    ├──► AI Advisor Consultation
    └──► Portfolio Optimization
    │
    ▼
Database (Save Portfolio)
    │
    ▼
Response to Frontend
    │
    ▼
Display Portfolio + Generate Prospectus Option
```

### AI Advisor Flow

```
User Message
    │
    ▼
POST /api/v1/advisor/chat
    │
    ▼
AI Service
    │
    ├──► Load User Context
    ├──► Fetch Relevant Market Data
    ├──► Build Prompt
    └──► Call Ollama LLM
    │
    ▼
Format Response
    │
    ├──► Extract Recommendations
    ├──► Generate Portfolio Suggestions
    └──► Calculate Confidence
    │
    ▼
Save Session
    │
    ▼
Return Response
```

### Prospectus Generation Flow

```
User Request
    │
    ▼
POST /api/v1/prospectus/generate
    │
    ▼
Prospectus Service
    │
    ├──► Load Portfolio Data
    ├──► Fetch Market Data
    ├──► Calculate Metrics
    ├──► Generate Risk Analysis
    └──► Create PDF
    │
    ▼
Save to File Store
    │
    ▼
Save Metadata to Database
    │
    ▼
Return Download Link
```

---

## 🔐 Security Architecture

### Authentication & Authorization
- **Stateless JWT**: Token-based authentication
- **API Keys**: For external API access (if needed)
- **Rate Limiting**: Per-user and per-IP limits
- **CORS**: Configured for frontend domain

### Data Protection
- **Encryption at Rest**: Database encryption
- **Encryption in Transit**: TLS 1.3
- **Input Validation**: Pydantic schemas
- **SQL Injection Prevention**: SQLAlchemy ORM
- **XSS Protection**: React's built-in escaping

### API Security
```python
# Example middleware
@app.middleware("http")
async def security_headers(request: Request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    return response
```

---

## ⚡ Performance Optimization

### Caching Strategy

#### API Response Caching
- **Redis**: Cache frequently accessed data
- **TTL**: 1 hour for market data, 24 hours for static data
- **Cache Keys**: `{service}:{resource}:{params}`

#### Database Optimization
- **Indexes**: On frequently queried columns
- **Connection Pooling**: SQLAlchemy connection pool
- **Query Optimization**: Eager loading, select_related

#### Frontend Optimization
- **Code Splitting**: Next.js automatic code splitting
- **Image Optimization**: Next.js Image component
- **Static Generation**: ISR for market data pages
- **CDN**: Vercel Edge Network

### Rate Limiting

```python
# Example rate limiter
from slowapi import Limiter

limiter = Limiter(
    key_func=get_remote_address,
    default_limits=["100/hour"]
)

@app.post("/api/v1/advisor/chat")
@limiter.limit("10/minute")
async def chat(request: Request):
    ...
```

---

## 🔄 Error Handling

### Error Response Format
```json
{
  "error": {
    "code": "PORTFOLIO_NOT_FOUND",
    "message": "Portfolio with ID 'xyz' not found",
    "details": {},
    "timestamp": "2025-12-08T10:30:00Z"
  }
}
```

### Error Codes
- `VALIDATION_ERROR`: Input validation failed
- `NOT_FOUND`: Resource not found
- `RATE_LIMIT_EXCEEDED`: API rate limit exceeded
- `EXTERNAL_API_ERROR`: External API failure
- `AI_SERVICE_ERROR`: AI service unavailable
- `DATABASE_ERROR`: Database operation failed

---

## 📊 Monitoring & Logging

### Logging Strategy
- **Structured Logging**: JSON format
- **Log Levels**: DEBUG, INFO, WARNING, ERROR, CRITICAL
- **Log Aggregation**: Centralized logging service

### Metrics
- **API Response Times**: Track endpoint performance
- **Error Rates**: Monitor error frequency
- **Cache Hit Rates**: Optimize caching
- **External API Usage**: Track API quota usage

### Health Checks
```
GET /health
GET /health/db
GET /health/redis
GET /health/external-apis
```

---

## 🚀 Deployment Architecture

### Production Setup

```
┌─────────────────────────────────────────┐
│           Vercel (Frontend)             │
│  - Next.js Application                  │
│  - Edge Functions                        │
│  - Automatic Deployments                 │
└─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────┐
│        Railway/Render (Backend)          │
│  - FastAPI Application                   │
│  - Auto-scaling                          │
│  - Health Monitoring                     │
└─────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
┌──────────────┐        ┌──────────────┐
│  Supabase    │        │   Redis      │
│  PostgreSQL  │        │   (Cache)    │
└──────────────┘        └──────────────┘
```

### Environment Variables

#### Backend
```env
DATABASE_URL=postgresql://...
REDIS_URL=redis://...
OLLAMA_BASE_URL=http://localhost:11434
ALPHA_VANTAGE_API_KEY=...
FINNHUB_API_KEY=...
MARKETSTACK_API_KEY=...
SECRET_KEY=...
ENVIRONMENT=production
```

#### Frontend
```env
NEXT_PUBLIC_API_URL=https://api.project-harriman.com
NEXT_PUBLIC_ENVIRONMENT=production
```

---

## 🔧 Development Tools

### Local Development
- **Docker Compose**: Local services
- **Hot Reload**: FastAPI reload, Next.js Fast Refresh
- **Database Migrations**: Alembic
- **Type Checking**: mypy, TypeScript

### CI/CD Pipeline
```yaml
# GitHub Actions example
name: CI/CD
on: [push, pull_request]
jobs:
  test:
    - Run tests
    - Lint code
    - Type check
  deploy:
    - Deploy to staging
    - Run E2E tests
    - Deploy to production
```

---

**Document Version**: 1.0  
**Last Updated**: December 8, 2025

