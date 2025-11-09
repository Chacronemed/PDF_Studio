# Getting Started Guide - PDF Studio

This guide will walk you through setting up the PDF Studio development environment and running your first features.

## Prerequisites Checklist

Before starting, ensure you have the following installed:

- [ ] **Node.js 20+** and **npm 10+**
  ```bash
  node --version  # Should be >= 20.0.0
  npm --version   # Should be >= 10.0.0
  ```

- [ ] **Docker Desktop** (or Docker Engine + Docker Compose)
  ```bash
  docker --version
  docker-compose --version
  ```

- [ ] **Git**
  ```bash
  git --version
  ```

- [ ] **Code Editor** (VS Code recommended)
  - Install extensions:
    - Vue Language Features (Volar)
    - TypeScript Vue Plugin (Volar)
    - ESLint
    - Prettier
    - Tailwind CSS IntelliSense

## Step-by-Step Setup

### Step 1: Clone and Navigate

```bash
# If you haven't created the repository yet
mkdir pdf-studio
cd pdf-studio

# Initialize git
git init
git add .
git commit -m "Initial project setup"
```

### Step 2: Install Dependencies

```bash
# Install root dependencies
npm install

# Install frontend dependencies
cd frontend
npm install

# Install backend dependencies
cd ../backend
npm install

# Return to root
cd ..
```

### Step 3: Environment Configuration

Create environment files:

```bash
# Root .env
cp .env.example .env

# Frontend .env
cp frontend/.env.example frontend/.env

# Backend .env
cp backend/.env.example backend/.env
```

Edit the `.env` files with your configuration:

**backend/.env**
```env
# Server
NODE_ENV=development
PORT=3000
HOST=localhost

# Database
DATABASE_URL=postgresql://pdfstudio:pdfstudio_dev@localhost:5432/pdfstudio_dev
DB_HOST=localhost
DB_PORT=5432
DB_NAME=pdfstudio_dev
DB_USER=pdfstudio
DB_PASSWORD=pdfstudio_dev

# Redis
REDIS_URL=redis://localhost:6379
REDIS_HOST=localhost
REDIS_PORT=6379

# MinIO / S3
MINIO_ENDPOINT=localhost
MINIO_PORT=9000
MINIO_USE_SSL=false
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=pdf-studio

# JWT
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=7d

# File Upload
MAX_FILE_SIZE=104857600  # 100MB in bytes
ALLOWED_FILE_TYPES=pdf

# CORS
CORS_ORIGIN=http://localhost:5173

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000  # 15 minutes
RATE_LIMIT_MAX_REQUESTS=100
```

**frontend/.env**
```env
VITE_API_URL=http://localhost:3000
VITE_WS_URL=ws://localhost:3000
VITE_MAX_FILE_SIZE=104857600
VITE_UPLOAD_CHUNK_SIZE=1048576
```

### Step 4: Start Infrastructure Services

```bash
# Start PostgreSQL, Redis, and MinIO
docker-compose up -d postgres redis minio

# Verify services are running
docker-compose ps

# Check logs if needed
docker-compose logs -f postgres
```

### Step 5: Database Setup

```bash
cd backend

# Run migrations
npm run migrate

# (Optional) Seed database with test data
npm run seed
```

### Step 6: Start Development Servers

**Option A: Start everything with one command (from root)**
```bash
npm run dev
```

**Option B: Start services individually**

```bash
# Terminal 1 - Backend
cd backend
npm run dev

# Terminal 2 - Frontend
cd frontend
npm run dev
```

### Step 7: Verify Installation

Open your browser and navigate to:

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3000/api/health
- **API Documentation**: http://localhost:3000/api-docs
- **MinIO Console**: http://localhost:9001 (minioadmin / minioadmin)

You should see:
- Frontend: PDF Studio landing page
- Backend health: `{"status": "ok", "timestamp": "..."}`
- API Docs: Swagger UI interface

## Development Workflow

### Running Tests

```bash
# Frontend tests
cd frontend
npm run test              # Run unit tests
npm run test:coverage     # With coverage report
npm run test:e2e         # Run E2E tests

# Backend tests
cd backend
npm run test              # Run unit tests
npm run test:int         # Run integration tests
npm run test:coverage    # With coverage report
```

### Code Quality

```bash
# Lint code
npm run lint

# Fix linting issues
npm run lint:fix

# Format code
npm run format
```

### Building for Production

```bash
# Build everything
npm run build

# Or build individually
cd frontend && npm run build
cd backend && npm run build
```

## Project Structure Overview

