# Project Harriman - Quick Start Summary
**Date:** December 8, 2025

---

## 🎯 What is Project Harriman?

An AI-powered financial advisor platform that provides:
- 🤖 Personalized financial advice using local LLMs
- 📊 Custom investment portfolio creation and optimization
- 📄 Professional investment prospectus generation
- 📈 Real-time market data integration

**100% Free** - Built with free APIs, open-source tools, and free-tier services.

---

## 🚀 Get Started in 5 Minutes

### 1. Install Prerequisites
```bash
# Python 3.11+
python --version

# Node.js 18+
node --version

# PostgreSQL 14+
psql --version

# Ollama (AI)
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull llama3.1:8b
```

### 2. Clone & Setup
```bash
git clone <repo-url>
cd project-harriman

# Backend
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Frontend
cd ../frontend
npm install
```

### 3. Configure
```bash
# Backend .env
DATABASE_URL=postgresql://user:pass@localhost/harriman_db
OLLAMA_BASE_URL=http://localhost:11434
ALPHA_VANTAGE_API_KEY=your_key
FINNHUB_API_KEY=your_key

# Frontend .env.local
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### 4. Run
```bash
# Terminal 1: Backend
cd backend
uvicorn app.main:app --reload

# Terminal 2: Frontend
cd frontend
npm run dev

# Terminal 3: Ollama (if not running)
ollama serve
```

### 5. Access
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/docs

---

## 📚 Documentation

- **[PROJECT_PLAN.md](./PROJECT_PLAN.md)** - Complete development plan (16 weeks)
- **[ARCHITECTURE.md](./ARCHITECTURE.md)** - Technical architecture details
- **[SETUP_GUIDE.md](./SETUP_GUIDE.md)** - Detailed setup instructions
- **[API_REFERENCE.md](./API_REFERENCE.md)** - Free API integration guide

---

## 🛠️ Tech Stack Summary

| Component | Technology |
|-----------|-----------|
| Frontend | Next.js 15 + React 19 + shadcn/ui |
| Backend | FastAPI (Python) |
| Database | PostgreSQL |
| AI | Ollama (Local LLM) |
| Financial APIs | Alpha Vantage, Finnhub, Marketstack |
| Deployment | Vercel (Frontend) + Railway (Backend) |

---

## 🔑 Get Free API Keys

1. **Alpha Vantage**: https://www.alphavantage.co/support/#api-key
   - 25 calls/day free

2. **Finnhub**: https://finnhub.io/register
   - 60 calls/minute free

3. **Marketstack**: https://marketstack.com/signup/free
   - 1,000 calls/month free

---

## 📋 Development Phases

1. **Phase 1-2**: Foundation & Data Integration (Weeks 1-4)
2. **Phase 3**: AI Integration (Weeks 5-6)
3. **Phase 4**: Portfolio Management (Weeks 7-8)
4. **Phase 5**: Prospectus Generation (Weeks 9-10)
5. **Phase 6**: UI/UX Development (Weeks 11-13)
6. **Phase 7**: Testing & Optimization (Weeks 14-15)
7. **Phase 8**: Deployment (Week 16)

---

## 🎨 Key Features

### AI Financial Advisor
- Conversational interface
- Risk assessment
- Goal-based recommendations
- Market analysis

### Portfolio Builder
- Custom ETF portfolios
- Asset allocation optimization
- Risk-adjusted returns
- Performance tracking

### Prospectus Generator
- Professional PDF documents
- Regulatory compliance
- Risk disclosures
- Performance projections

---

## ⚠️ Important Notes

1. **Legal Disclaimer**: Educational/analytical tool only. Not licensed financial advice.

2. **API Limits**: Free APIs have rate limits. Implement caching.

3. **Ollama**: Requires local installation. Needs 8GB+ RAM for best models.

4. **Database**: PostgreSQL required. Can use Docker for easy setup.

---

## 🐛 Common Issues

**Backend won't start?**
- Check PostgreSQL is running
- Verify DATABASE_URL in .env
- Ensure virtual environment is activated

**Frontend errors?**
- Check NEXT_PUBLIC_API_URL
- Ensure backend is running
- Clear .next cache: `rm -rf .next`

**Ollama not working?**
- Check Ollama is running: `ollama serve`
- Verify model is downloaded: `ollama list`
- Pull model: `ollama pull llama3.1:8b`

---

## 📞 Next Steps

1. ✅ Review [PROJECT_PLAN.md](./PROJECT_PLAN.md)
2. ✅ Follow [SETUP_GUIDE.md](./SETUP_GUIDE.md)
3. ✅ Get API keys from [API_REFERENCE.md](./API_REFERENCE.md)
4. ✅ Start Phase 1 development

---

## 🎯 Success Checklist

- [ ] All prerequisites installed
- [ ] Backend running on port 8000
- [ ] Frontend running on port 3000
- [ ] Ollama running with model loaded
- [ ] Database created and migrated
- [ ] API keys configured
- [ ] Can access API docs at /docs
- [ ] Frontend loads without errors

---

**Ready to build?** Start with Phase 1 in [PROJECT_PLAN.md](./PROJECT_PLAN.md)!

**Last Updated**: December 8, 2025

