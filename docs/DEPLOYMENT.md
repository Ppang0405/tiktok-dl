# Deployment Guide

## 🚀 Deployment Options

### Quick Deploy Options

#### 1. Vercel (Recommended)

**One-click deploy:**
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Ppang0405/tiktok-dl)

**Manual Vercel Deployment:**
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Configure environment variables
vercel env add REDIS_URL
```

#### 2. Railway

**One-click deploy:**
[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template/tiktok-dl)

#### 3. Render

**One-click deploy:**
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/Ppang0405/tiktok-dl)

## 🐳 Docker Deployment

### Using Docker Compose (Recommended)

```bash
# Clone repository
git clone https://github.com/Ppang0405/tiktok-dl.git
cd tiktok-dl

# Start services
docker-compose up -d

# View logs
docker-compose logs -f
```

### Manual Docker Build

```bash
# Build image
docker build -t tiktok-dl .

# Run container
docker run -d \
  --name tiktok-dl \
  -p 3000:3000 \
  -e REDIS_URL=redis://redis:6379 \
  tiktok-dl
```

## ☁️ Cloud Platform Deployments

### AWS

#### Using Elastic Beanstalk

```bash
# Install EB CLI
pip install awsebcli

# Initialize EB
eb init tiktok-dl

# Create environment
eb create production

# Deploy
eb deploy
```

#### Using ECS

```yaml
# docker-compose.yml for ECS
version: '3.8'
services:
  app:
    image: hansputera/tiktok-dl:latest
    ports:
      - "3000:3000"
    environment:
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis

  redis:
    image: redis:alpine
```

### Google Cloud

#### Using Cloud Run

```bash
# Build and push to GCR
gcloud builds submit --tag gcr.io/PROJECT-ID/tiktok-dl

# Deploy to Cloud Run
gcloud run deploy tiktok-dl \
  --image gcr.io/PROJECT-ID/tiktok-dl \
  --platform managed \
  --port 3000 \
  --set-env-vars REDIS_URL=redis://redis:6379
```

### DigitalOcean

#### Using App Platform

```yaml
# .do/app.yaml
name: tiktok-dl
services:
- name: web
  source_dir: /
  github:
    repo: Ppang0405/tiktok-dl
    branch: main
  run_command: yarn start
  environment_slug: node-js
  instance_count: 1
  instance_size_slug: basic-xxs
  envs:
  - key: REDIS_URL
    value: ${redis.REDIS_URL}
  - key: NODE_ENV
    value: production

databases:
- name: redis
  engine: REDIS
  size: basic
  num_nodes: 1
```

## 🔧 Environment Configuration

### Required Environment Variables

```bash
# Redis Configuration
REDIS_URL=redis://localhost:6379

# Application Settings
NODE_ENV=production
NEXT_PUBLIC_API_URL=https://your-domain.com

# Optional: Rate Limiting
RATE_LIMIT_MAX=60
RATE_LIMIT_WINDOW=120

# Optional: Cache Settings
PROVIDER_CACHE_TTL=3600
MAX_ROTATE_COUNT=3
```

### Redis Setup

#### Local Redis
```bash
# Install Redis
brew install redis  # macOS
sudo apt install redis-server  # Ubuntu

# Start Redis
redis-server

# Test connection
redis-cli ping
```

#### Cloud Redis

**Redis Cloud:**
```bash
REDIS_URL=redis://username:password@host:port
```

**AWS ElastiCache:**
```bash
REDIS_URL=redis://cluster-endpoint:6379
```

**Google Memorystore:**
```bash
REDIS_URL=redis://region-project.redis.googleapis.com:6379
```

## 🔒 Security Configuration

### HTTPS Setup

#### Using Caddy (Simple)

```bash
# Install Caddy
brew install caddy  # macOS
sudo apt install caddy  # Ubuntu

# Caddyfile
your-domain.com {
    reverse_proxy localhost:3000
    encode gzip
}
```

#### Using Nginx

```nginx
# /etc/nginx/sites-available/tiktok-dl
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

### SSL Certificate

```bash
# Using Let's Encrypt
sudo certbot --nginx -d your-domain.com

# Automatic renewal
sudo crontab -e
# Add: 0 12 * * * /usr/bin/certbot renew --quiet
```

## 📊 Monitoring & Logging

### Application Monitoring

