# PDF Studio - System Architecture

## 🏛️ High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER BROWSER                            │
│                    (Chrome, Firefox, Safari)                     │
└────────────────────────────┬────────────────────────────────────┘
                             │
                    HTTP/HTTPS Requests
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                      FRONTEND LAYER                              │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Vue 3 Application (Port 5173)               │  │
│  │  ┌────────────┐  ┌────────────┐  ┌─────────────────┐   │  │
│  │  │   Router   │  │   Pinia    │  │   Components    │   │  │
│  │  │   (Pages)  │  │  (State)   │  │ - PdfViewer     │   │  │
│  │  │            │  │            │  │ - FileUpload    │   │  │
│  │  │            │  │            │  │ - Toolbar       │   │  │
│  │  └────────────┘  └────────────┘  └─────────────────┘   │  │
│  │                                                          │  │
│  │  ┌────────────────────────────────────────────────┐    │  │
│  │  │         API Service Layer (Axios)              │    │  │
│  │  │  - PDF Service     - Upload Service            │    │  │
│  │  │  - Auth Service    - Storage Service           │    │  │
│  │  └────────────────────────────────────────────────┘    │  │
│  │                                                          │  │
│  │  ┌────────────────────────────────────────────────┐    │  │
│  │  │         PDF Processing (Client-Side)           │    │  │
│  │  │  - PDF.js (Viewing)                            │    │  │
│  │  │  - pdf-lib (Basic Manipulation)                │    │  │
│  │  │  - Fabric.js (Canvas Drawing)                  │    │  │
│  │  └────────────────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                    REST API Calls
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                       BACKEND LAYER                              │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │           Express Server (Port 3000)                     │  │
│  │                                                          │  │
│  │  ┌─────────────────────────────────────────────────┐   │  │
│  │  │           Middleware Stack                       │   │  │
│  │  │  - CORS, Helmet (Security)                      │   │  │
│  │  │  - Rate Limiter                                 │   │  │
│  │  │  - JWT Authentication                           │   │  │
│  │  │  - File Upload (Multer)                         │   │  │
│  │  │  - Error Handler                                │   │  │
│  │  └─────────────────────────────────────────────────┘   │  │
│  │                                                          │  │
│  │  ┌─────────────────────────────────────────────────┐   │  │
│  │  │              API Routes                          │   │  │
│  │  │  /api/pdf      - PDF operations                 │   │  │
│  │  │  /api/upload   - File upload                    │   │  │
│  │  │  /api/convert  - Format conversion              │   │  │
│  │  │  /api/auth     - Authentication                 │   │  │
│  │  └─────────────────────────────────────────────────┘   │  │
│  │                                                          │  │
│  │  ┌─────────────────────────────────────────────────┐   │  │
│  │  │            Controllers                           │   │  │
│  │  │  - Handle HTTP requests                         │   │  │
│  │  │  - Validate input                               │   │  │
│  │  │  - Call services                                │   │  │
│  │  │  - Return responses                             │   │  │
│  │  └─────────────────────────────────────────────────┘   │  │
│  │                                                          │  │
│  │  ┌─────────────────────────────────────────────────┐   │  │
│  │  │             Services Layer                       │   │  │
│  │  │  - PDFService (merge, split, rotate)            │   │  │
│  │  │  - StorageService (MinIO operations)            │   │  │
│  │  │  - ConversionService (format changes)           │   │  │
│  │  │  - OCRService (text extraction)                 │   │  │
│  │  │  - EncryptionService (password, security)       │   │  │
│  │  └─────────────────────────────────────────────────┘   │  │
│  │                                                          │  │
│  │  ┌─────────────────────────────────────────────────┐   │  │
│  │  │          Background Jobs (Bull)                  │   │  │
│  │  │  - Heavy PDF processing                         │   │  │
│  │  │  - Batch operations                             │   │  │
│  │  │  - OCR processing                               │   │  │
│  │  │  - Format conversions                           │   │  │
│  │  └─────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────┘  │
└───────┬──────────────────┬──────────────────┬──────────────────┘
        │                  │                  │
        ▼                  ▼                  ▼
