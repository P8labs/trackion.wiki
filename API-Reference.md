# API Reference

Complete REST API documentation for Trackion's backend services.

## Base URL

```
http://localhost:8000  # Development
https://your-domain.com  # Production
```

## Authentication

Trackion uses two authentication methods:

1. **Project API Key** - For event tracking (header: `X-Project-Key`)
2. **Bearer Token** - For dashboard APIs (header: `Authorization: Bearer <token>`)

## Event Tracking API

### Batch Event Collection

**Endpoint**: `POST /events/batch`

**Headers**:

- `Content-Type: application/json`
- `X-Project-Key: <your-project-api-key>`

**Request Body**:

```json
[
  {
    "event": "string", // Event name (required)
    "sessionId": "string", // User session ID (required)
    "timestamp": "string", // ISO timestamp (required)
    "userAgent": "string", // User agent (optional)
    "page": {
      "path": "string", // Current page path
      "title": "string", // Page title
      "referrer": "string" // Referrer URL
    },
    "utm": {
      "source": "string", // UTM source
      "medium": "string", // UTM medium
      "campaign": "string" // UTM campaign
    },
    "properties": {
      // Custom event properties
      "key": "value",
      "user_id": "12345",
      "plan": "premium"
    }
  }
]
```

**Response**:

```json
{
  "status": "success",
  "message": "Events processed successfully",
  "data": {
    "processed": 1
  }
}
```

**Example**:

```bash
curl -X POST http://localhost:8000/events/batch \
  -H "Content-Type: application/json" \
  -H "X-Project-Key: your-project-key" \
  -d '[{
    "event": "page_view",
    "sessionId": "sess_123",
    "timestamp": "2024-01-20T12:00:00.000Z",
    "page": {
      "path": "/dashboard",
      "title": "Dashboard",
      "referrer": "https://google.com"
    },
    "utm": {
      "source": "google",
      "medium": "cpc",
      "campaign": "winter_sale"
    },
    "properties": {
      "user_id": "user_456"
    }
  }]'
```

### Project Configuration

**Endpoint**: `GET /events/config?key=<project-key>`

**Response**:

```json
{
  "project_id": "uuid",
  "auto_pageview": true,
  "track_time_spent": true,
  "track_campaign": true,
  "track_clicks": false,
  "max_batch": 10,
  "max_payload_kb": 256
}
```

## Dashboard API

All dashboard APIs require authentication via Bearer token.

### Projects

#### List Projects

**Endpoint**: `GET /api/projects`

**Headers**:

- `Authorization: Bearer <token>`

**Response**:

```json
{
  "status": "success",
  "data": [
    {
      "id": "uuid",
      "name": "My Website",
      "api_key": "project_key_123",
      "auto_pageview": true,
      "track_time_spent": true,
      "track_campaign": true,
      "track_clicks": false,
      "created_at": "2024-01-20T12:00:00Z"
    }
  ]
}
```

#### Create Project

**Endpoint**: `POST /api/projects`

**Request Body**:

```json
{
  "name": "Project Name"
}
```

**Response**:

```json
{
  "status": "success",
  "data": {
    "id": "uuid",
    "name": "Project Name",
    "api_key": "generated_key",
    "created_at": "2024-01-20T12:00:00Z"
  }
}
```

#### Update Project

**Endpoint**: `PUT /api/projects/{id}`

**Request Body**:

```json
{
  "name": "Updated Name",
  "auto_pageview": true,
  "track_time_spent": true,
  "track_campaign": true,
  "track_clicks": false
}
```

#### Delete Project

**Endpoint**: `DELETE /api/projects/{id}`

**Response**:

```json
{
  "status": "success",
  "message": "Project deleted successfully"
}
```

### Analytics

#### Analytics Overview

**Endpoint**: `GET /api/analytics/overview?project_id={id}&period={period}`

**Parameters**:

- `project_id`: Project UUID (required)
- `period`: Time period - `24h`, `7d`, `30d`, `90d` (default: `24h`)

**Response**:

```json
{
  "status": "success",
  "data": {
    "total_events": 1250,
    "unique_sessions": 890,
    "page_views": 1100,
    "custom_events": 150,
    "avg_session_duration": 245000,
    "top_pages": [
      {
        "path": "/",
        "views": 450,
        "unique_visitors": 320
      }
    ],
    "top_events": [
      {
        "event": "button_click",
        "count": 75
      }
    ],
    "traffic_sources": [
      {
        "source": "google",
        "sessions": 245,
        "percentage": 27.5
      }
    ]
  }
}
```

#### Event Timeline

**Endpoint**: `GET /api/analytics/timeline?project_id={id}&period={period}&granularity={granularity}`

**Parameters**:

- `project_id`: Project UUID (required)
- `period`: Time period (required)
- `granularity`: `hour`, `day` (default based on period)

