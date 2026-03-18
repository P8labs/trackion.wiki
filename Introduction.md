Trackion is a lightweight telemetry infrastructure tool designed for developers who need **real-time analytics** and **custom event tracking** without the complexity of enterprise solutions.

## What is Trackion?

Trackion helps you understand what's happening in your applications by providing:

- **📈 Real-time Analytics** - Track page views, user sessions, and engagement metrics
- **🎯 Custom Events** - Monitor specific actions, workflows, and business metrics
- **🔒 Privacy-First** - Self-hosted solution with complete data ownership
- **⚡ Quick Setup** - Start tracking in under 2 minutes with a simple script tag

## Key Features

### Analytics Tracking

Monitor your website or application with automatic page view tracking, session management, and user engagement metrics. Get insights into how users interact with your application in real-time.

### Custom Events

Track any action or workflow in your application using a simple REST API. From user signups to complex business processes - if it's important to your business, you can track it with flexible JSONB properties.

### Real-time Dashboard

View all your metrics in a clean, minimal dashboard built with React and TypeScript. See what's happening in your application right now, not hours later.

### Developer Experience

- **Simple Integration**: One script tag to get started
- **RESTful API**: Clean API for custom events
- **Multiple Projects**: Manage multiple applications
- **Open Source**: MIT licensed, completely transparent
- **Self-Hosted**: Complete data ownership and privacy

## Architecture Overview

**Backend**: Go with Chi router and PostgreSQL
**Frontend**: React with TypeScript and Tailwind CSS  
**Tracking**: Lightweight JavaScript SDK (~4KB minified)
**Deployment**: Docker Compose with reverse proxy support

```bash
# Get started in 2 minutes
git clone https://github.com/p8labs/trackion
cd trackion && docker-compose up -d

# Dashboard: http://localhost:3000
# API: http://localhost:8000
```

## Current Status

✅ **Production Ready Features**:

- Real-time analytics and page view tracking
- Custom event tracking with flexible properties
- Multi-project management with API keys
- GitHub OAuth authentication
- Self-hosted deployments with PostgreSQL
- React dashboard with real-time insights
- JavaScript SDK with automatic session management

🚧 **In Development**:

- Advanced workflow and pipeline tracking
- Enhanced data visualizations
- Real-time notifications
- Performance monitoring features

## What's Different?

Unlike other analytics solutions, Trackion is:

- **Self-hosted** - Your data stays on your servers
- **Developer-focused** - Built by developers, for developers
- **Minimal** - No bloated features you don't need
- **Fast** - Lightweight tracking with minimal overhead
- **Open Source** - MIT licensed, audit the code
- **Privacy-First** - No cookies, no fingerprinting, no vendor lock-in

## Use Cases

### Web Analytics

Track page views, user sessions, bounce rates, and user engagement across your website with automatic page view detection.

### Application Monitoring

Monitor key user actions, form submissions, API calls, and application flows with custom event tracking.

### Business Metrics

Track conversions, signups, purchases, and custom KPIs with flexible properties and real-time reporting.

### Performance Insights

Understand how users interact with your application, identify bottlenecks, and optimize user experience.

## Technology Stack

- **Backend**: Go 1.21+ with Chi router
- **Database**: PostgreSQL 15+ with JSONB support
- **Frontend**: React 18 with TypeScript
- **Styling**: Tailwind CSS with shadcn/ui components
- **Authentication**: GitHub OAuth via Goth
- **Deployment**: Docker with docker-compose
- **Tracking**: Vanilla JavaScript SDK

## Getting Started

Ready to add analytics to your application?

1. **[Quick Start](Quick-Start)** - Get up and running in 2 minutes
2. **[API Reference](API-Reference)** - Complete REST API documentation
3. **[JavaScript API](JavaScript-API)** - Client-side tracking guide
4. **[Self Hosting](Self-Hosting)** - Production deployment options

## Documentation

This wiki contains comprehensive documentation:

- **[Architecture](Architecture)** - Technical overview and system design
- **[Database Schema](Database-Schema)** - Data model and optimization
- **[Self Hosting](Self-Hosting)** - Deployment and production setup

## Support & Community

- **GitHub Repository**: [p8labs/trackion](https://github.com/p8labs/trackion)
- **Issues**: Report bugs and request features
- **Discussions**: Ask questions and share ideas
- **Email**: hello@p8labs.dev

Built with ❤️ by [P8Labs](https://p8labs.dev) under the MIT License.
