# Self-Hosting Guide

Complete guide for deploying Trackion on your own infrastructure.

## Overview

Trackion is designed to be self-hosted, giving you complete control over your analytics data. This guide covers various deployment options from development to production.

## Prerequisites

### Minimum Requirements

- **CPU**: 1 vCPU
- **RAM**: 512MB
- **Storage**: 10GB SSD
- **OS**: Linux (Ubuntu 20.04+ recommended)

### Recommended Requirements

- **CPU**: 2+ vCPU
- **RAM**: 2GB+
- **Storage**: 50GB+ SSD with regular backups
- **Network**: Public IP with SSL certificate

### Software Dependencies

- Docker & Docker Compose (recommended)
- Or: Go 1.21+, PostgreSQL 15+, Node.js 18+

## Deployment Options

## Option 1: Docker Compose (Recommended)

### Basic Setup

1. **Clone Repository**

```bash
git clone https://github.com/p8labs/trackion
cd trackion
```

2. **Configure Environment**

```bash
# Create environment file
cat > .env << EOF
# Database
POSTGRES_USER=trackion
POSTGRES_PASSWORD=your_secure_password
POSTGRES_DB=trackion
DATABASE_URL=postgres://trackion:your_secure_password@database:5432/trackion

# Server
PORT=8000
ADMIN_TOKEN=your_secure_admin_token

# Optional: GitHub OAuth
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
EOF
```

3. **Update Docker Compose**

```yaml
# docker-compose.yml
services:
  database:
    container_name: trackion_db
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "5432:5432"
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - trackion

  api:
    container_name: trackion_api
    build: .
    environment:
      DATABASE_URL: ${DATABASE_URL}
      PORT: ${PORT}
      ADMIN_TOKEN: ${ADMIN_TOKEN}
      GITHUB_CLIENT_ID: ${GITHUB_CLIENT_ID}
      GITHUB_CLIENT_SECRET: ${GITHUB_CLIENT_SECRET}
    ports:
      - "8000:8000"
    depends_on:
      - database
    networks:
      - trackion

  dashboard:
    container_name: trackion_dashboard
    build:
      context: ./dashboard
    environment:
      VITE_API_URL: http://localhost:8000
    ports:
      - "3000:3000"
    networks:
      - trackion

volumes:
  db-data:

networks:
  trackion:
```

4. **Start Services**

```bash
docker-compose up -d
```

5. **Verify Installation**

```bash
# Check service status
docker-compose ps

# Check API health
curl http://localhost:8000/health

# View logs
docker-compose logs api
```

### Production Docker Setup

For production, create additional configurations:

**docker-compose.prod.yml**:

```yaml
services:
  database:
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - db-data:/var/lib/postgresql/data
      - ./postgres-init:/docker-entrypoint-initdb.d

  api:
    restart: unless-stopped
    environment:
      DATABASE_URL_FILE: /run/secrets/database_url
      ADMIN_TOKEN_FILE: /run/secrets/admin_token
    secrets:
      - database_url
      - admin_token
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  dashboard:
    restart: unless-stopped
    environment:
      VITE_API_URL: https://api.yourdomain.com

  # Add reverse proxy
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - api
      - dashboard

secrets:
  db_password:
    file: ./secrets/db_password.txt
  database_url:
    file: ./secrets/database_url.txt
  admin_token:
    file: ./secrets/admin_token.txt
```

## Option 2: Manual Installation

### Database Setup

1. **Install PostgreSQL**

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install postgresql postgresql-contrib

# Start service
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

2. **Create Database**

```sql
-- Connect as postgres user
sudo -u postgres psql

-- Create user and database
CREATE USER trackion WITH PASSWORD 'your_secure_password';
CREATE DATABASE trackion OWNER trackion;
GRANT ALL PRIVILEGES ON DATABASE trackion TO trackion;
\q
```

### Backend Setup

1. **Install Go**

```bash
# Download and install Go 1.21+
wget https://golang.org/dl/go1.21.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.21.0.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
```

2. **Build Application**

```bash
# Clone and build
git clone https://github.com/p8labs/trackion
cd trackion

# Install dependencies
go mod download

# Build binary
go build -o trackion cmd/main.go
```

3. **Configure Environment**

```bash
# Create .env file
cat > .env << EOF
DATABASE_URL=postgres://trackion:your_secure_password@localhost:5432/trackion
PORT=8000
ADMIN_TOKEN=your_secure_admin_token
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
EOF
```

4. **Run Migrations**

```bash
go run cmd/migrate.go
```

5. **Start Service**

```bash
# Development
./trackion

# Production with systemd
sudo cp trackion /usr/local/bin/
sudo cp trackion.service /etc/systemd/system/
sudo systemctl enable trackion
sudo systemctl start trackion
```

### Frontend Setup

1. **Install Node.js**

```bash
# Using NodeSource repository
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

2. **Build Dashboard**

```bash
cd dashboard

# Install dependencies
npm install

# Configure environment
cat > .env << EOF
VITE_API_URL=http://localhost:8000
EOF

# Build for production
npm run build

# Serve with nginx or serve static files
```

## Option 3: Kubernetes

### Basic Deployment

**namespace.yaml**:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: trackion
```

**database.yaml**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: trackion
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15-alpine
          env:
            - name: POSTGRES_DB
              value: trackion
            - name: POSTGRES_USER
              value: trackion
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: trackion
spec:
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
```

**api.yaml**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: trackion-api
  namespace: trackion
spec:
  replicas: 2
  selector:
    matchLabels:
      app: trackion-api
  template:
    metadata:
      labels:
        app: trackion-api
    spec:
      containers:
        - name: api
          image: trackion:latest
          env:
            - name: DATABASE_URL
              value: "postgres://trackion:password@postgres:5432/trackion"
            - name: PORT
              value: "8000"
          ports:
            - containerPort: 8000
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 30
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: trackion-api
  namespace: trackion
spec:
  selector:
    app: trackion-api
  ports:
    - port: 8000
      targetPort: 8000
```

