# Architecture

Technical overview of Trackion's system design, components, and data flow.

## System Overview

Trackion is built as a lightweight, self-hosted telemetry infrastructure with three main components:

1. **API Server** (Go) - Event collection and analytics API
2. **Dashboard** (React) - Web interface for analytics and project management
3. **Database** (PostgreSQL) - Event storage and analytics data
4. **Tracking Script** (JavaScript) - Client-side event collection

```mermaid
graph TB
    subgraph "Client Applications"
        WEB[Website]
        API[Backend APIs]
        MOBILE[Mobile Apps]
    end

    subgraph "Trackion Infrastructure"
        JS[Tracking Script<br/>t.js]
        PROXY[Reverse Proxy<br/>Nginx/Traefik]

        subgraph "API Server (Go)"
            ROUTER[Chi Router]
            AUTH[Auth Middleware]
            EVENTS[Events API]
            ANALYTICS[Analytics API]
            PROJECTS[Projects API]
        end

        subgraph "Frontend"
            REACT[React Dashboard]
            UI[Tailwind UI]
        end

        DB[(PostgreSQL<br/>Database)]
    end

    WEB --> JS
    API --> EVENTS
    MOBILE --> EVENTS

    JS --> PROXY
    REACT --> PROXY

    PROXY --> ROUTER
    ROUTER --> AUTH
    AUTH --> EVENTS
    AUTH --> ANALYTICS
    AUTH --> PROJECTS

    EVENTS --> DB
    ANALYTICS --> DB
    PROJECTS --> DB
```

## Core Components

### API Server (Backend)

Built with Go 1.21+ using the Chi router framework.

**Key Features**:

- High-performance event ingestion
- RESTful API design
- Connection pooling with PostgreSQL
- GitHub OAuth authentication
- Rate limiting and CORS support
- Structured logging

**Project Structure**:

```
cmd/
├── main.go          # Application entry point
├── api.go           # HTTP server and routing setup

internal/
├── config/          # Configuration management
├── core/            # Core domain logic
├── features/        # Feature modules
│   ├── auth/        # Authentication & authorization
│   ├── events/      # Event collection
│   ├── projects/    # Project management
│   ├── dashboard/   # Analytics API
│   └── tracker/     # Tracking script serving
├── repository/      # Database layer
├── res/             # Response utilities
└── static/          # Embedded static files
```

**HTTP Routing**:

```go
// Public endpoints
POST /events/batch           // Event collection
GET  /events/config          // Project configuration
GET  /t.js, /t.min.js       // Tracking scripts
GET  /health                 // Health check

// OAuth (SaaS mode)
GET  /auth/github            // GitHub OAuth
GET  /auth/github/callback   // OAuth callback
POST /auth/logout            // Sign out

// Protected API (requires auth)
/api/projects/*             // Project management
/api/analytics/*            // Analytics data
```

### Database Layer

PostgreSQL 15+ with optimized schema for analytics workloads.

**Connection Management**:

- Connection pooling via pgxpool
- Automatic retry logic
- Health checks and monitoring
- Read/write splitting support

**Performance Optimizations**:

- Strategic indexing for time-series queries
- JSONB for flexible event properties
- Efficient pagination
- Bulk insert operations

### Frontend Dashboard

Modern React application with TypeScript and Tailwind CSS.

**Technology Stack**:

- **React 18** with hooks and context
- **TypeScript** for type safety
- **Tailwind CSS** for styling
- **Vite** for build tooling
- **TanStack Query** for data fetching
- **Recharts** for data visualization

**Component Architecture**:

```
src/
├── components/         # Reusable UI components
│   ├── ui/            # Base UI components (buttons, forms)
│   ├── dashboard/     # Dashboard-specific components
│   └── Layout.tsx     # Main layout wrapper
├── pages/             # Route components
├── hooks/             # Custom React hooks
├── store/             # Global state management
├── lib/               # Utility functions
└── types/             # TypeScript definitions
```

**State Management**:

- React Context for authentication
- TanStack Query for server state
- Local state for UI interactions

### Tracking Script

Lightweight JavaScript SDK for client-side event collection.

**Features**:

- Automatic page view tracking
- Session management with localStorage
- Batch event sending
- UTM parameter capture
- Configurable tracking options
- Minimal bundle size (~4KB minified)

**Core Functions**:

```javascript
// Automatic initialization
(function () {
  // Extract project key from script tag
  const projectKey = script.getAttribute("data-project");

  // Setup session management
  const sessionId = getOrCreateSession();

  // Configure batch sending
  const eventQueue = [];
  setInterval(flushEvents, 5000);

  // Auto-track page views (if enabled)
  if (config.auto_pageview) {
    trackPageView();
  }

  // Expose global API
  window.trackion = { track };
})();
```

## Data Flow

### Event Collection Flow

```mermaid
sequenceDiagram
    participant Client as Website
    participant Script as t.js
    participant API as API Server
    participant DB as PostgreSQL

    Client->>Script: Page load
    Script->>API: GET /events/config
    API->>Script: Project settings

    Note over Script: Auto-track page view
    Script->>Script: Queue event

    Client->>Script: trackion.track()
    Script->>Script: Queue custom event

    Note over Script: Every 5 seconds
    Script->>API: POST /events/batch
    API->>API: Validate project key
    API->>API: Process events
    API->>DB: Insert events
    DB->>API: Success
    API->>Script: {"processed": 2}
```

### Analytics Query Flow

```mermaid
sequenceDiagram
    participant Dashboard as React Dashboard
    participant API as API Server
    participant DB as PostgreSQL

    Dashboard->>API: GET /api/analytics/overview
    API->>API: Authenticate user
    API->>API: Validate project access
    API->>DB: Complex analytics query
    DB->>API: Aggregated results
    API->>API: Format response
    API->>Dashboard: Analytics data
    Dashboard->>Dashboard: Update charts
```

## Security Architecture

### Authentication & Authorization

**Two-Tier Security Model**:

1. **Project API Keys** (Event Collection)
   - UUID-based project keys
   - Rate limited per project
   - CORS protection
   - No user context required

2. **Bearer Tokens** (Dashboard API)
   - GitHub OAuth in SaaS mode
   - Admin token for self-hosted
   - Role-based access control
   - Session management

**Security Flow**:

```mermaid
graph LR
    subgraph "Event Collection"
        A[Client] -->|X-Project-Key| B[Events API]
        B --> C[Rate Limiter]
        C --> D[Project Validation]
    end

    subgraph "Dashboard API"
        E[Dashboard] -->|Bearer Token| F[Auth Middleware]
        F --> G[User Validation]
        G --> H[Project Ownership]
        H --> I[Protected API]
    end
```

### Data Protection

- **In Transit**: HTTPS/TLS encryption
- **At Rest**: Database encryption (optional)
- **Privacy**: Self-hosted data ownership
- **Compliance**: GDPR-friendly with data control

## Performance Characteristics

### Throughput Benchmarks

| Component       | Metric                 | Performance    |
| --------------- | ---------------------- | -------------- |
| Event Ingestion | Events/second          | 10,000+        |
| API Latency     | P99 Response Time      | <100ms         |
| Database        | Concurrent Connections | 100+           |
| Frontend        | Load Time              | <2s            |
| Tracking Script | Bundle Size            | 4KB (minified) |

### Scalability Patterns

**Vertical Scaling**:

- Increase server resources (CPU, RAM)
- Database connection pool tuning
- PostgreSQL performance optimization

**Horizontal Scaling**:

- Load balance multiple API servers
- Database read replicas for analytics
- CDN for tracking script distribution
- Container orchestration (Kubernetes)

### Resource Usage

**Minimal Deployment**:

- API Server: 128MB RAM, 0.1 CPU
- Database: 256MB RAM, 0.1 CPU
- Dashboard: Static files (CDN)

**Production Deployment**:

- API Server: 512MB-1GB RAM, 0.5-1 CPU
- Database: 2GB+ RAM, 1+ CPU
- Load Balancer: 256MB RAM, 0.1 CPU

## Database Design

### Schema Overview

```sql
-- Core entities
users           # User accounts (GitHub OAuth)
subscriptions   # Plan limits and quotas
projects        # Analytics projects
events          # All tracked events

-- Indexes for performance
idx_events_project_time     # (project_id, created_at)
idx_events_event_name      # (event_name)
idx_events_project_event   # (project_id, event_name)
```

