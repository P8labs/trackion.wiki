# Trackion Documentation

Trackion is an open-source analytics stack for teams that want lightweight event tracking, a modern dashboard, and self-hosted data ownership.

## Start Here

- [Introduction](Introduction)
- [SaaS Guide](SaaS-Guide)
- [Quick Start](Quick-Start)
- [Self Hosting](Self-Hosting)
- [API Reference](API-Reference)
- [JavaScript API](JavaScript-API)
- [Architecture](Architecture)
- [Database Schema](Database-Schema)

## What You Get

- Go backend with PostgreSQL
- Event ingestion endpoints for browser/server tracking
- Dashboard APIs for projects, analytics, and usage
- Token login for self-host mode and GitHub OAuth for SaaS mode
- Tracker script served by your own server at `/t.js` and `/t.min.js`

## Quick Reality Check

Current default local ports:

- API: `http://localhost:8000`
- Web app (Vite dev): `http://localhost:5173`
- PostgreSQL: `localhost:5432`

Use [SaaS Guide](SaaS-Guide) to try Trackion first, then follow [Quick Start](Quick-Start) and [Self Hosting](Self-Hosting) when you are ready to run your own stack.
