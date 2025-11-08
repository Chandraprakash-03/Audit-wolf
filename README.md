# Audit Wolf

**AI-Powered Smart Contract Security Analysis Platform**

Audit Wolf is a comprehensive smart contract auditing platform that combines cutting-edge AI analysis with traditional static analysis tools to provide detailed security assessments of Solidity contracts. Built with modern web technologies and designed for scalability, security, and user experience.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Node.js](https://img.shields.io/badge/node.js-v18+-green.svg)
![TypeScript](https://img.shields.io/badge/typescript-v5+-blue.svg)
![Next.js](https://img.shields.io/badge/next.js-15.5+-black.svg)

## Features

### Core Capabilities

- **AI-Powered Analysis**: Advanced AI models for intelligent vulnerability detection
- **Static Analysis**: Integration with Slither and other industry-standard tools
- **Multi-Blockchain Support**: Ethereum, Solana, Cardano, and cross-chain analysis
- **Real-time Progress Tracking**: WebSocket-based live updates during analysis
- **Comprehensive Reporting**: HTML and PDF report generation with detailed findings
- **Smart Contract Validation**: Solidity code validation and complexity metrics

### Platform Features

- **User Authentication**: Secure JWT-based authentication with Supabase
- **Subscription Management**: Tiered access with credit-based usage tracking
- **Responsive Design**: Mobile-first design with dark/light theme support
- **Accessibility**: WCAG 2.1 compliant interface with full keyboard navigation
- **Performance Monitoring**: Built-in performance tracking and optimization
- **Queue Management**: Redis-based job queue for scalable analysis processing

## Architecture

### Monorepo Structure

```
audit-wolf/
├── application/          # Next.js Frontend Application
│   ├── src/
│   │   ├── app/         # Next.js App Router pages
│   │   ├── components/  # Reusable UI components
│   │   ├── contexts/    # React contexts (Theme, Auth)
│   │   ├── hooks/       # Custom React hooks
│   │   ├── lib/         # Utility libraries
│   │   ├── services/    # API service layer
│   │   └── types/       # TypeScript type definitions
│   └── __tests__/       # Frontend test suites
├── services/            # Node.js Backend API
│   ├── src/
│   │   ├── routes/      # Express.js API routes
│   │   ├── services/    # Business logic services
│   │   ├── models/      # Database models
│   │   ├── middleware/  # Express middleware
│   │   ├── utils/       # Utility functions
│   │   └── test/        # Backend test suites
│   └── scripts/         # Automation scripts
└── docs/                # Documentation
```

### Technology Stack

#### Frontend (Application)

- **Framework**: Next.js 15.5 with App Router
- **Language**: TypeScript 5+
- **Styling**: Tailwind CSS 4 with custom design system
- **UI Components**: Radix UI primitives with custom components
- **State Management**: React Context + Custom hooks
- **Authentication**: Supabase Auth integration
- **Testing**: Jest + React Testing Library + Playwright

#### Backend (Services)

- **Runtime**: Node.js with Express.js
- **Language**: TypeScript 5+
- **Database**: Supabase (PostgreSQL) with Row Level Security
- **Queue**: Redis with Bull queue management
- **Authentication**: JWT with Supabase integration
- **Analysis Tools**: Slither, custom AI models via LangChain
- **Documentation**: OpenAPI 3.0 with Swagger UI
- **Testing**: Jest + Supertest + Artillery (load testing)

#### Infrastructure & DevOps

- **Database**: PostgreSQL via Supabase
- **Caching**: Redis for sessions and queue management
- **File Storage**: Supabase Storage for reports and contracts
- **Monitoring**: Sentry for error tracking
- **Logging**: Winston with daily rotation
- **Security**: Helmet.js, CORS, rate limiting

## Quick Start

### Prerequisites

- Node.js 18+ and npm
- Redis server (for queue management)
- Supabase account and project
- Python 3.8+ (for Slither integration)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Chandraprakash-03/Audit-wolf.git
   cd audit-wolf
   ```

2. **Install dependencies**

   ```bash
   npm run install:all
   ```

3. **Environment Setup**

   Create `.env` files in both `application/` and `services/` directories:

   **application/.env.local**

   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   NEXT_PUBLIC_API_URL=http://localhost:3001/api
   ```

   **services/.env**

   ```env
   # Database
   SUPABASE_URL=your_supabase_url
   SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

   # Redis
   REDIS_URL=redis://localhost:6379

   # AI Services
   OPENAI_API_KEY=your_openai_api_key

   # Security
   JWT_SECRET=your_jwt_secret

   # Optional: Error Tracking
   SENTRY_DSN=your_sentry_dsn
   ```

4. **Database Setup**

   ```bash
   cd services
   npm run migrate
   ```

5. **Install Analysis Tools**
   ```bash
   # Install Slither for static analysis
   pip install slither-analyzer
   ```

### Development

**Start both frontend and backend:**

```bash
npm run dev
```

**Or start individually:**

```bash
# Frontend (http://localhost:3000)
npm run dev:frontend

# Backend (http://localhost:3001)
npm run dev:backend
```

### Production Build

```bash
npm run build
npm run start
```

## API Documentation

The API is fully documented with OpenAPI 3.0 specification:

- **Development**: http://localhost:3001/api-docs

### Key Endpoints

- `POST /api/auth/login` - User authentication
- `POST /api/contracts` - Upload smart contracts
- `POST /api/analysis/start` - Start security analysis
- `GET /api/analysis/{auditId}/progress` - Real-time progress
- `GET /api/analysis/{auditId}/results` - Analysis results
- `POST /api/reports/generate` - Generate audit reports

## Testing

### Frontend Testing

```bash
cd application
npm run test              # Unit tests
npm run test:e2e          # End-to-end tests
npm run test:coverage     # Coverage report
```

### Backend Testing

```bash
cd services
npm run test              # Unit tests
npm run test:integration  # Integration tests
npm run test:load         # Load testing
```

### Comprehensive Testing

```bash
# Run all tests
npm run test:all

# Specific test suites
npm run test:auth
npm run test:analysis
npm run test:reports
```

## Security Features

### Authentication & Authorization

- JWT-based authentication with refresh tokens
- Row Level Security (RLS) in database
- API rate limiting and request throttling
- Input sanitization and validation

### Smart Contract Security

- Multi-layered analysis approach
- AI-powered vulnerability detection
- Static analysis with Slither integration
- Comprehensive security reporting

### Infrastructure Security

- HTTPS enforcement in production
- Security headers with Helmet.js
- CORS configuration
- Environment variable protection

## UI/UX Features

### Design System

- **Responsive Design**: Mobile-first approach with breakpoint-specific layouts
- **Theme System**: Light/dark mode with system preference detection
- **Accessibility**: WCAG 2.1 AA compliant with full keyboard navigation
- **Loading States**: Skeleton components for better perceived performance

### User Experience

- Real-time analysis progress with WebSocket updates
- Intuitive contract upload with drag-and-drop
- Interactive vulnerability reports with filtering
- Comprehensive dashboard with analytics

## Performance & Monitoring

### Performance Optimizations

- Database query optimization with proper indexing
- Redis caching for frequently accessed data
- CDN integration for static assets
- Lazy loading and code splitting

### Monitoring & Observability

- Application performance monitoring with Sentry
- Structured logging with Winston
- Health check endpoints for system monitoring
- Queue monitoring and metrics

## Deployment

### Docker Support

```bash
# Build and run with Docker Compose
docker-compose up --build
```

### Environment-Specific Configurations

- Development: Hot reloading, debug logging
- Staging: Production-like with additional logging
- Production: Optimized builds, error tracking, monitoring

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow TypeScript best practices
- Write comprehensive tests for new features
- Ensure accessibility compliance
- Update documentation for API changes

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Slither**: Static analysis framework by Trail of Bits
- **OpenAI**: AI models for intelligent analysis
- **Supabase**: Backend-as-a-Service platform
- **Next.js**: React framework for production
- **Tailwind CSS**: Utility-first CSS framework

---

**Built with ❤️ for the blockchain security community**