┌───────────────┐  ┌───────────────┐  ┌──────────────────┐
│  PostgreSQL   │  │     Redis     │  │  MinIO (S3)      │
│   (Port 5432) │  │  (Port 6379)  │  │  (Port 9000)     │
│               │  │               │  │                  │
│ - User data   │  │ - Sessions    │  │ - PDF files      │
│ - Metadata    │  │ - Cache       │  │ - Images         │
│ - Jobs queue  │  │ - Job queue   │  │ - Temp files     │
└───────────────┘  └───────────────┘  └──────────────────┘
```

## 🔄 Data Flow Examples

### 1. Upload and View PDF Flow

```
┌──────┐                                                    ┌──────────┐
│ User │                                                    │ Frontend │
└───┬──┘                                                    └────┬─────┘
    │                                                            │
    │ 1. Select PDF file                                        │
    │────────────────────────────────────────────────────────>  │
    │                                                            │
    │                                                            │ 2. Validate file
    │                                                            │    (size, type)
    │                                                            │
    │                                                            │ 3. POST /api/upload
    │                                                            │──────────┐
    │                                                            │          ▼
    │                                                    ┌───────────────────┐
    │                                                    │      Backend      │
    │                                                    │   (Controller)    │
    │                                                    └─────────┬─────────┘
    │                                                              │
    │                                                              │ 4. Validate
    │                                                              │    request
    │                                                              │
    │                                                              │ 5. Call Storage
    │                                                              │    Service
    │                                                              │
    │                                                    ┌─────────▼─────────┐
    │                                                    │  Storage Service  │
    │                                                    └─────────┬─────────┘
    │                                                              │
    │                                                              │ 6. Upload to
    │                                                              │    MinIO
    │                                                              │
    │                                                    ┌─────────▼─────────┐
    │                                                    │      MinIO        │
    │                                                    │   (File Storage)  │
    │                                                    └─────────┬─────────┘
    │                                                              │
    │                                                              │ 7. Return URL
    │                                                              │
    │                                                    ┌─────────▼─────────┐
    │                                                    │    PostgreSQL     │
    │                                                    │  (Save metadata)  │
    │                                                    └─────────┬─────────┘
    │                                                              │
    │                                        8. Return file info   │
    │                                           with URL          │
    │    <────────────────────────────────────────────────────────┤
    │                                                              │
    │ 9. Display success                                          │
    │    Store file info in state                                 │
    │                                                              │
    │ 10. GET file from MinIO URL                                 │
    │─────────────────────────────────────────────────────────>   │
    │                                                              │
    │                                                              │ 11. Fetch from
    │                                                              │     MinIO
    │                                                              │
    │                                                    ┌─────────▼─────────┐
    │                                                    │      MinIO        │
    │    <──────────────────────────────────────────────│  (Return PDF)     │
    │                                                    └───────────────────┘
    │                                                              │
    │ 12. Render with PDF.js                                      │
    │     in PdfViewer component                                  │
    │                                                              │
```

### 2. Merge PDFs Flow

```
User selects 2 PDFs to merge
        │
        ▼
Frontend validates files
        │
        ▼
POST /api/pdf/merge
with file IDs
        │
        ▼
Backend Controller
        │
        ├─> Validate request
        │
        ├─> Queue background job
        │   (Bull + Redis)
        │
        └─> Return job ID
                │
                ▼
        Background Worker
                │
                ├─> Fetch PDFs from MinIO
                │
                ├─> Merge using pdf-lib
                │
                ├─> Upload merged PDF to MinIO
                │
                ├─> Save metadata to PostgreSQL
                │
                └─> Update job status
                        │
                        ▼
                Frontend polls for completion
                        │
                        ▼
                Download merged PDF
```

## 📁 Detailed Component Breakdown

### Frontend Components

```
src/
├── components/
│   ├── common/                    # Reusable UI components
│   │   ├── Button.vue            # Styled button
│   │   ├── Modal.vue             # Modal dialog
│   │   ├── Dropdown.vue          # Dropdown menu
│   │   ├── Toast.vue             # Notifications
│   │   └── LoadingSpinner.vue    # Loading indicator
│   │
│   ├── layout/                    # Layout components
│   │   ├── AppLayout.vue         # Main app wrapper
│   │   ├── Header.vue            # Top navigation
│   │   ├── Sidebar.vue           # Side navigation
│   │   └── Footer.vue            # Footer
│   │
│   └── pdf/                       # PDF-specific components
│       ├── PdfViewer.vue         # Main PDF viewer
│       ├── PdfToolbar.vue        # Viewer controls
│       ├── PdfThumbnails.vue     # Page thumbnails
│       ├── FileUpload.vue        # Upload interface
│       ├── MergeTool.vue         # Merge interface
│       ├── SplitTool.vue         # Split interface
│       ├── AnnotationToolbar.vue # Drawing tools
│       └── SignaturePad.vue      # Signature creation
│
├── views/                         # Page components
│   ├── Home.vue                  # Landing page
│   ├── Editor.vue                # Main editor
│   ├── Tools.vue                 # Tools overview
│   └── Settings.vue              # User settings
│
├── composables/                   # Vue composables
│   ├── usePdf.ts                 # PDF state & operations
│   ├── useUpload.ts              # File upload logic
│   ├── useAnnotation.ts          # Annotation handling
│   └── useAuth.ts                # Authentication
│
├── stores/                        # Pinia stores
│   ├── pdf.store.ts              # PDF documents state
│   ├── user.store.ts             # User data
│   └── app.store.ts              # App settings
│
├── services/                      # API services
│   ├── api.service.ts            # Axios instance
│   ├── pdf.service.ts            # PDF API calls
│   ├── upload.service.ts         # Upload handling
│   └── auth.service.ts           # Auth API calls
│
└── utils/                         # Utility functions
    ├── pdf-utils.ts              # PDF helpers
    ├── file-utils.ts             # File handling
    └── validation.ts             # Input validation