## Reverse Proxy Configuration

### Nginx

**nginx.conf**:

```nginx
upstream trackion_api {
    server localhost:8000;
}

upstream trackion_dashboard {
    server localhost:3000;
}

server {
    listen 80;
    server_name yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com;

    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;

    # Dashboard
    location / {
        proxy_pass http://trackion_dashboard;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # API
    location /api/ {
        proxy_pass http://trackion_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Event tracking
    location /events/ {
        proxy_pass http://trackion_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Tracking scripts
    location ~ ^/t\.(min\.)?js$ {
        proxy_pass http://trackion_api;
        proxy_set_header Host $host;
        add_header Access-Control-Allow-Origin *;
        add_header Cache-Control "public, max-age=86400";
    }
}
```

### Traefik

**docker-compose.traefik.yml**:

```yaml
services:
  traefik:
    image: traefik:v3.0
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.letsencrypt.acme.email=your@email.com"
      - "--certificatesresolvers.letsencrypt.acme.storage=/acme.json"
      - "--certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web"
    ports:
      - "80:80"
      - "443:443"
      - "8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
      - "./acme.json:/acme.json"

  api:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.api.rule=Host(`api.yourdomain.com`)"
      - "traefik.http.routers.api.entrypoints=websecure"
      - "traefik.http.routers.api.tls.certresolver=letsencrypt"

  dashboard:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dashboard.rule=Host(`yourdomain.com`)"
      - "traefik.http.routers.dashboard.entrypoints=websecure"
      - "traefik.http.routers.dashboard.tls.certresolver=letsencrypt"
```

## Environment Variables

### Required Variables

```bash
DATABASE_URL=postgres://user:password@host:5432/dbname
PORT=8000
ADMIN_TOKEN=secure_random_string
```

### Optional Variables

```bash
# GitHub OAuth (for SaaS mode)
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret

# Rate limiting
RATE_LIMIT_REQUESTS=1000
RATE_LIMIT_WINDOW=60

# CORS
ALLOWED_ORIGINS=https://yourdomain.com,https://app.yourdomain.com

# Logging
LOG_LEVEL=info
LOG_FORMAT=json

# Performance
DB_MAX_CONNECTIONS=20
DB_MAX_IDLE=5
```

## SSL/TLS Configuration

### Let's Encrypt with Certbot

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d yourdomain.com

# Auto-renewal
sudo crontab -e
# Add: 0 12 * * * /usr/bin/certbot renew --quiet
```

### Manual SSL Setup

```bash
# Generate self-signed certificate (development only)
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

# Or use existing certificates
# Copy your cert.pem and key.pem to /etc/nginx/ssl/
```

## Security Considerations

### Database Security

- Use strong passwords (minimum 20 characters)
- Enable SSL connections
- Restrict network access
- Regular backups with encryption
- Monitor for suspicious queries

### Application Security

- Keep ADMIN_TOKEN secure and rotate regularly
- Use HTTPS in production
- Configure CORS properly
- Set up rate limiting
- Monitor API access logs
- Keep dependencies updated

### Infrastructure Security

- Use firewall (ufw/iptables)
- Disable unused services
- Keep OS updated
- Use SSH keys instead of passwords
- Set up intrusion detection
- Regular security updates

## Monitoring and Maintenance

### Health Checks

```bash
# API health
curl https://yourdomain.com/health

# Database health
psql $DATABASE_URL -c "SELECT 1"

# Docker health
docker-compose ps
```

### Logging

```bash
# Application logs
docker-compose logs -f api

# Database logs
docker-compose logs -f database

# System logs
journalctl -u trackion -f
```

### Backups

```bash
# Database backup
pg_dump $DATABASE_URL > backup_$(date +%Y%m%d_%H%M%S).sql

# Automated backup script
#!/bin/bash
BACKUP_DIR="/backups"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
pg_dump $DATABASE_URL | gzip > $BACKUP_DIR/trackion_$TIMESTAMP.sql.gz

# Keep only last 30 days
find $BACKUP_DIR -name "trackion_*.sql.gz" -mtime +30 -delete
```

### Performance Monitoring

- Monitor CPU, RAM, and disk usage
- Track database query performance
- Monitor API response times
- Set up alerts for high error rates
- Regular performance reviews

## Scaling Considerations

### Horizontal Scaling

- Use load balancer for multiple API instances
- Database read replicas for analytics queries
- CDN for tracking script distribution
- Container orchestration (Kubernetes)

### Database Optimization

- Regular VACUUM and ANALYZE
- Proper indexing strategy
- Connection pooling
- Query optimization
- Archive old data

## Troubleshooting

### Common Issues

**Database Connection Failed**

```bash
# Check database status
docker-compose exec database pg_isready

# Check connection string
echo $DATABASE_URL

# Reset connection
docker-compose restart database
```

**High Memory Usage**

```bash
# Check container memory
docker stats

# Adjust PostgreSQL settings
# max_connections = 50
# shared_buffers = 256MB
```

**SSL Certificate Issues**

```bash
# Check certificate expiry
openssl x509 -in cert.pem -text -noout | grep "Not After"

# Test SSL configuration
openssl s_client -connect yourdomain.com:443
```

### Support Resources

- **GitHub Issues**: [Report problems](https://github.com/p8labs/trackion/issues)
- **Documentation**: This wiki
- **Email**: hello@p8labs.tech
- **Community**: GitHub Discussions

This guide provides comprehensive coverage for self-hosting Trackion in various environments, from development to production-scale deployments.
