# RemitAI - AI-Powered Smart Remittances on TON

## Overview
TonBankIndia is an AI-enhanced international remittance platform built on the TON blockchain, integrated natively with Telegram. It helps 1.3 billion people send money home faster, cheaper, and smarter.

### Key Features
- 🤖 **AI Route Optimizer** - Analyzes 50+ remittance corridors in real-time
- 💬 **Conversational Interface** - Natural language powered by GPT-4/Claude
- ⚡ **Instant Transfers** - Sub-second settlement via TON blockchain
- 💰 **10x Cheaper** - 0.5% fee vs 6-7% traditional remittance
- 📊 **Rate Prediction** - AI predicts optimal sending times
- 🔒 **Fraud Detection** - AI-powered security and anomaly detection
- 📱 **Native Telegram Integration** - Mini App + Bot interface

## Tech Stack

### Backend
- Node.js + TypeScript + Express
- TON SDK (blockchain integration)
- OpenAI GPT-4 / Anthropic Claude (AI agent)
- PostgreSQL (user data, transactions)
- Redis (caching, rate limiting)
- Bull (job queue for scheduled payments)

### Frontend
- React + TypeScript
- Telegram Mini App SDK
- TailwindCSS + Shadcn UI
- TON Connect (wallet integration)
- React Query (data fetching)

### Infrastructure
- Docker + Docker Compose
- Kubernetes (production)
- GitHub Actions (CI/CD)
- Sentry (error tracking)
- Prometheus + Grafana (monitoring)

## Project Structure
```
remitai/
├── backend/              # Node.js API server
│   ├── src/
│   │   ├── api/         # Controllers, routes, middlewares
│   │   ├── services/    # Business logic (AI, TON, payment)
│   │   ├── models/      # Database models
│   │   └── config/      # Configuration
│   └── tests/           # Unit, integration, e2e tests
├── frontend/            # React Telegram Mini App
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── pages/       # App pages
│   │   └── services/    # API clients
├── shared/              # Shared types and utilities
├── infra/               # Infrastructure as code
└── docs/                # Documentation
```

## Getting Started

### Prerequisites
- Node.js 20+
- Docker & Docker Compose
- PostgreSQL 15+
- Redis 7+
- Telegram Bot Token (from @BotFather)
- OpenAI API Key or Anthropic API Key
- TON Wallet (for testnet/mainnet)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/remitai.git
cd remitai
```

2. **Install dependencies**
```bash
npm install
cd backend && npm install
cd ../frontend && npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your credentials
```

4. **Start infrastructure services**
```bash
docker-compose up -d postgres redis
```

5. **Run database migrations**
```bash
cd backend
npm run migrate
```

6. **Start development servers**
```bash
# Terminal 1 - Backend
cd backend
npm run dev

# Terminal 2 - Frontend
cd frontend
npm run dev
```

### Environment Variables

See `.env.example` for all required environment variables.

Key variables:
- `TELEGRAM_BOT_TOKEN` - Telegram bot token
- `OPENAI_API_KEY` - OpenAI API key for AI features
- `TON_WALLET_MNEMONIC` - TON wallet seed phrase
- `DATABASE_URL` - PostgreSQL connection string
- `REDIS_URL` - Redis connection string

## Development

### Running Tests
```bash
# Backend tests
cd backend
npm run test              # Unit tests
npm run test:integration  # Integration tests
npm run test:e2e          # End-to-end tests

# Frontend tests
cd frontend
npm run test
```

### Building for Production
```bash
# Build all services
npm run build

# Build specific service
cd backend && npm run build
cd frontend && npm run build
```

### Docker Deployment
```bash
# Build and run all services
docker-compose up --build

# Production mode
docker-compose -f docker-compose.prod.yml up -d
```

## API Documentation

API documentation is available at:
- Development: http://localhost:3000/api-docs
- Swagger/OpenAPI specs in `/docs/api`

## TON x Ignyte Global Challenge

This project is built for the TON x Ignyte Global Challenge under the **Payments** theme.

### Problem Statement
Build seamless real-world crypto payment experiences for millions of users worldwide, focusing on low-cost international remittances.

### Solution
RemitAI combines TON's instant, low-cost transfers with AI intelligence to optimize every aspect of remittances - from timing to routing to user experience.

### Unique Selling Proposition
- **AI-Optimized Savings**: Automatically finds the cheapest route and best time to send
- **Conversational UX**: Natural language interface accessible to non-technical users
- **Telegram Native**: 900M users already on platform, no new app download
- **10x Cost Reduction**: 0.5% vs 6-7% traditional fees = $360/year savings per user

## Roadmap

### Phase 1: MVP (Current)
- ✅ Project setup and architecture
- ✅ Basic Telegram bot with TON transfers
- ✅ AI conversational interface
- ✅ Rate comparison engine

### Phase 2: Advanced AI Features
- Rate prediction model
- Smart scheduling
- Fraud detection ML model
- Multi-language support

### Phase 3: Scale & Partnerships
- Off-ramp integrations (local fiat)
- B2B features for businesses
- Advanced analytics dashboard
- Mobile app (iOS/Android)

## Contributing

We welcome contributions! Please see `CONTRIBUTING.md` for guidelines.

## License

MIT License - see `LICENSE` file for details.

## Contact

- Website: https://remitai.xyz
- Twitter: @RemitAI
- Telegram: @RemitAISupport
- Email: hello@remitai.xyz

---

Built with ❤️ for the TON x Ignyte Global Challenge
