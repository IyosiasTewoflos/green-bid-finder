# Green Bid Finder

AI-Powered Tender Intelligence Platform - Automated discovery, analysis, and distribution of tender opportunities from Ethiopian and international procurement websites.

## Features

- **Automated Tender Discovery**: Monitors multiple procurement websites automatically
- **AI-Powered Extraction**: Extracts structured tender information using OpenAI
- **Smart Categorization**: Automatically classifies tenders into relevant categories
- **Duplicate Detection**: Prevents duplicate tenders using vector embeddings
- **Multi-Channel Notifications**: Telegram and Email alerts
- **Searchable Dashboard**: Full-text and semantic AI search
- **Multi-User Subscriptions**: Role-based access and user management
- **Admin Panel**: Manage sources, scraping logs, and users
- **Analytics**: Comprehensive tender statistics and trends

## Tech Stack

### Frontend
- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- ShadCN UI

### Backend
- FastAPI
- Python 3.11+
- PostgreSQL
- SQLAlchemy ORM
- Redis
- Celery

### AI & ML
- OpenAI GPT
- Vector Embeddings
- PyPDF for document processing

### Deployment
- Docker
- Railway
- GitHub Actions

## Data Sources

### Ethiopian Sources
- Ethiopian Government Procurement Portal (EGP)
- Ethiopian Electric Utility
- Ethiopian Roads Administration
- Ethiopian Airlines
- Public Procurement and Property Authority

### International Sources
- United Nations Procurement
- UNDP Procurement
- UNICEF Procurement
- World Bank Procurement
- African Development Bank
- ECA Procurement
- NGO Procurement Websites

## Getting Started

### Prerequisites
- Python 3.11+
- Node.js 18+
- PostgreSQL 14+
- Redis 7+
- Docker & Docker Compose

### Installation

1. Clone the repository
```bash
git clone https://github.com/IyosiasTewoflos/green-bid-finder.git
cd green-bid-finder
```

2. Set up backend
```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

3. Set up frontend
```bash
cd frontend
npm install
```

4. Configure environment variables
```bash
cp .env.example .env
```

5. Run with Docker Compose
```bash
docker-compose up -d
```

## Project Structure

```
green-bid-finder/
├── backend/                 # FastAPI application
│   ├── app/
│   │   ├── api/            # API endpoints
│   │   ├── models/         # Database models
│   │   ├── schemas/        # Pydantic schemas
│   │   ├── services/       # Business logic
│   │   ├── scrapers/       # Web scraping modules
│   │   ├── extractors/     # AI extraction engine
│   │   └── tasks/          # Celery tasks
│   ├── migrations/         # Database migrations
│   └── tests/
├── frontend/               # Next.js application
│   ├── app/
│   ├── components/
│   ├── public/
│   └── styles/
├── docker-compose.yml
├── Dockerfile
└── README.md
```

## API Documentation

See [API_DOCS.md](./API_DOCS.md) for complete API documentation.

## Deployment

### Railway Deployment
See [RAILWAY_DEPLOYMENT.md](./RAILWAY_DEPLOYMENT.md) for deployment instructions.

### Docker Deployment
```bash
docker-compose up -d
```

## Contributing

1. Create a feature branch from `develop`
2. Make your changes
3. Submit a pull request

## License

MIT License - see LICENSE file for details

## Support

For issues and questions, please open a GitHub issue.

---

**Built with ❤️ for tender discovery**
