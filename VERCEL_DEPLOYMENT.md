# Vercel Deployment Guide

This guide explains how to deploy the FINBLACKBOX AI frontend to Vercel while keeping the backend on a separate platform (Railway, Render, Fly.io, or your own server).

## Prerequisites

1. **Backend must be deployed first** to a publicly accessible URL (e.g., Railway, Render, Fly.io)
2. Vercel account (free tier works)
3. Backend API URL with HTTPS enabled

## Step 1: Deploy Backend

Deploy the backend to any platform that supports Docker or Python:

### Option A: Railway
```bash
# Install Railway CLI
npm i -g @railway/cli

# Login and initialize
railway login
railway init

# Set environment variables
railway variables set ENVIRONMENT=production
railway variables set DATABASE_URL=<your-postgres-url>
railway variables set JWT_SECRET_KEY=<generate-secure-key>
railway variables set GEMINI_API_KEY=<your-gemini-key>
railway variables set USE_SQLITE_FALLBACK=false

# Deploy
railway up
```

### Option B: Render
1. Create new Web Service from GitHub repo
2. Set root directory to `backend`
3. Build command: `pip install -r requirements.txt`
4. Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
5. Add environment variables in Render dashboard

### Option C: Fly.io
```bash
# Install flyctl
curl -L https://fly.io/install.sh | sh

# Launch app
cd backend
fly launch

# Set secrets
fly secrets set JWT_SECRET_KEY=<generate-secure-key>
fly secrets set GEMINI_API_KEY=<your-gemini-key>
fly secrets set ENVIRONMENT=production

# Deploy
fly deploy
```

**Important:** Note your backend URL (e.g., `https://your-app.railway.app`)

## Step 2: Update Backend CORS

Add your Vercel domain to CORS_ORIGINS:

```env
CORS_ORIGINS=https://your-app.vercel.app,https://your-app-*.vercel.app
```

The wildcard pattern `your-app-*.vercel.app` allows Vercel preview deployments.

## Step 3: Deploy Frontend to Vercel

### Via Vercel Dashboard (Recommended)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import your GitHub repository
3. Set **Root Directory** to `frontend`
4. Add environment variables:
   - `VITE_API_URL` = `https://your-backend.railway.app/api`
   - `VITE_WS_URL` = `wss://your-backend.railway.app` (optional, for live stream)
5. Click **Deploy**

### Via Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Login
vercel login

# Navigate to frontend
cd frontend

# Set environment variables
vercel env add VITE_API_URL production
# Enter: https://your-backend.railway.app/api

vercel env add VITE_WS_URL production
# Enter: wss://your-backend.railway.app

# Deploy
vercel --prod
```

## Step 4: Generate Secure JWT Secret

**Critical:** Replace the default JWT secret on your backend:

```bash
# Generate a secure 64-character secret
python -c "import secrets; print(secrets.token_urlsafe(64))"

# Set it on your backend platform
railway variables set JWT_SECRET_KEY=<generated-secret>
# or
fly secrets set JWT_SECRET_KEY=<generated-secret>
# or add via Render dashboard
```

## Step 5: Verify Deployment

1. Visit your Vercel URL: `https://your-app.vercel.app`
2. Try logging in (use seeded credentials or register)
3. Check browser console for CORS errors
4. Test API calls in Network tab

## Troubleshooting

### CORS Errors

If you see CORS errors in the browser console:

1. Check that your Vercel domain is in `CORS_ORIGINS` on the backend
2. Restart your backend service after changing CORS settings
3. Clear browser cache

### API 404 Errors

If API calls return 404:

1. Verify `VITE_API_URL` ends with `/api` (e.g., `https://backend.railway.app/api`)
2. Check backend is running and accessible
3. Test backend directly: `curl https://your-backend.railway.app/api/health`

### WebSocket Not Working

Vercel doesn't support WebSocket connections. Options:

1. Deploy backend with WebSocket support (Railway, Render, Fly.io)
2. Set `VITE_WS_URL` to your backend's WebSocket URL
3. Or disable live stream feature for Vercel deployments

### Authentication Issues

If login doesn't work:

1. Verify `JWT_SECRET_KEY` is set on backend (not the default value)
2. Check backend logs for authentication errors
3. Ensure HTTPS is enabled on backend

## Environment Variables Reference

### Frontend (Vercel)

| Variable | Required | Example |
|---|---|---|
| `VITE_API_URL` | Yes | `https://backend.railway.app/api` |
| `VITE_WS_URL` | Optional | `wss://backend.railway.app` |

### Backend (Railway/Render/Fly.io)

| Variable | Required | Example |
|---|---|---|
| `ENVIRONMENT` | Yes | `production` |
| `DATABASE_URL` | Yes | `postgresql+psycopg2://user:pass@host:5432/db` |
| `JWT_SECRET_KEY` | Yes | `<64-char-random-string>` |
| `GEMINI_API_KEY` | Yes | `AIza...` |
| `CORS_ORIGINS` | Yes | `https://your-app.vercel.app` |
| `USE_SQLITE_FALLBACK` | No | `false` |

## Cost Estimate

- **Vercel:** Free (Hobby plan) or $20/month (Pro)
- **Railway:** ~$5-10/month (backend + Postgres)
- **Render:** Free tier available, or $7/month (Web Service) + $7/month (Postgres)
- **Fly.io:** Free tier available, or ~$5-10/month

## Alternative: Keep Docker Deployment

If you prefer not to use Vercel, you can deploy the entire stack via Docker Compose on a VPS:

1. Rent a VPS (DigitalOcean, Linode, AWS Lightsail): $5-10/month
2. Install Docker and Docker Compose
3. Clone repo, create `.env`, run `docker compose up -d`
4. Point domain to VPS IP
5. Set up SSL with Let's Encrypt/Certbot

This keeps everything together but requires more DevOps work.