```
pdf-studio/
├── frontend/               # Vue 3 Application
│   ├── src/
│   │   ├── components/    # Reusable Vue components
│   │   │   ├── common/   # Generic components (Button, Modal, etc.)
│   │   │   ├── pdf/      # PDF-specific components
│   │   │   └── layout/   # Layout components
│   │   ├── views/        # Page components
│   │   ├── composables/  # Vue composables (hooks)
│   │   ├── stores/       # Pinia stores
│   │   ├── services/     # API service layer
│   │   ├── utils/        # Utility functions
│   │   ├── types/        # TypeScript types
│   │   └── assets/       # Static assets
│   └── tests/            # Test files
│
├── backend/               # Express API
│   ├── src/
│   │   ├── controllers/  # Route controllers
│   │   ├── services/     # Business logic
│   │   ├── models/       # Database models
│   │   ├── routes/       # API routes
│   │   ├── middleware/   # Express middleware
│   │   ├── utils/        # Utility functions
│   │   ├── validators/   # Request validation
│   │   ├── jobs/         # Background jobs
│   │   ├── config/       # Configuration
│   │   └── database/     # Database setup & migrations
│   └── tests/            # Test files
│
├── shared/               # Shared code between frontend/backend
│   └── types/           # Shared TypeScript types
│
└── docs/                # Documentation
    ├── api.md          # API documentation
    ├── architecture.md # Architecture overview
    └── development.md  # Development guide
```

## Common Commands Reference

### Development
```bash
npm run dev              # Start all services
npm run dev:frontend     # Start frontend only
npm run dev:backend      # Start backend only
```

### Testing
```bash
npm run test            # Run all tests
npm run test:frontend   # Frontend tests
npm run test:backend    # Backend tests
```

### Building
```bash
npm run build           # Build all
npm run build:frontend  # Build frontend
npm run build:backend   # Build backend
```

### Database
```bash
cd backend
npm run migrate         # Run migrations
npm run migrate:create  # Create new migration
npm run seed           # Seed database
```

### Code Quality
```bash
npm run lint           # Lint all code
npm run lint:fix       # Fix linting issues
npm run format         # Format code with Prettier
```

## Troubleshooting

### Port Already in Use

```bash
# Find process using port 3000 (backend)
lsof -i :3000
kill -9 <PID>

# Find process using port 5173 (frontend)
lsof -i :5173
kill -9 <PID>
```

### Docker Issues

```bash
# Stop all containers
docker-compose down

# Remove volumes and start fresh
docker-compose down -v
docker-compose up -d

# View logs
docker-compose logs -f [service-name]
```

### Database Connection Issues

```bash
# Check if PostgreSQL is running
docker-compose ps postgres

# Access PostgreSQL directly
docker-compose exec postgres psql -U pdfstudio -d pdfstudio_dev

# Reset database
docker-compose down -v
docker-compose up -d postgres
cd backend && npm run migrate
```

### Node Modules Issues

```bash
# Clean install
rm -rf node_modules package-lock.json
rm -rf frontend/node_modules frontend/package-lock.json
rm -rf backend/node_modules backend/package-lock.json

npm install
cd frontend && npm install
cd ../backend && npm install
```

### TypeScript Errors

```bash
# Clear TypeScript cache
cd frontend && npm run type-check
cd ../backend && npm run build
```

## Next Steps

Now that your environment is set up:

1. **Explore the codebase**
   - Review the project structure
   - Read the architecture documentation
   - Understand the data flow

2. **Start with a feature**
   - Follow the roadmap in `docs/ROADMAP.md`
   - Pick a task from Phase 1 or Phase 2
   - Create a feature branch

3. **Development workflow**
   ```bash
   git checkout -b feature/pdf-viewer
   # Make changes
   npm run lint
   npm run test
   git add .
   git commit -m "feat: implement PDF viewer"
   git push origin feature/pdf-viewer
   ```

4. **Learn the stack**
   - Vue 3 Composition API
   - Pinia for state management
   - PDF.js for rendering
   - Express REST API patterns

## Resources

- [Vue 3 Documentation](https://vuejs.org/)
- [Pinia Documentation](https://pinia.vuejs.org/)
- [PDF.js Documentation](https://mozilla.github.io/pdf.js/)
- [Express Documentation](https://expressjs.com/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

## Getting Help

If you encounter issues:

1. Check the documentation in `docs/`
2. Search existing issues on GitHub
3. Ask in team chat/Slack
4. Create a detailed issue with:
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Environment details
   - Error messages/logs

Happy coding! 🚀
