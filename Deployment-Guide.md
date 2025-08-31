# Deployment Guide

This guide covers deploying the Office Tracker application using Docker, environment configuration, database setup, and production deployment strategies.

## Quick Start - Docker Deployment

### Prerequisites

- Docker Engine 20.10+
- Docker Compose v2.0+
- 4GB+ available memory
- Port 3000, 5432, 6379 available

### Basic Docker Deployment

1. **Clone and prepare the repository:**
```bash
git clone <repository-url>
cd liatrio-app
cp .env.example .env
```

2. **Configure environment variables:**
```bash
# Edit .env with your production values
nano .env
```

3. **Start all services:**
```bash
docker-compose up -d
```

4. **Initialize the database:**
```bash
docker-compose exec app npm run db:generate
docker-compose exec app npm run db:migrate
docker-compose exec app npm run db:seed
```

## Environment Configuration

### Required Environment Variables

```env
# Database
DATABASE_URL="postgresql://office_tracker:office_tracker_password@postgres:5432/office_tracker"

# Authentication
NEXTAUTH_SECRET="your-super-secret-key-change-in-production"
NEXTAUTH_URL="https://your-domain.com"

# OAuth (Optional)
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"
```

### Production Environment Variables

```env
# Application
NODE_ENV="production"
PORT=3000
APP_URL="https://your-domain.com"

# Security
CORS_ORIGIN="https://your-domain.com"
RATE_LIMIT_MAX=1000
RATE_LIMIT_WINDOW_MS=900000

# Monitoring
SENTRY_DSN="your-sentry-dsn"
LOG_LEVEL="error"
LOG_FORMAT="json"

# Features
ENABLE_REAL_TIME_UPDATES=true
ENABLE_EMAIL_NOTIFICATIONS=true
ENABLE_ANALYTICS=true
ENABLE_QR_CHECKIN=true
```

## Database Setup

### PostgreSQL Configuration

#### Local Development
```bash
# Using Docker
docker run --name office-tracker-postgres \
  -e POSTGRES_USER=office_tracker \
  -e POSTGRES_PASSWORD=office_tracker_password \
  -e POSTGRES_DB=office_tracker \
  -p 5432:5432 \
  -d postgres:15-alpine
```

#### Production Database

**Option 1: Managed Database (Recommended)**
- AWS RDS PostgreSQL
- Google Cloud SQL
- DigitalOcean Managed Database
- Supabase

**Option 2: Self-hosted PostgreSQL**
```yaml
# docker-compose.prod.yml
postgres:
  image: postgres:15-alpine
  volumes:
    - postgres_data:/var/lib/postgresql/data
    - ./backups:/backups
  environment:
    POSTGRES_USER: ${POSTGRES_USER}
    POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    POSTGRES_DB: ${POSTGRES_DB}
    POSTGRES_INITDB_ARGS: "--encoding=UTF8 --locale=en_US.UTF-8"
  command: |
    postgres
    -c max_connections=200
    -c shared_buffers=256MB
    -c effective_cache_size=1GB
    -c maintenance_work_mem=64MB
    -c checkpoint_completion_target=0.9
    -c wal_buffers=16MB
    -c default_statistics_target=100
```

### Database Migration & Seeding

```bash
# Generate Prisma client
npm run db:generate

# Run migrations
npm run db:migrate

# Seed initial data
npm run db:seed

# View database
npm run db:studio
```

### Backup Strategy

```bash
#!/bin/bash
# scripts/backup-db.sh
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="backup_${DATE}.sql"

docker-compose exec -T postgres pg_dump \
  -U office_tracker \
  -h localhost \
  -d office_tracker \
  --no-password > backups/$BACKUP_FILE

# Keep only last 7 days
find backups/ -name "backup_*.sql" -mtime +7 -delete
```

## Production Deployment Options

### Option 1: Cloud Platforms (Easiest)

#### Vercel Deployment
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod

# Configure environment variables via Vercel dashboard
# Connect external PostgreSQL database
```

#### Railway Deployment
```bash
# Install Railway CLI
npm i -g @railway/cli

# Login and deploy
railway login
railway up
```

#### DigitalOcean App Platform
```yaml
# .do/app.yaml
name: office-tracker
services:
- name: web
  source_dir: /
  github:
    repo: your-username/liatrio-app
    branch: main
  run_command: npm start
  environment_slug: node-js
  instance_count: 1
  instance_size_slug: basic-xxs
  envs:
  - key: DATABASE_URL
    value: ${db.DATABASE_URL}
  - key: NEXTAUTH_SECRET
    value: your-secret
databases:
- engine: PG
  name: db
  num_nodes: 1
  size: basic-xs
  version: "15"
