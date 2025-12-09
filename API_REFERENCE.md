# Project Harriman - API Reference Guide
**Date:** December 8, 2025

---

## 🔑 Free Financial Data APIs

### Alpha Vantage

**Website**: https://www.alphavantage.co  
**Free Tier**: 25 API calls per day, 5 calls per minute  
**Registration**: https://www.alphavantage.co/support/#api-key

#### Key Endpoints
```python
# Real-time quote
GET https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol=SPY&apikey=YOUR_KEY

# Historical data
GET https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=SPY&apikey=YOUR_KEY

# ETF data
GET https://www.alphavantage.co/query?function=OVERVIEW&symbol=SPY&apikey=YOUR_KEY

# Technical indicators
GET https://www.alphavantage.co/query?function=RSI&symbol=SPY&interval=daily&apikey=YOUR_KEY
```

#### Rate Limiting Strategy
- Cache responses for at least 1 hour
- Batch requests when possible
- Use as fallback when other APIs are exhausted

---

### Finnhub

**Website**: https://finnhub.io  
**Free Tier**: 60 API calls per minute  
**Registration**: https://finnhub.io/register

#### Key Endpoints
```python
# Real-time quote
GET https://finnhub.io/api/v1/quote?symbol=AAPL&token=YOUR_TOKEN

# Company profile
GET https://finnhub.io/api/v1/stock/profile2?symbol=AAPL&token=YOUR_TOKEN

# Company financials
GET https://finnhub.io/api/v1/stock/financials-reported?symbol=AAPL&token=YOUR_TOKEN

# Market news
GET https://finnhub.io/api/v1/news?category=general&token=YOUR_TOKEN

# ETF holdings
GET https://finnhub.io/api/v1/etf/holdings?symbol=SPY&token=YOUR_TOKEN
```

#### Rate Limiting Strategy
- Primary API for real-time data
- 60 calls/minute = 1 call per second
- Implement request queuing

---

### Marketstack

**Website**: https://marketstack.com  
**Free Tier**: 1,000 API calls per month  
**Registration**: https://marketstack.com/signup/free

#### Key Endpoints
```python
# Real-time quote
GET http://api.marketstack.com/v1/tickers/AAPL/intraday/latest?access_key=YOUR_KEY

# Historical data
GET http://api.marketstack.com/v1/eod?access_key=YOUR_KEY&symbols=AAPL&date_from=2024-01-01

# Market data
GET http://api.marketstack.com/v1/exchanges?access_key=YOUR_KEY
```

#### Rate Limiting Strategy
- Use for historical data primarily
- 1,000 calls/month = ~33 calls/day
- Cache aggressively

---

### Open Exchange Rates

**Website**: https://openexchangerates.org  
**Free Tier**: 1,000 requests per month  
**Registration**: https://openexchangerates.org/signup/free

#### Key Endpoints
```python
# Latest rates
GET https://openexchangerates.org/api/latest.json?app_id=YOUR_APP_ID

# Historical rates
GET https://openexchangerates.org/api/historical/2024-01-01.json?app_id=YOUR_APP_ID
```

---

### CoinGecko (Cryptocurrency)

**Website**: https://www.coingecko.com/en/api  
**Free Tier**: Generous (no API key required for basic tier)  
**Registration**: Optional (for higher limits)

#### Key Endpoints
```python
# Price data
GET https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum&vs_currencies=usd

# Market data
GET https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc
```

---

## 🤖 AI Services

### Ollama (Local LLM)

**Website**: https://ollama.ai  
**Cost**: Free (self-hosted)  
**Installation**: `curl -fsSL https://ollama.ai/install.sh | sh`

#### Available Models
```bash
# Recommended for financial analysis
ollama pull llama3.1:8b        # Balanced performance
ollama pull llama3.1:70b        # Best quality (requires more RAM)
ollama pull mistral:7b          # Fast and efficient
ollama pull codellama:13b       # Good for code generation
```

#### API Usage
```python
import requests

# Generate response
response = requests.post('http://localhost:11434/api/generate', json={
    'model': 'llama3.1:8b',
    'prompt': 'Analyze this portfolio: SPY 40%, BND 30%, GLD 20%, QQQ 10%',
    'stream': False
})

data = response.json()
print(data['response'])
```

#### Prompt Engineering for Financial Advice
```python
FINANCIAL_ADVISOR_PROMPT = """
You are a professional financial advisor with expertise in:
- Portfolio optimization
- Risk management
- Asset allocation
- Investment strategy

User Profile:
- Age: {age}
- Risk Tolerance: {risk_tolerance}
- Investment Goals: {goals}
- Time Horizon: {time_horizon}

Current Portfolio:
{portfolio}

User Question: {question}

Provide detailed, professional financial advice. Include:
1. Analysis of current situation
2. Specific recommendations
3. Risk considerations
4. Expected outcomes

Format your response clearly with sections.
"""
```

---

## 📊 API Integration Best Practices

### 1. Caching Strategy

