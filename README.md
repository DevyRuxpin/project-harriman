# Project Harriman 🚀

**AI-Powered Financial Advisor, Financial Planner, and Investment Portfolio Prospectus Creator**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js 15](https://img.shields.io/badge/Next.js-15-black)](https://nextjs.org/)

## 📖 Overview

Project Harriman is a cutting-edge, AI-powered financial advisory platform that provides:

- 🤖 **AI Financial Advisor**: Personalized financial advice using advanced LLM technology
- 📊 **Portfolio Management**: Create and optimize custom investment portfolios, including ETF designs
- 📄 **Prospectus Generation**: Automatically generate professional investment prospectuses
- 📈 **Real-Time Market Data**: Live financial data integration from multiple free APIs
- 💼 **Financial Planning**: Comprehensive financial planning tools and recommendations

## ✨ Key Features

- **100% Free Tools**: Built entirely with free APIs, open-source libraries, and free-tier services
- **Modern Tech Stack**: Next.js 15, FastAPI, PostgreSQL, and cutting-edge AI models
- **Beautiful UI/UX**: Modern, responsive design with shadcn/ui components
- **Real-Time Data**: Live market data from Alpha Vantage, Finnhub, and Marketstack
- **Local AI**: Self-hosted Ollama LLM for privacy and no API costs
- **Professional Output**: Generate regulatory-compliant investment prospectuses

## 🛠️ Tech Stack

### Frontend
- **Framework**: Next.js 15 with React 19
- **UI Library**: shadcn/ui + Tailwind CSS
- **Charts**: Recharts
- **State Management**: Zustand
- **Deployment**: Vercel

### Backend
- **Framework**: FastAPI (Python)
- **Database**: PostgreSQL
- **Cache**: Redis
- **AI**: Ollama (Local LLM)
- **Deployment**: Railway/Render

### Financial Data APIs
- Alpha Vantage (25 calls/day free)
- Finnhub (60 calls/min free)
- Marketstack (1,000 calls/month free)
- Open Exchange Rates
- CoinGecko (crypto)

### AI & ML
- Ollama (local LLM)
- FinWorld (open-source financial AI)
- FinRobot (LLM-based financial agent)
- scikit-learn (portfolio optimization)

## 🚀 Quick Start

### Prerequisites

- Python 3.11+
- Node.js 18+
- PostgreSQL 14+
- Docker & Docker Compose (optional)
- Ollama installed locally

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/project-harriman.git
cd project-harriman
```

2. **Set up Backend**
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

3. **Set up Frontend**
```bash
cd frontend
npm install
```

4. **Configure Environment Variables**
```bash
# Backend
cp backend/.env.example backend/.env
# Edit backend/.env with your configuration

# Frontend
cp frontend/.env.example frontend/.env.local
# Edit frontend/.env.local with your configuration
```

5. **Set up Database**
```bash
cd backend
alembic upgrade head
```

6. **Install Ollama**
```bash
# macOS/Linux
curl -fsSL https://ollama.ai/install.sh | sh

# Pull a model
ollama pull llama3.1
```

7. **Run Development Servers**

```bash
# Terminal 1: Backend
cd backend
uvicorn app.main:app --reload

# Terminal 2: Frontend
cd frontend
npm run dev
```

Visit `http://localhost:3000` to see the application.

## 📁 Project Structure

```
project-harriman/
├── backend/                 # FastAPI backend
│   ├── app/
│   │   ├── api/            # API endpoints
│   │   ├── services/       # Business logic
│   │   ├── models/         # Database models
│   │   └── schemas/        # Pydantic schemas
│   ├── tests/              # Backend tests
│   └── requirements.txt
├── frontend/               # Next.js frontend
│   ├── app/               # Next.js app directory
│   ├── components/        # React components
│   ├── lib/               # Utilities
│   └── package.json
├── docs/                  # Documentation
├── docker-compose.yml     # Docker setup
├── PROJECT_PLAN.md        # Comprehensive project plan
├── ARCHITECTURE.md        # Technical architecture
└── README.md              # This file
```

## 📚 Documentation

- [Project Plan](./PROJECT_PLAN.md) - Comprehensive development plan
- [Architecture](./ARCHITECTURE.md) - Technical architecture details
- [API Documentation](./docs/API.md) - API endpoint documentation (coming soon)

## 🔒 Security & Compliance

**Important Disclaimer**: This application is for educational and analytical purposes. It does not provide licensed financial advice. Users should consult with licensed financial advisors for actual investment decisions.

- All data is encrypted in transit (HTTPS)
- Input validation and sanitization
- Rate limiting on all endpoints
- No storage of sensitive financial information

## 🤝 Contributing

Contributions are welcome! Please read our contributing guidelines (coming soon) before submitting PRs.

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Alpha Vantage, Finnhub, and Marketstack for free financial data APIs
- Ollama for local LLM capabilities
- The open-source community for amazing tools and libraries

## 📞 Support

For questions, issues, or contributions, please open an issue on GitHub.

---

**Built with ❤️ using free and open-source tools**

**Last Updated**: December 8, 2025

