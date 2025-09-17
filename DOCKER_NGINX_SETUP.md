# Docker Nginx Setup - Hide Server Header

## Overview

This setup creates a Docker environment with:
- Your Node.js Twilio Webchat application
- Nginx reverse proxy that hides the server header
- Proper security headers
- Health checks

## Files Created

1. **nginx.conf** - Full nginx config with complete server header removal
2. **nginx-simple.conf** - Simple nginx config (hides version only)
3. **Dockerfile** - Node.js application container
4. **Dockerfile.nginx** - Nginx container with headers-more module
5. **Dockerfile.nginx-simple** - Simple nginx container
6. **docker-compose.yml** - Complete setup orchestration

## Quick Start

### Option 1: Complete Server Header Removal (Recommended)

```bash
# Build and start the containers
docker-compose up --build -d

# Check if containers are running
docker-compose ps

# View logs
docker-compose logs -f

# Test the setup
curl -I http://localhost
```

### Option 2: Simple Setup (Version Hidden Only)

If you prefer the simpler setup without additional modules:

```bash
# Edit docker-compose.yml to use the simple nginx dockerfile
# Change: dockerfile: Dockerfile.nginx
# To: dockerfile: Dockerfile.nginx-simple

# Also change the volume mount:
# Change: - ./nginx.conf:/etc/nginx/nginx.conf:ro
# To: - ./nginx-simple.conf:/etc/nginx/nginx.conf:ro

# Then build and start
docker-compose up --build -d
```

## What This Setup Does

### Security Improvements:
1. **Hides nginx version**: `Server: nginx/1.29.1` becomes `Server: nginx` (simple) or completely removed (full)
2. **Adds security headers**:
   - X-Frame-Options: SAMEORIGIN
   - X-Content-Type-Options: nosniff
   - X-XSS-Protection: 1; mode=block
3. **Enables gzip compression**
4. **Proper proxy headers** for your Node.js app

### Architecture:
```
Internet → Nginx (Port 80) → Node.js App (Port 3001)
```

## Testing

After running `docker-compose up --build -d`, test with:

```bash
# Check response headers
curl -I http://localhost

# Expected output (with complete removal):
# HTTP/1.1 200 OK
# Date: Wed, 17 Sep 2025 14:30:00 GMT
# Content-Type: text/html; charset=utf-8
# (No Server header should be present)

# Expected output (simple version):
# HTTP/1.1 200 OK
# Date: Wed, 17 Sep 2025 14:30:00 GMT
# Content-Type: text/html; charset=utf-8
# Server: nginx
# (No version number)
```

## Environment Variables

Create a `.env` file in your project root:

```bash
# .env
NODE_ENV=production
PORT=3001
# Add your other environment variables here
```

## SSL/HTTPS Setup (Future)

To add SSL support later:

1. Obtain SSL certificates
2. Mount them in docker-compose.yml:
   ```yaml
   volumes:
     - ./ssl:/etc/nginx/ssl:ro
   ```
3. Update nginx.conf to include SSL configuration

## Troubleshooting

### Check container logs:
```bash
docker-compose logs app
docker-compose logs nginx
```

### Check container health:
```bash
docker-compose ps
```

### Rebuild containers:
```bash
docker-compose down
docker-compose up --build -d
```

### Access container shell:
```bash
# Node.js app container
docker-compose exec app sh

# Nginx container
docker-compose exec nginx sh
```

## Production Considerations

1. **Environment Variables**: Use proper environment variable management
2. **SSL/TLS**: Add HTTPS configuration
3. **Logging**: Configure proper log rotation
4. **Monitoring**: Add health check endpoints
5. **Security**: Consider additional security headers
6. **Performance**: Tune nginx worker processes based on your server specs

## Stopping the Setup

```bash
# Stop containers
docker-compose down

# Stop and remove volumes
docker-compose down -v

# Stop and remove images
docker-compose down --rmi all
```