```python
from functools import lru_cache
import redis
import json
from datetime import datetime, timedelta

redis_client = redis.Redis(host='localhost', port=6379, db=0)

def get_cached_data(key: str, ttl: int = 3600):
    """Get data from cache"""
    cached = redis_client.get(key)
    if cached:
        return json.loads(cached)
    return None

def set_cached_data(key: str, data: dict, ttl: int = 3600):
    """Store data in cache"""
    redis_client.setex(
        key,
        ttl,
        json.dumps(data)
    )

# Usage
def get_stock_quote(symbol: str):
    cache_key = f"quote:{symbol}"
    cached = get_cached_data(cache_key, ttl=300)  # 5 min cache
    if cached:
        return cached
    
    # Fetch from API
    data = fetch_from_api(symbol)
    set_cached_data(cache_key, data, ttl=300)
    return data
```

### 2. Rate Limiting

```python
import time
from collections import defaultdict
from threading import Lock

class RateLimiter:
    def __init__(self, max_calls: int, period: int):
        self.max_calls = max_calls
        self.period = period
        self.calls = defaultdict(list)
        self.lock = Lock()
    
    def can_make_request(self, api_name: str) -> bool:
        with self.lock:
            now = time.time()
            # Remove old calls
            self.calls[api_name] = [
                call_time for call_time in self.calls[api_name]
                if now - call_time < self.period
            ]
            
            if len(self.calls[api_name]) < self.max_calls:
                self.calls[api_name].append(now)
                return True
            return False
    
    def wait_time(self, api_name: str) -> float:
        if not self.calls[api_name]:
            return 0
        oldest_call = min(self.calls[api_name])
        elapsed = time.time() - oldest_call
        return max(0, self.period - elapsed)

# Usage
alpha_vantage_limiter = RateLimiter(max_calls=5, period=60)  # 5 per minute
finnhub_limiter = RateLimiter(max_calls=60, period=60)  # 60 per minute
```

### 3. Fallback Strategy

```python
async def get_stock_data(symbol: str):
    """Try multiple APIs with fallback"""
    apis = [
        ("finnhub", get_finnhub_quote),
        ("alpha_vantage", get_alpha_vantage_quote),
        ("marketstack", get_marketstack_quote),
    ]
    
    for api_name, api_func in apis:
        try:
            if limiter.can_make_request(api_name):
                data = await api_func(symbol)
                if data:
                    return data
        except Exception as e:
            logger.warning(f"{api_name} failed: {e}")
            continue
    
    raise Exception("All APIs exhausted")
```

### 4. Error Handling

```python
import asyncio
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=4, max=10)
)
async def fetch_with_retry(url: str, params: dict):
    """Fetch with exponential backoff"""
    async with httpx.AsyncClient() as client:
        response = await client.get(url, params=params, timeout=10.0)
        response.raise_for_status()
        return response.json()
```

---

## 🔄 API Usage Examples

### Fetching ETF Data

```python
async def get_etf_data(symbol: str):
    """Get comprehensive ETF data"""
    # Try Finnhub first (best for ETFs)
    try:
        holdings = await get_finnhub_etf_holdings(symbol)
        quote = await get_finnhub_quote(symbol)
        return {
            'symbol': symbol,
            'price': quote['c'],
            'holdings': holdings,
            'source': 'finnhub'
        }
    except:
        # Fallback to Alpha Vantage
        overview = await get_alpha_vantage_overview(symbol)
        return {
            'symbol': symbol,
            'data': overview,
            'source': 'alpha_vantage'
        }
```

### Portfolio Analysis

```python
async def analyze_portfolio(holdings: dict):
    """Analyze portfolio using multiple data sources"""
    results = []
    
    for symbol, weight in holdings.items():
        # Get quote
        quote = await get_stock_data(symbol)
        
        # Get fundamentals (if available)
        fundamentals = await get_fundamentals(symbol)
        
        results.append({
            'symbol': symbol,
            'weight': weight,
            'current_price': quote['price'],
            'fundamentals': fundamentals
        })
    
    return results
```

---

## 📈 Monitoring API Usage

### Track API Calls

```python
from datetime import datetime
import json

class APIUsageTracker:
    def __init__(self):
        self.usage = {}
    
    def track_call(self, api_name: str, endpoint: str):
        today = datetime.now().strftime('%Y-%m-%d')
        key = f"{api_name}:{today}"
        
        if key not in self.usage:
            self.usage[key] = {
                'calls': 0,
                'endpoints': {}
            }
        
        self.usage[key]['calls'] += 1
        self.usage[key]['endpoints'][endpoint] = \
            self.usage[key]['endpoints'].get(endpoint, 0) + 1
    
    def get_usage_report(self):
        return json.dumps(self.usage, indent=2)
```

---

## ⚠️ Important Notes

1. **Rate Limits**: Always respect API rate limits
2. **Caching**: Cache aggressively to reduce API calls
3. **Error Handling**: Implement robust error handling
4. **Fallbacks**: Always have fallback APIs
5. **Monitoring**: Track API usage to stay within limits
6. **Cost**: All APIs listed are free, but monitor usage

---

**Last Updated**: December 8, 2025

