# Database Schema

Complete documentation of Trackion's PostgreSQL database schema, including tables, indexes, and relationships.

## Overview

Trackion uses PostgreSQL 15+ with a clean, normalized schema designed for analytics workloads. The database stores user accounts, projects, and event data with optimized indexes for fast querying.

## Schema Diagram

```mermaid
erDiagram
    users {
        uuid id PK
        text email UK
        text name
        text github_id UK
        timestamptz created_at
    }

    subscriptions {
        uuid id PK
        uuid user_id FK
        text plan
        integer monthly_event_limit
        text status
        timestamptz current_period_end
        timestamptz created_at
    }

    projects {
        uuid id PK
        uuid owner_id FK
        text name
        text api_key UK
        boolean auto_pageview
        boolean track_time_spent
        boolean track_campaign
        boolean track_clicks
        timestamptz created_at
    }

    events {
        bigserial id PK
        uuid project_id FK
        text event_name
        text session_id
        text page_path
        text page_title
        text referrer
        text utm_source
        text utm_medium
        text utm_campaign
        jsonb properties
        timestamptz created_at
    }

    users ||--o{ subscriptions : owns
    users ||--o{ projects : owns
    projects ||--o{ events : contains
```

## Core Tables

### users

Stores user account information, primarily for GitHub OAuth authentication.

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    name TEXT,
    github_id TEXT UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Columns**:

- `id`: Primary key (UUID v4)
- `email`: User's email address (unique, required)
- `name`: Display name from GitHub
- `github_id`: GitHub user ID for OAuth (unique, optional)
- `created_at`: Account creation timestamp

**Constraints**:

- Email must be unique across all users
- GitHub ID must be unique when present
- Both email and GitHub ID can be used for authentication

**Example Data**:

```sql
INSERT INTO users VALUES
('f47ac10b-58cc-4372-a567-0e02b2c3d479', 'john@example.com', 'John Doe', '12345', now()),
('6ba7b810-9dad-11d1-80b4-00c04fd430c8', 'jane@example.com', 'Jane Smith', '67890', now());
```

### subscriptions

Manages user subscription plans and limits (future-proofing for SaaS features).

