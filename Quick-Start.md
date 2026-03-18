# Quick Start Guide

Get Trackion up and running in under 2 minutes with this step-by-step guide.

## Prerequisites

- Docker and Docker Compose (recommended)
- Or: Go 1.21+, PostgreSQL 15+, Node.js 18+ (for manual installation)

## Option 1: Docker (Recommended)

### 1. Clone and Start

```bash
# Clone the repository
git clone https://github.com/p8labs/trackion
cd trackion

# Start all services
docker-compose up -d
```

### 2. Access the Application

- **Dashboard**: [http://localhost:3000](http://localhost:3000)
- **API Server**: [http://localhost:8000](http://localhost:8000)
- **Health Check**: [http://localhost:8000/health](http://localhost:8000/health)

### 3. Create Your First Project

1. Open the dashboard at http://localhost:3000
2. Sign in (for self-hosted: any email works)
3. Create a new project
4. Copy your project's API key

### 4. Add Tracking to Your Website

Add this script tag to your website's `<head>`:

```html
<script
  src="http://localhost:8000/t.js"
  data-project="your-project-api-key"
></script>
```

**That's it!** Trackion will automatically start tracking:

- Page views
- User sessions
- Referrer information
- UTM campaign parameters

## Option 2: Manual Installation

### 1. Setup Database

```bash
# Start PostgreSQL (adjust for your system)
createdb trackion
```

### 2. Setup Backend

```bash
# Install dependencies
go mod download

# Create .env file
cat > .env << EOF
DATABASE_URL=postgres://user:password@localhost:5432/trackion
PORT=8000
ADMIN_TOKEN=your-secure-admin-token
EOF

# Run migrations
go run cmd/migrate.go

# Start API server
go run cmd/main.go
```

### 3. Setup Frontend

```bash
cd dashboard

# Install dependencies
npm install

# Create .env file
cat > .env << EOF
VITE_API_URL=http://localhost:8000
EOF

# Start development server
npm run dev
```

## Next Steps

### Send Custom Events

Track specific actions using the REST API:

```javascript
// Track a custom event
fetch("http://localhost:8000/events/batch", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-Project-Key": "your-project-api-key",
  },
  body: JSON.stringify([
    {
      event: "button_click",
      sessionId: "user-session-id",
      timestamp: new Date().toISOString(),
      page: {
        path: window.location.pathname,
        title: document.title,
      },
      properties: {
        button_text: "Sign Up",
        user_id: "12345",
      },
    },
  ]),
});
```

### Configure Project Settings

In your project dashboard, you can configure:

- **Auto Pageview**: Automatically track page views (default: enabled)
- **Track Time Spent**: Track time spent on pages (default: enabled)
- **Track Campaign**: Track UTM parameters (default: enabled)
- **Track Clicks**: Track button and link clicks (default: disabled)

### Production Deployment

For production use:

1. **Use HTTPS**: Configure SSL certificates
2. **Secure Database**: Use strong passwords and network isolation
3. **Environment Variables**: Set secure values for tokens and keys
4. **CORS**: Configure CORS for your domains
5. **Monitoring**: Set up health checks and monitoring

See [Self Hosting](Self-Hosting) guide for detailed production setup.

## Troubleshooting

### Common Issues

**Q: Docker containers fail to start**

```bash
# Check logs
docker-compose logs

# Restart services
docker-compose restart
```

**Q: Database connection fails**

- Verify PostgreSQL is running
- Check connection string in .env
- Ensure database exists and is accessible

**Q: Frontend can't connect to API**

- Verify API server is running on port 8000
- Check CORS configuration
- Verify VITE_API_URL in dashboard/.env

**Q: Tracking script not loading**

- Check browser console for errors
- Verify script src URL is correct
- Ensure data-project attribute matches your API key

### Getting Help

- **GitHub Issues**: [Report bugs and request features](https://github.com/p8labs/trackion/issues)
- **Documentation**: Browse this wiki for detailed guides
- **Email**: hello@p8labs.tech for direct support

## What's Next?

- Read the [API Reference](API-Reference) for complete endpoint documentation
- Learn about [Architecture](Architecture) to understand how Trackion works
- Explore [Self Hosting](Self-Hosting) for production deployment options
