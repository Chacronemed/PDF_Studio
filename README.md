# PDF Studio - Professional PDF Management Application

A full-stack web application for comprehensive PDF management with viewing, editing, and conversion capabilities.

## 🚀 Features

### Core Capabilities
- **Viewing & Navigation**: Advanced PDF viewer with zoom, search, thumbnails, bookmarks
- **PDF Manipulation**: Merge, split, rotate, delete, reorder, extract pages
- **Editing**: Annotations, highlights, shapes, signatures, form filling
- **Conversion**: PDF ↔ Images, Word, Excel
- **Security**: Password protection, encryption, redaction
- **Additional**: Watermarks, compression, OCR, batch processing

## 📋 Tech Stack

### Frontend
- Vue 3 + TypeScript + Vite
- Tailwind CSS + Headless UI
- Pinia (State Management)
- PDF.js, pdf-lib, jsPDF
- Vitest + Playwright

### Backend
- Node.js + Express + TypeScript
- PostgreSQL + Redis
- Bull (Job Queue)
- Docker + Docker Compose
- Jest

## 🏗️ Project Structure

```
pdf-studio/
├── frontend/                 # Vue 3 application
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   ├── views/           # Page components
│   │   ├── composables/     # Vue composables
│   │   ├── stores/          # Pinia stores
│   │   ├── services/        # API services
│   │   ├── utils/           # Utility functions
│   │   ├── types/           # TypeScript types
│   │   └── assets/          # Static assets
│   ├── tests/               # Test files
│   └── public/              # Public assets
├── backend/                  # Express API
│   ├── src/
│   │   ├── controllers/     # Request handlers
│   │   ├── services/        # Business logic
│   │   ├── models/          # Database models
│   │   ├── routes/          # API routes
│   │   ├── middleware/      # Express middleware
│   │   ├── utils/           # Utility functions
│   │   ├── validators/      # Input validation
│   │   ├── jobs/            # Background jobs
│   │   └── config/          # Configuration
│   └── tests/               # Test files
├── shared/                   # Shared types/utilities
├── docker/                   # Docker configs
├── docs/                     # Documentation
└── scripts/                  # Build/deploy scripts
```

## 🛠️ Getting Started

### Prerequisites
- Node.js 20+
- Docker & Docker Compose
- PostgreSQL 15+
- Redis 7+

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/pdf-studio.git
cd pdf-studio
```

2. **Install dependencies**
```bash
# Install root dependencies
npm install

# Install frontend dependencies
cd frontend
npm install

# Install backend dependencies
cd ../backend
npm install
```

3. **Environment setup**
```bash
# Copy environment files
cp .env.example .env
cp frontend/.env.example frontend/.env
cp backend/.env.example backend/.env

# Edit .env files with your configuration
```

4. **Start with Docker Compose**
```bash
docker-compose up -d
```

5. **Run migrations**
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

Application will be available at:
- Frontend: http://localhost:5173
- Backend API: http://localhost:3000
- API Docs: http://localhost:3000/api-docs

## 🧪 Testing

```bash
# Frontend tests
cd frontend
npm run test          # Unit tests
npm run test:e2e      # E2E tests
npm run test:coverage # Coverage report

# Backend tests
cd backend
npm run test          # Unit tests
npm run test:int      # Integration tests
npm run test:coverage # Coverage report
```

## 📚 Documentation

- [Architecture Overview](docs/architecture.md)
- [API Documentation](docs/api.md)
- [Component Documentation](docs/components.md)
- [Development Guide](docs/development.md)
- [Deployment Guide](docs/deployment.md)

## 🚢 Deployment

### Docker Production Build
```bash
docker-compose -f docker-compose.prod.yml up -d
```

### Manual Deployment
```bash
# Build frontend
cd frontend
npm run build

# Build backend
cd ../backend
npm run build

# Start production server
npm start
```

## 📈 Performance

- Lazy loading for optimal bundle size
- Code splitting for faster initial load
- Redis caching for API responses
- CDN for static assets
- Background job processing for heavy operations

## 🔒 Security

- JWT authentication
- Rate limiting
- CORS configuration
- Input sanitization
- File upload validation
- HTTPS enforcement
- SQL injection prevention
- XSS protection

## 🤝 Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- Your Name - Initial work

## 🙏 Acknowledgments

- PDF.js by Mozilla
- pdf-lib library
- Vue.js team
