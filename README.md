# Simon Quant Intelligence

Sistema proprietário de análise quantitativa financeira — **paper trading e pesquisa matemática exclusivamente**.

> ⚠️ **AVISO**: Este sistema não conecta corretoras, não envia ordens reais e não constitui recomendação financeira.

---

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Frontend | Next.js 14 + TypeScript + TailwindCSS + Framer Motion + Recharts |
| Backend | FastAPI (Python 3.12) |
| Banco | PostgreSQL 16 |
| Cache / Fila | Redis + Celery |
| ML | scikit-learn (ensemble de 6 modelos) |
| Dados | Yahoo Finance via yfinance |

---

## Estrutura

```
simon-quant/
├── backend/
│   ├── app/
│   │   ├── api/routes/     # Rotas FastAPI
│   │   ├── core/           # Config, segurança
│   │   ├── db/             # Session, Base
│   │   ├── models/         # SQLAlchemy models
│   │   ├── schemas/        # Pydantic schemas
│   │   ├── services/       # Lógica de negócio
│   │   └── main.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── app/            # Next.js App Router
│   │   │   ├── page.tsx    # Landing page
│   │   │   └── dashboard/  # Dashboard + páginas
│   │   ├── lib/            # API client, utils
│   │   └── types/          # TypeScript types
│   ├── package.json
│   └── tailwind.config.ts
└── docker-compose.yml
```

---

## Rodando localmente

### Com Docker (recomendado)

```bash
docker-compose up -d
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:8000/api/docs

### Sem Docker

**Backend:**
```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

---

## Funcionalidades

- **Overview** — métricas gerais, equity curve, sinais recentes
- **Asset Analysis** — Simon Score™, análise técnica completa, previsão ML
- **Backtesting** — curva de equity, trades, profit factor, Sharpe
- **Ranking Engine** — classifique N ativos pelo Simon Score™
- **Watchlist** — ativos favoritos com análise rápida
- **Portfolio Simulator** — carteiras diversificadas com curva de valor
- **Prediction Models** — métricas dos 6 modelos ML (5 base + Soft Voting Ensemble)
- **Risk Management** — position sizing, stops, regras de risco
- **Settings** — configurações gerais e parâmetros padrão

---

## Simon Score™

Score proprietário 0–100:

| Peso | Componente |
|------|-----------|
| 22% | Probabilidade Preditiva (ML ensemble) |
| 16% | Score Técnico (MAs, MACD, RSI, ADX) |
| 14% | Tendência |
| 12% | Momentum |
| 8% | Volume |
| 8% | Volatilidade |
| 8% | Risco |
| 6% | Regime de Mercado |
| 6% | Liquidez |

---

## Deploy

**Vercel (frontend):**
```bash
cd frontend && npx vercel
```

**Railway (backend):**
```bash
railway up
```

Variáveis de ambiente necessárias:
- `DATABASE_URL` — PostgreSQL connection string
- `REDIS_URL` — Redis connection string
- `NEXT_PUBLIC_API_URL` — URL do backend