### Event Storage Strategy

**Single Table Design**:

- All events in one `events` table
- JSONB properties for flexibility
- Time-series partitioning (future)
- Efficient compression

**Data Retention**:

- Configurable retention policies
- Automatic archival (planned)
- Bulk deletion support
- Export capabilities

### Analytics Queries

**Common Query Patterns**:

```sql
-- Event overview
SELECT
  COUNT(*) as total_events,
  COUNT(DISTINCT session_id) as unique_sessions,
  DATE_TRUNC('hour', created_at) as hour
FROM events
WHERE project_id = $1 AND created_at >= $2
GROUP BY hour;

-- Top pages
SELECT
  page_path,
  COUNT(*) as views,
  COUNT(DISTINCT session_id) as unique_visitors
FROM events
WHERE project_id = $1 AND event_name = 'page_view'
GROUP BY page_path
ORDER BY views DESC;

-- Custom event analysis
SELECT
  properties->>'button_text' as button,
  COUNT(*) as clicks
FROM events
WHERE project_id = $1 AND event_name = 'button_click'
GROUP BY button;
```

## Technology Choices

### Why Go for Backend?

- **Performance**: Compiled language with great concurrency
- **Simplicity**: Clean syntax, excellent standard library
- **Deployment**: Single binary, minimal dependencies
- **Ecosystem**: Great HTTP frameworks (Chi) and database libraries

### Why PostgreSQL?

- **JSONB**: Perfect for flexible event properties
- **Performance**: Excellent for analytics queries
- **Reliability**: ACID compliance, proven track record
- **Features**: Advanced indexing, full-text search

### Why React for Frontend?

- **Ecosystem**: Rich component libraries and tooling
- **TypeScript**: Better developer experience and reliability
- **Performance**: Virtual DOM and modern optimizations
- **Community**: Large ecosystem and ongoing support

### Why Chi Router?

- **Lightweight**: Minimal overhead, fast routing
- **Composable**: Middleware-based architecture
- **Compatible**: Standard net/http compatible
- **Features**: Context support, route groups

## Configuration Management

### Environment-Based Config

```go
type Config struct {
    DatabaseURL     string `env:"DATABASE_URL,required"`
    Port           string `env:"PORT" default:"8000"`
    AdminToken     string `env:"ADMIN_TOKEN,required"`

    // Optional OAuth
    GitHubClientID     string `env:"GITHUB_CLIENT_ID"`
    GitHubClientSecret string `env:"GITHUB_CLIENT_SECRET"`

    // Rate limiting
    RateLimit int `env:"RATE_LIMIT" default:"1000"`

    // CORS
    AllowedOrigins []string `env:"ALLOWED_ORIGINS" separator:","`
}
```

### Runtime Configuration

- Hot-reload for non-critical settings
- Database-driven project settings
- Feature flags for new functionality
- A/B testing support (planned)

## Monitoring & Observability

### Built-in Metrics

- Request/response metrics
- Database query performance
- Event processing rates
- Error rates and patterns

### Logging Strategy

```go
// Structured logging with slog
logger.Info("Event processed",
    "project_id", projectID,
    "event_count", len(events),
    "duration", processingTime,
)
```

### Health Checks

```go
// Health endpoint
func (h *handler) Health(w http.ResponseWriter, r *http.Request) {
    // Check database connectivity
    if err := h.db.Ping(r.Context()); err != nil {
        http.Error(w, "Database unavailable", 503)
        return
    }

    json.NewEncoder(w).Encode(map[string]string{
        "status": "ok",
        "timestamp": time.Now().Format(time.RFC3339),
    })
}
```

## Future Architecture Plans

### Microservices Evolution

- Event ingestion service
- Analytics processing service
- Real-time notification service
- Data export service

### Advanced Analytics

- Real-time stream processing
- Machine learning insights
- Predictive analytics
- Custom dashboards

### Enterprise Features

- Multi-tenancy support
- Advanced permissions
- Audit logging
- SSO integration

This architecture provides a solid foundation for scalable, self-hosted analytics while maintaining simplicity and developer experience.
