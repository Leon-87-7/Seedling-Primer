# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
# Install dependencies
npm install

# Development mode (runs both Nuxt.js frontend and FastAPI backend concurrently)
npm run dev

# Run only Nuxt.js frontend
npm run nuxt-dev

# Run only FastAPI backend
npm run fastapi-dev

# Build for production
npm run build

# Generate static site
npm run generate

# Preview production build
npm run preview
```

## Architecture Overview

This is a hybrid Nuxt.js + Python application using:

- **Frontend**: Nuxt.js 3 with Vue.js components in `src/` directory
- **Backend API**: FastAPI Python server in `api/` directory
- **Server API**: Nuxt.js server routes in `src/server/routes/backend/` (relocated from default `/api/` to avoid conflicts)

### API Routing

- `/api/*` - Proxied to FastAPI backend (port 8000 in development)
- `/backend/*` - Nuxt.js server API routes
- `/docs` - FastAPI auto-generated documentation (development only)
- `/openapi.json` - FastAPI OpenAPI schema (development only)

### Development Setup

The development server runs both services concurrently:
- Nuxt.js frontend on `http://localhost:3000`
- FastAPI backend on `http://127.0.0.1:8000`

API calls to `/api/*` from the frontend are automatically proxied to the FastAPI backend during development.

### Production Deployment

Designed for Vercel deployment where:
- Nuxt.js serves the frontend
- FastAPI runs as Python serverless functions
- All `/api/*` requests route to `api/index.py`

### Dependencies

- **Python**: FastAPI and Uvicorn (see `requirements.txt`)
- **Node.js**: Nuxt.js ecosystem with concurrently for parallel development servers