```

### Backend Services

```
src/
├── controllers/                   # HTTP request handlers
│   ├── pdf.controller.ts         # PDF operations
│   ├── upload.controller.ts      # File uploads
│   ├── conversion.controller.ts  # Format conversion
│   └── auth.controller.ts        # Authentication
│
├── services/                      # Business logic
│   ├── pdf.service.ts            # PDF operations
│   │   ├── merge()
│   │   ├── split()
│   │   ├── rotate()
│   │   ├── compress()
│   │   └── extractPages()
│   │
│   ├── storage.service.ts        # MinIO operations
│   │   ├── upload()
│   │   ├── download()
│   │   ├── delete()
│   │   └── getSignedUrl()
│   │
│   ├── conversion.service.ts     # Format conversion
│   │   ├── pdfToImage()
│   │   ├── imageToPdf()
│   │   ├── pdfToWord()
│   │   └── wordToPdf()
│   │
│   ├── ocr.service.ts            # OCR processing
│   │   ├── extractText()
│   │   └── makeSearchable()
│   │
│   └── encryption.service.ts     # Security
│       ├── protect()
│       ├── unprotect()
│       └── redact()
│
├── jobs/                          # Background jobs
│   ├── pdf-merge.job.ts          # Merge PDF job
│   ├── pdf-conversion.job.ts     # Conversion job
│   └── ocr.job.ts                # OCR job
│
├── middleware/                    # Express middleware
│   ├── auth.middleware.ts        # JWT verification
│   ├── upload.middleware.ts      # File upload
│   ├── rateLimit.middleware.ts   # Rate limiting
│   └── errorHandler.middleware.ts # Error handling
│
└── models/                        # Database models
    ├── User.model.ts             # User schema
    ├── Document.model.ts         # Document schema
    └── Job.model.ts              # Job schema
```

## 🔐 Security Layers

```
┌─────────────────────────────────────────┐
│         Security Measures               │
├─────────────────────────────────────────┤
│ 1. HTTPS/TLS Encryption                │
│ 2. CORS Configuration                  │
│ 3. Helmet.js Security Headers          │
│ 4. JWT Authentication                  │
│ 5. Rate Limiting                       │
│ 6. Input Validation (Zod)             │
│ 7. SQL Injection Prevention            │
│ 8. XSS Protection                      │
│ 9. File Type Validation                │
│ 10. File Size Limits                   │
│ 11. Signed URLs (MinIO)                │
│ 12. Password Hashing (bcrypt)          │
└─────────────────────────────────────────┘
```

## 📊 Database Schema (PostgreSQL)

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Documents table
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  filename VARCHAR(255) NOT NULL,
  original_name VARCHAR(255) NOT NULL,
  file_size BIGINT NOT NULL,
  mime_type VARCHAR(100) NOT NULL,
  storage_path VARCHAR(500) NOT NULL,
  storage_url VARCHAR(500),
  page_count INTEGER,
  metadata JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Processing jobs table
CREATE TABLE jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  job_type VARCHAR(50) NOT NULL,
  status VARCHAR(50) NOT NULL,
  input_documents JSONB,
  output_document UUID REFERENCES documents(id),
  progress INTEGER DEFAULT 0,
  error_message TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  completed_at TIMESTAMP
);

-- Create indexes
CREATE INDEX idx_documents_user_id ON documents(user_id);
CREATE INDEX idx_documents_created_at ON documents(created_at);
CREATE INDEX idx_jobs_user_id ON jobs(user_id);
CREATE INDEX idx_jobs_status ON jobs(status);
```

## 🚀 Deployment Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Load Balancer                        │
│                  (NGINX / CloudFlare)                   │
└───────┬───────────────────────────┬─────────────────────┘
        │                           │
        ▼                           ▼
┌───────────────┐           ┌───────────────┐
│  Frontend     │           │   Backend     │
│  (Static)     │           │   Instances   │
│   - CDN       │           │   - Docker    │
│   - Vercel    │           │   - PM2       │
└───────────────┘           └───────┬───────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
            ┌──────────────┐ ┌──────────┐ ┌───────────┐
            │ PostgreSQL   │ │  Redis   │ │   MinIO   │
            │ (Managed DB) │ │ (Cache)  │ │  (S3/DO)  │
            └──────────────┘ └──────────┘ └───────────┘
```

## 📈 Scalability Considerations

### Horizontal Scaling
- **Backend**: Multiple Node.js instances behind load balancer
- **Database**: Read replicas for PostgreSQL
- **Storage**: Distributed object storage (MinIO cluster or S3)
- **Jobs**: Multiple Bull workers

### Caching Strategy
- **Redis Cache**: API responses, user sessions
- **CDN**: Frontend static assets
- **Browser**: Service worker for offline capability

### Performance Optimization
- **Code Splitting**: Lazy load features
- **Virtual Scrolling**: Large PDF thumbnail lists
- **Worker Threads**: Heavy computations
- **Streaming**: Large file uploads/downloads

This architecture provides a solid foundation for your PDF Studio application, with clear separation of concerns, scalability, and security built-in from the start.
