# Project Harriman - Setup Guide
**Date:** December 8, 2025

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.11+**: [Download Python](https://www.python.org/downloads/)
- **Node.js 18+**: [Download Node.js](https://nodejs.org/)
- **PostgreSQL 14+**: [Download PostgreSQL](https://www.postgresql.org/download/)
- **Git**: [Download Git](https://git-scm.com/downloads)
- **Docker & Docker Compose** (Optional): [Download Docker](https://www.docker.com/get-started)

---

## 🚀 Quick Setup (Recommended)

### Option 1: Docker Setup (Easiest)

1. **Clone the repository**
```bash
git clone <repository-url>
cd project-harriman
```

2. **Start services with Docker Compose**
```bash
docker-compose up -d
```

3. **Set up the database**
```bash
docker-compose exec backend alembic upgrade head
```

4. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8000
   - API Docs: http://localhost:8000/docs

### Option 2: Manual Setup

#### Step 1: Backend Setup

1. **Navigate to backend directory**
```bash
cd backend
```

2. **Create virtual environment**
```bash
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration
```

5. **Set up database**
```bash
# Create database
createdb harriman_db

# Run migrations
alembic upgrade head
```

6. **Start backend server**
```bash
uvicorn app.main:app --reload
```

Backend will be available at: http://localhost:8000

#### Step 2: Frontend Setup

1. **Navigate to frontend directory** (in a new terminal)
```bash
cd frontend
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env.local
# Edit .env.local with your configuration
```

4. **Start development server**
```bash
npm run dev
```

Frontend will be available at: http://localhost:3000

#### Step 3: Install Ollama (AI Service)

1. **Install Ollama**
```bash
# macOS/Linux
curl -fsSL https://ollama.ai/install.sh | sh

# Windows
# Download from https://ollama.ai/download
```

2. **Pull a language model**
```bash
# Recommended: Llama 3.1 (8B or 70B)
ollama pull llama3.1:8b

# Or Mistral (lighter option)
ollama pull mistral:7b
```

3. **Verify installation**
```bash
ollama run llama3.1:8b "Hello, can you help with financial advice?"
```

4. **Start Ollama service** (if not running automatically)
```bash
ollama serve
```

---

## 🔑 Environment Variables

### Backend (.env)

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/harriman_db

# Redis (optional, for caching)
REDIS_URL=redis://localhost:6379

# Ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.1:8b

# Financial APIs (Get free API keys)
ALPHA_VANTAGE_API_KEY=your_key_here
FINNHUB_API_KEY=your_key_here
MARKETSTACK_API_KEY=your_key_here

# Security
SECRET_KEY=your_secret_key_here
ALGORITHM=HS256

# Environment
ENVIRONMENT=development
DEBUG=True

# CORS
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001
```

### Frontend (.env.local)

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_ENVIRONMENT=development
```

---

## 🔐 Getting Free API Keys

### Alpha Vantage
1. Visit: https://www.alphavantage.co/support/#api-key
2. Fill out the form
3. Get your free API key (25 calls/day)

### Finnhub
1. Visit: https://finnhub.io/register
2. Sign up for free account
3. Get your API key (60 calls/minute)

### Marketstack
1. Visit: https://marketstack.com/signup/free
2. Sign up for free account
3. Get your API key (1,000 calls/month)

---

## 🧪 Testing the Setup

### Test Backend

1. **Check API health**
```bash
curl http://localhost:8000/health
```

2. **Check API documentation**
   - Visit: http://localhost:8000/docs
   - Interactive API documentation (Swagger UI)

3. **Test database connection**
```bash
curl http://localhost:8000/health/db
```

### Test Frontend

1. **Visit the application**
   - Open: http://localhost:3000
   - You should see the dashboard

2. **Check API connection**
   - Open browser console
   - Look for any connection errors

### Test Ollama

```bash
# Test via curl
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.1:8b",
  "prompt": "What is a good investment strategy?",
  "stream": false
}'
```

---

## 🐛 Troubleshooting

### Backend Issues

**Problem**: Database connection error
```bash
# Solution: Check PostgreSQL is running
pg_isready

# Check DATABASE_URL in .env
# Ensure database exists
createdb harriman_db
```

**Problem**: Module not found errors
```bash
# Solution: Ensure virtual environment is activated
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

# Reinstall dependencies
pip install -r requirements.txt
```

**Problem**: Port 8000 already in use
```bash
# Solution: Use a different port
uvicorn app.main:app --reload --port 8001
```

### Frontend Issues

**Problem**: Cannot connect to API
```bash
# Solution: Check NEXT_PUBLIC_API_URL in .env.local
# Ensure backend is running
# Check CORS settings in backend
```

**Problem**: Build errors
```bash
# Solution: Clear cache and reinstall
rm -rf .next node_modules
npm install
```

### Ollama Issues

**Problem**: Ollama not responding
```bash
# Solution: Check if Ollama is running
ollama serve

# Check if model is downloaded
ollama list

# Pull model if missing
ollama pull llama3.1:8b
```

**Problem**: Model too slow
```bash
# Solution: Use a smaller model
ollama pull mistral:7b
# Or use quantized version
ollama pull llama3.1:8b-instruct-q4_0
```

### Docker Issues

**Problem**: Containers won't start
```bash
# Solution: Check Docker is running
docker ps

# Rebuild containers
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

**Problem**: Database migrations fail
```bash
# Solution: Run migrations manually
docker-compose exec backend alembic upgrade head
```

---

## 📊 Database Setup

### Initial Migration

```bash
cd backend
alembic upgrade head
```

### Create New Migration

```bash
alembic revision --autogenerate -m "Description"
alembic upgrade head
```

### Reset Database (Development Only)

```bash
# Drop and recreate
dropdb harriman_db
createdb harriman_db
alembic upgrade head
```

---

## 🔄 Development Workflow

### Backend Development

1. **Make changes to code**
2. **Backend auto-reloads** (if using --reload flag)
3. **Test endpoints** at http://localhost:8000/docs
4. **Run tests**
```bash
pytest
```

### Frontend Development

1. **Make changes to code**
2. **Frontend hot-reloads** automatically
3. **Check browser console** for errors
4. **Run tests**
```bash
npm test
```

### Database Changes

1. **Modify models** in `backend/app/models/`
2. **Create migration**
```bash
alembic revision --autogenerate -m "Add new table"
```
3. **Apply migration**
```bash
alembic upgrade head
```

---

## 🚀 Production Setup

### Backend Deployment

1. **Set environment variables** on hosting platform
2. **Build Docker image** (if using Docker)
3. **Run migrations**
```bash
alembic upgrade head
```
4. **Start server** with production settings

### Frontend Deployment

1. **Build for production**
```bash
npm run build
```
2. **Deploy to Vercel** (recommended for Next.js)
   - Connect GitHub repository
   - Set environment variables
   - Deploy automatically

---

## 📚 Next Steps

After setup is complete:

1. **Read the Project Plan**: [PROJECT_PLAN.md](./PROJECT_PLAN.md)
2. **Review Architecture**: [ARCHITECTURE.md](./ARCHITECTURE.md)
3. **Start Development**: Follow Phase 1 in the project plan
4. **Join the Community**: (if applicable)

---

## 💡 Tips

- **Use Docker**: Simplifies setup and ensures consistency
- **Monitor API Limits**: Free APIs have rate limits
- **Cache Aggressively**: Reduce API calls with Redis caching
- **Use TypeScript**: Better code quality and IDE support
- **Write Tests**: Ensure code quality and prevent regressions

---

**Need Help?** Open an issue on GitHub or check the documentation.

**Last Updated**: December 8, 2025