**Response**:

```json
{
  "status": "success",
  "data": [
    {
      "timestamp": "2024-01-20T12:00:00Z",
      "events": 45,
      "sessions": 23,
      "page_views": 38
    }
  ]
}
```

#### Real-time Events

**Endpoint**: `GET /api/analytics/realtime?project_id={id}&limit={limit}`

**Parameters**:

- `project_id`: Project UUID (required)
- `limit`: Number of events (default: 50, max: 100)

**Response**:

```json
{
  "status": "success",
  "data": [
    {
      "id": 12345,
      "event": "page_view",
      "session_id": "sess_123",
      "page_path": "/dashboard",
      "page_title": "Dashboard",
      "utm_source": "google",
      "properties": {},
      "created_at": "2024-01-20T12:00:00Z"
    }
  ]
}
```

## Tracking JavaScript API

### Automatic Script Loading

When you include the tracking script, it automatically:

- Tracks page views (if enabled)
- Sets up session management
- Configures batch event sending

```html
<script
  src="http://localhost:8000/t.js"
  data-project="your-project-key"
></script>
```

### Manual Event Tracking

The script exposes a global `trackion` object:

```javascript
// Track custom events
trackion.track("event_name", {
  property1: "value1",
  user_id: "12345",
});

// Track with custom session
trackion.track(
  "event_name",
  {
    property: "value",
  },
  "custom_session_id",
);
```

### Available Scripts

- `/t.js` - Full tracking script (~8KB)
- `/t.min.js` - Minified version (~4KB)

## Error Responses

All APIs return errors in this format:

```json
{
  "status": "error",
  "message": "Error description",
  "code": "ERROR_CODE"
}
```

### Common Error Codes

- `400` - Bad Request (invalid payload)
- `401` - Unauthorized (missing/invalid auth)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found (resource doesn't exist)
- `429` - Rate Limited (too many requests)
- `500` - Internal Server Error

### Event Collection Errors

- `INVALID_PROJECT_KEY` - Project key not found
- `INVALID_EVENT_PAYLOAD` - Event data validation failed
- `QUOTA_EXCEEDED` - Monthly event limit reached
- `PAYLOAD_TOO_LARGE` - Request body exceeds size limit

## Rate Limits

- **Event Collection**: 1000 requests/minute per project
- **Dashboard API**: 60 requests/minute per user
- **Batch Events**: Max 100 events per request
- **Payload Size**: Max 1MB per request

## Health Check

**Endpoint**: `GET /health`

**Response**:

```json
{
  "status": "ok",
  "timestamp": "2024-01-20T12:00:00Z"
}
```

## Authentication Endpoints

### GitHub OAuth (SaaS only)

- `GET /auth/github` - Initiate OAuth flow
- `GET /auth/github/callback` - OAuth callback
- `POST /auth/logout` - Sign out

For self-hosted installations without OAuth, authentication is bypassed.

## SDK Examples

### JavaScript (Browser)

```javascript
// Manual tracking
trackion.track("signup_completed", {
  plan: "premium",
  user_id: "12345",
  source: "homepage",
});

// Track with page context
trackion.track("form_submitted", {
  form_type: "contact",
  validation_errors: 0,
});
```

### Python

```python
import requests
import json
from datetime import datetime

def track_event(event_name, properties=None, session_id=None):
    payload = [{
        'event': event_name,
        'sessionId': session_id or 'server_session',
        'timestamp': datetime.utcnow().isoformat() + 'Z',
        'page': {
            'path': '/api/endpoint',
            'title': 'API Request'
        },
        'properties': properties or {}
    }]

    response = requests.post(
        'http://localhost:8000/events/batch',
        headers={
            'Content-Type': 'application/json',
            'X-Project-Key': 'your-project-key'
        },
        json=payload
    )
    return response.json()

# Usage
track_event('user_signup', {
    'plan': 'premium',
    'user_id': '12345'
})
```

### Node.js

```javascript
const axios = require("axios");

async function trackEvent(eventName, properties = {}, sessionId = null) {
  const payload = [
    {
      event: eventName,
      sessionId: sessionId || "server_session",
      timestamp: new Date().toISOString(),
      page: {
        path: "/api/endpoint",
        title: "API Request",
      },
      properties,
    },
  ];

  try {
    const response = await axios.post(
      "http://localhost:8000/events/batch",
      payload,
      {
        headers: {
          "Content-Type": "application/json",
          "X-Project-Key": "your-project-key",
        },
      },
    );
    return response.data;
  } catch (error) {
    console.error("Tracking error:", error.response.data);
  }
}

// Usage
await trackEvent("api_call_completed", {
  endpoint: "/users",
  response_time: 150,
  status_code: 200,
});
```

This API reference covers all available endpoints and provides practical examples for integrating Trackion into your applications.