```

### Option 2: VPS/Dedicated Server

#### Nginx + PM2 Setup

1. **Install dependencies:**
```bash
# Install Node.js, PostgreSQL, Redis, Nginx
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs postgresql redis-server nginx
```

2. **Setup PM2:**
```bash
npm install -g pm2

# Create ecosystem file
cat > ecosystem.config.js << EOF
module.exports = {
  apps: [{
    name: 'office-tracker',
    script: 'npm',
    args: 'start',
    cwd: '/var/www/office-tracker',
    instances: 2,
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    }
  }]
}
EOF

# Start application
pm2 start ecosystem.config.js
pm2 startup
pm2 save
```

3. **Configure Nginx:**
```nginx
# /etc/nginx/sites-available/office-tracker
server {
    listen 80;
    server_name your-domain.com;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Option 3: Kubernetes

#### Basic Kubernetes Manifests

```yaml
# k8s/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: office-tracker

---
# k8s/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: office-tracker-config
  namespace: office-tracker
data:
  NODE_ENV: "production"
  ENABLE_REAL_TIME_UPDATES: "true"

---
# k8s/secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: office-tracker-secrets
  namespace: office-tracker
type: Opaque
stringData:
  DATABASE_URL: "postgresql://user:pass@postgres:5432/db"
  NEXTAUTH_SECRET: "your-secret"

---
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: office-tracker
  namespace: office-tracker
spec:
  replicas: 3
  selector:
    matchLabels:
      app: office-tracker
  template:
    metadata:
      labels:
        app: office-tracker
    spec:
      containers:
      - name: office-tracker
        image: your-registry/office-tracker:latest
        ports:
        - containerPort: 3000
        envFrom:
        - configMapRef:
            name: office-tracker-config
        - secretRef:
            name: office-tracker-secrets
        livenessProbe:
          httpGet:
            path: /api/health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /api/health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5

---
# k8s/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: office-tracker-service
  namespace: office-tracker
spec:
  selector:
    app: office-tracker
  ports:
  - port: 80
    targetPort: 3000
  type: ClusterIP
```

## SSL/HTTPS Setup

### Let's Encrypt with Certbot

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d your-domain.com

# Auto-renewal
sudo crontab -e
# Add: 0 12 * * * /usr/bin/certbot renew --quiet
```

### Nginx SSL Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;
    
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
    
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Monitoring & Health Checks

### Application Health Endpoint

The application includes `/api/health` endpoint that checks:
- Database connectivity
- Redis connectivity (if configured)
- Application status

```bash
curl https://your-domain.com/api/health
```

### Docker Health Checks

```yaml
# In docker-compose.yml
healthcheck:
  test: ["CMD-SHELL", "curl -f http://localhost:3000/api/health || exit 1"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 40s
```

### Monitoring with Uptime Robot

1. Create account at uptimerobot.com
2. Add HTTP(s) monitor for your domain
3. Configure alerts via email/SMS/Slack

## Performance Optimization

### Production Build Optimization

```dockerfile
# Multi-stage Dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM node:18-alpine AS runner
WORKDIR /app
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT 3000

CMD ["node", "server.js"]
```

### Database Connection Pooling

```env
# Optimize DATABASE_URL for production
DATABASE_URL="postgresql://user:pass@host:5432/db?connection_limit=20&pool_timeout=20"
```

## Troubleshooting

### Common Issues

1. **Database Connection Failed**
   - Check `DATABASE_URL` format
   - Verify network connectivity
   - Ensure database is running

2. **Auth Not Working**
   - Verify `NEXTAUTH_SECRET` is set
   - Check `NEXTAUTH_URL` matches domain
   - Validate OAuth credentials

3. **Build Failures**
   - Clear `.next` directory
   - Update Node.js version
   - Check TypeScript errors

4. **Performance Issues**
   - Enable Redis caching
   - Optimize database queries
   - Use CDN for static assets

### Debug Commands

```bash
# Check application logs
docker-compose logs app -f

# Database connection test
docker-compose exec postgres psql -U office_tracker -d office_tracker -c "\dt"

# Redis connection test
docker-compose exec redis redis-cli ping

# Application health check
curl -f http://localhost:3000/api/health

# Performance monitoring
docker stats
```

## Security Checklist

- [ ] Environment variables secured
- [ ] Database credentials rotated
- [ ] SSL/TLS enabled
- [ ] CORS configured properly
- [ ] Rate limiting enabled
- [ ] Security headers configured
- [ ] Dependencies updated
- [ ] Backup strategy implemented
- [ ] Monitoring enabled
- [ ] Error tracking configured

This deployment guide provides comprehensive coverage for deploying the Office Tracker application across various environments and platforms.