#### Using PM2

```bash
# Install PM2
npm install -g pm2

# Start application
pm2 start yarn --name "tiktok-dl" -- start

# Monitor
pm2 monit

# View logs
pm2 logs tiktok-dl
```

#### Health Check Endpoint

```typescript
// app/api/health/route.ts
export async function GET() {
    return Response.json({
        status: 'healthy',
        timestamp: new Date().toISOString(),
        version: '2.0.0'
    });
}
```

### Log Management

#### Winston Logger Setup

```typescript
// lib/logger.ts
import winston from 'winston';

export const logger = winston.createLogger({
    level: 'info',
    format: winston.format.json(),
    transports: [
        new winston.transports.File({ filename: 'error.log', level: 'error' }),
        new winston.transports.File({ filename: 'combined.log' }),
    ],
});
```

## 🚀 Performance Optimization

### Caching Configuration

```typescript
// lib/redis.ts
import { Redis } from 'ioredis';

export const redisClient = new Redis(process.env.REDIS_URL!, {
    maxRetriesPerRequest: 3,
    retryDelayOnFailover: 100,
    enableReadyCheck: false,
    maxmemory: '512mb',
    maxmemoryPolicy: 'allkeys-lru',
});
```

### CDN Setup

#### Using Cloudflare

1. **Add your domain to Cloudflare**
2. **Configure DNS records**
3. **Enable CDN caching**
4. **Set cache rules for API responses**

#### Cache Rules

```javascript
// Cache API responses for 5 minutes
/http:\/\/api\.your-domain\.com\/api\// 5m

// Don't cache download endpoints
/http:\/\/api\.your-domain\.com\/api\/download\// no-cache
```

## 🔄 Backup & Recovery

### Database Backup

```bash
# Redis backup
redis-cli --rdb /path/to/backup.rdb

# Automated backup script
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
redis-cli --rdb /backups/redis_$DATE.rdb
```

### Application Backup

```bash
# Backup application files
tar -czf backup_$DATE.tar.gz /path/to/app

# Backup environment variables
cp .env .env.backup
```

## 📈 Scaling

### Horizontal Scaling

#### Using Docker Swarm

```bash
# Initialize swarm
docker swarm init

# Deploy stack
docker stack deploy -c docker-compose.yml tiktok-dl

# Scale services
docker service scale tiktok-dl_app=3
```

#### Using Kubernetes

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tiktok-dl
spec:
  replicas: 3
  selector:
    matchLabels:
      app: tiktok-dl
  template:
    metadata:
      labels:
        app: tiktok-dl
    spec:
      containers:
      - name: tiktok-dl
        image: hansputera/tiktok-dl:latest
        ports:
        - containerPort: 3000
        env:
        - name: REDIS_URL
          value: "redis://redis-service:6379"
```

### Load Balancing

#### Using Nginx

```nginx
upstream tiktok_dl_backend {
    server app1:3000;
    server app2:3000;
    server app3:3000;
}

server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://tiktok_dl_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 🔧 Maintenance

### Update Procedure

```bash
# Pull latest changes
git pull origin main

# Install dependencies
yarn install

# Build application
yarn build

# Restart services
docker-compose restart

# Verify deployment
curl https://your-domain.com/api/health
```

### Rollback Procedure

```bash
# View deployment history
docker image ls hansputera/tiktok-dl

# Rollback to previous version
docker tag hansputera/tiktok-dl:v1 hansputera/tiktok-dl:latest
docker-compose up -d
```

## 🚨 Troubleshooting

### Common Issues

#### Application Won't Start

```bash
# Check logs
docker-compose logs app

# Check environment variables
docker-compose exec app env

# Test Redis connection
docker-compose exec redis redis-cli ping
```

#### High Memory Usage

```bash
# Monitor memory usage
docker stats

# Check Redis memory
docker-compose exec redis redis-cli info memory

# Clear Redis cache
docker-compose exec redis redis-cli FLUSHALL
```

#### Slow Response Times

```bash
# Check network connectivity
ping redis

# Monitor provider response times
curl -w "@curl-format.txt" -o /dev/null -s https://snaptik.app

# Optimize Redis configuration
docker-compose exec redis redis-cli CONFIG SET maxmemory 512mb
```

---

*Deployment Guide Version: 2.0.0 | Last Updated: September 2025*