```sql
CREATE TABLE subscriptions (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    plan TEXT NOT NULL DEFAULT 'free',
    monthly_event_limit INTEGER NOT NULL DEFAULT 200000,
    status TEXT NOT NULL DEFAULT 'active',
    current_period_end TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Columns**:

- `id`: Primary key (UUID v4)
- `user_id`: Foreign key to users table
- `plan`: Subscription plan type ('free', 'pro', 'enterprise')
- `monthly_event_limit`: Maximum events per month
- `status`: Subscription status ('active', 'cancelled', 'expired')
- `current_period_end`: When current billing period ends
- `created_at`: Subscription creation timestamp

**Plan Types**:

- `free`: 200,000 events/month
- `pro`: 1,000,000 events/month (planned)
- `enterprise`: Unlimited events (planned)

### projects

Analytics projects that contain tracked events.

```sql
CREATE TABLE projects (
    id UUID PRIMARY KEY,
    owner_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    api_key TEXT NOT NULL UNIQUE,
    auto_pageview BOOLEAN NOT NULL DEFAULT true,
    track_time_spent BOOLEAN NOT NULL DEFAULT true,
    track_campaign BOOLEAN NOT NULL DEFAULT true,
    track_clicks BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Columns**:

- `id`: Primary key (UUID v4)
- `owner_id`: Foreign key to users table
- `name`: Human-readable project name
- `api_key`: Unique API key for event collection
- `auto_pageview`: Enable automatic page view tracking
- `track_time_spent`: Track time spent on pages
- `track_campaign`: Track UTM campaign parameters
- `track_clicks`: Track click events (future feature)
- `created_at`: Project creation timestamp

**API Key Generation**:

```go
func generateAPIKey() string {
    return fmt.Sprintf("tk_%s", uuid.New().String()[:16])
}
// Example: "tk_f47ac10b58cc4372"
```

**Example Data**:

```sql
INSERT INTO projects VALUES
('550e8400-e29b-41d4-a716-446655440000', 'f47ac10b-58cc-4372-a567-0e02b2c3d479',
 'My Website', 'tk_f47ac10b58cc4372', true, true, true, false, now());
```

### events

Core table storing all tracked events and analytics data.

```sql
CREATE TABLE events (
    id BIGSERIAL PRIMARY KEY,
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,

    event_name TEXT NOT NULL,
    session_id TEXT,

    page_path TEXT,
    page_title TEXT,
    referrer TEXT,

    utm_source TEXT,
    utm_medium TEXT,
    utm_campaign TEXT,

    properties JSONB NOT NULL DEFAULT '{}'::jsonb,

    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Columns**:

- `id`: Primary key (auto-incrementing bigserial)
- `project_id`: Foreign key to projects table
- `event_name`: Type of event ('page_view', 'button_click', etc.)
- `session_id`: User session identifier
- `page_path`: Current page path
- `page_title`: Page title
- `referrer`: HTTP referrer URL
- `utm_source`: UTM source parameter
- `utm_medium`: UTM medium parameter
- `utm_campaign`: UTM campaign parameter
- `properties`: Custom event properties (JSONB)
- `created_at`: Event timestamp

**Common Event Types**:

- `page_view`: Automatic page view tracking
- `session_start`: New session begins
- `button_click`: User clicks tracked button
- `form_submit`: Form submission
- `signup_complete`: User registration
- `purchase`: E-commerce transaction

**Properties Examples**:

```json
// Button click event
{
  "button_text": "Sign Up",
  "button_id": "signup-btn",
  "user_id": "12345",
  "plan_selected": "premium"
}

// Page view event
{
  "page_category": "product",
  "product_id": "widget-123",
  "user_agent": "Mozilla/5.0...",
  "viewport": "1920x1080"
}

// Custom business event
{
  "action": "file_upload",
  "file_size": 2048576,
  "file_type": "image/jpeg",
  "processing_time": 1250
}
```

## Performance Indexes

Strategic indexes for fast analytics queries:

```sql
-- Primary project + time index for dashboard queries
CREATE INDEX idx_events_project_time
ON events(project_id, created_at);

-- Event name lookup
CREATE INDEX idx_events_event_name
ON events(event_name);

-- Project + event type analysis
CREATE INDEX idx_events_project_event
ON events(project_id, event_name);

-- Time-based queries and cleanup
CREATE INDEX idx_events_created_at
ON events(created_at);

-- Project ownership queries
CREATE INDEX idx_projects_owner_id
ON projects(owner_id);
```

### Index Usage Patterns

**Dashboard Overview Query**:

```sql
-- Uses idx_events_project_time
SELECT COUNT(*) FROM events
WHERE project_id = $1
  AND created_at >= $2;
```

**Event Type Analysis**:

```sql
-- Uses idx_events_project_event
SELECT event_name, COUNT(*) FROM events
WHERE project_id = $1
GROUP BY event_name;
```

**Time Series Analytics**:

```sql
-- Uses idx_events_project_time
SELECT
  DATE_TRUNC('hour', created_at) as hour,
  COUNT(*) as events
FROM events
WHERE project_id = $1
  AND created_at >= NOW() - INTERVAL '24 hours'
GROUP BY hour
ORDER BY hour;
```

## Data Types & Constraints

### UUID Usage

All primary keys use UUID v4 for:

- Security: Non-guessable identifiers
- Distribution: Better for sharded databases
- APIs: Safe to expose in URLs

```sql
-- Generate UUID in PostgreSQL
SELECT gen_random_uuid();

-- Generate UUID in Go
import "github.com/google/uuid"
id := uuid.New()
```

### JSONB Properties

Event properties use JSONB for:

- **Flexibility**: Store arbitrary custom data
- **Performance**: Native indexing and querying
- **Structure**: Maintain JSON structure validation

```sql
-- Query JSONB properties
SELECT * FROM events
WHERE properties->>'user_id' = '12345';

-- Index JSONB properties
CREATE INDEX idx_events_user_id
ON events USING GIN ((properties->>'user_id'));

-- Complex JSONB queries
SELECT
  properties->>'plan' as plan,
  COUNT(*) as signups
FROM events
WHERE event_name = 'signup_complete'
  AND properties ? 'plan'
GROUP BY properties->>'plan';
```

### Timestamp Handling

All timestamps use `TIMESTAMPTZ` (timezone-aware):

- **Consistency**: UTC storage with timezone info
- **Flexibility**: Automatic conversion for different timezones
- **Accuracy**: Precise event ordering across regions

```sql
-- Always stored in UTC
INSERT INTO events (created_at) VALUES (NOW());

-- Query with timezone conversion
SELECT created_at AT TIME ZONE 'America/New_York'
FROM events;
```

## Migration History

Trackion uses Goose for database migrations:

### Migration 1: Initial Schema

**File**: `20260315093445_create_events_projects.sql`

- Creates users, subscriptions, projects, events tables
- Adds primary indexes
- Sets up foreign key constraints

### Migration 2: Project Settings

**File**: `20260316053808_add_project_settings.sql`

- Adds tracking configuration columns to projects
- Enables granular control over auto-tracking features

### Migration 3: Authentication

**File**: `20260316080824_add_auth_session_table.sql`

- Adds authentication session management
- Supports both OAuth and admin token auth

### Migration 4: Enhanced Fields

**File**: `20260318073340_add_more_fields.sql`

- Additional event tracking fields
- Performance optimizations

## Query Patterns & Examples

### Common Analytics Queries

**Event Overview**:

```sql
SELECT
  COUNT(*) as total_events,
  COUNT(DISTINCT session_id) as unique_sessions,
  COUNT(CASE WHEN event_name = 'page_view' THEN 1 END) as page_views,
  COUNT(CASE WHEN event_name != 'page_view' THEN 1 END) as custom_events
FROM events
WHERE project_id = $1
  AND created_at >= $2;
```

**Top Pages**:

```sql
SELECT
  page_path,
  COUNT(*) as views,
  COUNT(DISTINCT session_id) as unique_visitors,
  AVG(CASE WHEN properties ? 'time_spent'
      THEN (properties->>'time_spent')::INTEGER
      ELSE NULL END) as avg_time_spent
FROM events
WHERE project_id = $1
  AND event_name = 'page_view'
  AND page_path IS NOT NULL
GROUP BY page_path
ORDER BY views DESC
LIMIT 10;
```

**Traffic Sources**:

```sql
SELECT
  COALESCE(utm_source, 'direct') as source,
  COUNT(DISTINCT session_id) as sessions,
  COUNT(*) as events
FROM events
WHERE project_id = $1
  AND created_at >= $2
GROUP BY utm_source
ORDER BY sessions DESC;
```

**Real-time Events**:

```sql
SELECT
  id,
  event_name,
  session_id,
  page_path,
  properties,
  created_at
FROM events
WHERE project_id = $1
ORDER BY created_at DESC
LIMIT 50;
```

### Performance Considerations

**Large Table Optimization**:

```sql
-- Partition by time (future enhancement)
CREATE TABLE events_2024_01 PARTITION OF events
FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

-- Bulk operations
INSERT INTO events (project_id, event_name, session_id, created_at)
SELECT $1, $2, $3, $4
WHERE NOT EXISTS (
  SELECT 1 FROM events
  WHERE project_id = $1 AND session_id = $3 AND created_at = $4
);
```

**Query Optimization**:

```sql
-- Use covering indexes
CREATE INDEX idx_events_analytics
ON events(project_id, created_at)
INCLUDE (event_name, session_id, page_path);

-- Optimize aggregations
SELECT
  DATE_TRUNC('day', created_at) as day,
  COUNT(*) as events
FROM events
WHERE project_id = $1
  AND created_at >= $2
GROUP BY day
ORDER BY day;
```

## Data Retention & Cleanup

### Retention Policies

**Default Retention**: Unlimited (user controlled)
**Recommended Retention**: 2 years for analytics

```sql
-- Manual cleanup (run monthly)
DELETE FROM events
WHERE created_at < NOW() - INTERVAL '2 years';

-- Soft delete approach (future)
ALTER TABLE events ADD COLUMN deleted_at TIMESTAMPTZ;
CREATE INDEX idx_events_deleted_at ON events(deleted_at);
```

### Archival Strategy

```sql
-- Archive old events to separate table
CREATE TABLE events_archive (LIKE events);

-- Move data
INSERT INTO events_archive
SELECT * FROM events
WHERE created_at < NOW() - INTERVAL '1 year';

DELETE FROM events
WHERE created_at < NOW() - INTERVAL '1 year';
```

## Backup & Recovery

### Backup Commands

```bash
# Full database backup
pg_dump -h localhost -U trackion trackion > backup.sql

# Events table only
pg_dump -h localhost -U trackion -t events trackion > events_backup.sql

# Compressed backup
pg_dump -h localhost -U trackion trackion | gzip > backup.sql.gz
```

### Recovery Commands

```bash
# Restore full database
psql -h localhost -U trackion trackion < backup.sql

# Restore specific table
psql -h localhost -U trackion trackion < events_backup.sql
```

This database schema provides a solid foundation for analytics data storage while maintaining flexibility for future enhancements and scaling requirements.
