# Deployment Configuration for dicacocu.inemec.com

## Production Setup

The application has been configured to work with your domain and port:

- **Domain**: dicacocu.inemec.com
- **Port**: 4500
- **Frontend URL**: https://dicacocu.inemec.com:4500
- **API URL**: https://dicacocu.inemec.com:4500/api
- **Documentation**: https://dicacocu.inemec.com:4500/docs

## Changes Made

### 1. Docker Compose Configuration
- Updated port mapping from `80:80` to `4500:80`
- Frontend now accessible on port 4500

### 2. Backend Configuration (`backend/src/config.py`)
- Added CORS origins for the domain
- Configured to accept requests from dicacocu.inemec.com

### 3. Nginx Configuration (`frontend/nginx.conf`)
- Updated server_name to include dicacocu.inemec.com
- Configured CORS headers for the specific domain
- Proper proxy setup for API endpoints

## Deployment Commands

```bash
# Build and start the application
docker-compose build
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f

# Stop the application
docker-compose down
```

## Environment Variables

Make sure your `.env` file includes:

```bash
# OpenAI Configuration (required for question generation)
OPENAI_API_KEY=your-api-key-here

# Environment
ENVIRONMENT=production
DEBUG=false

# Admin Module
ADMIN_ENABLED=true
PROCEDURES_SOURCE_DIR=data/procedures_source
GENERATION_BATCH_SIZE=5
MAX_RETRIES=3
```

## SSL/HTTPS Considerations

Since the configuration is set for HTTPS, you'll need:

1. **SSL Certificate**: Ensure you have a valid SSL certificate for dicacocu.inemec.com
2. **Reverse Proxy**: Consider using a reverse proxy (nginx/apache) in front of Docker to handle SSL termination
3. **Firewall**: Ensure port 4500 is open and accessible

## Testing the Deployment

After deployment, test these endpoints:

```bash
# Health check
curl https://dicacocu.inemec.com:4500/health

# API status
curl https://dicacocu.inemec.com:4500/api/v1/admin/status

# Frontend (should return HTML)
curl https://dicacocu.inemec.com:4500/
```

## Troubleshooting

If you encounter CORS issues:
1. Check that the domain is correctly configured in `backend/src/config.py`
2. Verify nginx configuration in `frontend/nginx.conf`
3. Ensure the application is running on the correct port

If you need to run on HTTP instead of HTTPS temporarily, update the nginx configuration to change all HTTPS references to HTTP.