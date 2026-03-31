# Deployment Guide — Render (Backend) + Vercel (Frontend)

## Overview

| Service | Platform | URL pattern |
|---------|----------|-------------|
| FastAPI backend | Render (Web Service) | `https://cliniccare-api.onrender.com` |
| Next.js frontend | Vercel | `https://cliniccare.vercel.app` |

All external services (MongoDB Atlas, ChromaDB Cloud, Supabase, Redis Upstash) are already cloud-hosted — no additional setup needed for those.

---

## Part 1 — Deploy Backend to Render

### Step 1 — Push code to GitHub
Make sure your latest code is pushed:
```bash
git add .
git commit -m "deploy: render + vercel ready"
git push origin master
```

### Step 2 — Create Web Service on Render
1. Go to [render.com](https://render.com) → **New** → **Web Service**
2. Connect your GitHub account → select your repo
3. Set these fields:

| Field | Value |
|-------|-------|
| **Name** | `cliniccare-api` (or any name) |
| **Region** | Singapore (closest to India) |
| **Branch** | `master` |
| **Root Directory** | *(leave blank — repo root)* |
| **Runtime** | `Python 3` |
| **Build Command** | `pip install -r requirements.txt` |
| **Start Command** | `uvicorn backend.main:app --host 0.0.0.0 --port $PORT` |
| **Instance Type** | Free (or Starter for always-on) |

### Step 3 — Add Environment Variables
In Render → your service → **Environment** → add each key:

```
MONGODB_URL               = mongodb+srv://...  (from .env)
MONGODB_DB_NAME           = cliniccare
SECRET_KEY                = (your value from .env)
WEBHOOK_SECRET            = (your value from .env)

CHROMA_HOST               = api.trychroma.com
CHROMA_API_KEY            = ck-...
CHROMA_TENANT             = 049044e7-...
CHROMA_DATABASE           = ClinicCare
CHROMA_COLLECTION         = clinic_visits

COHERE_API_KEY            = 0TiTIqZFcrX...
OPENAI_API_KEY            = euri-...
OPENAI_BASE_URL           = https://api.euron.one/api/v1/euri
OPENAI_CHAT_MODEL         = gpt-4o-mini
OPENAI_FAST_MODEL         = gpt-4o-mini
OPENAI_EMBEDDING_MODEL    = text-embedding-3-small
OPENAI_EMBEDDING_DIMENSIONS = 1536
OPENAI_MAX_TOKENS         = 1000

SUPABASE_DB_URL           = postgresql://postgres...
REDIS_URL                 = rediss://default:...

SMTP_USERNAME             = rasal.gg2308@gmail.com
SMTP_FROM_EMAIL           = rasal.gg2308@gmail.com
SMTP_PASSWORD             = keib axgj eovg nplj
SMTP_FROM_NAME            = ClinicCare

APP_ENV                   = production
DEBUG                     = false
CORS_ORIGINS              = https://cliniccare.vercel.app,http://localhost:3000
```

> **Note**: `CORS_ORIGINS` must include your Vercel URL. You can update it after Vercel deploy.

### Step 4 — Deploy
Click **Deploy** (or it auto-deploys on push).

First deploy takes ~3-5 min (installing dependencies). Watch the logs tab.

### Step 5 — Verify backend is live
```
GET https://cliniccare-api.onrender.com/health
```
Should return:
```json
{"status": "healthy", "version": "3.0.0"}
```

### Common Render errors

| Error | Fix |
|-------|-----|
| `ModuleNotFoundError: No module named 'backend'` | Start command must be `uvicorn backend.main:app ...` not `python main.py` |
| `TLSV1_ALERT_INTERNAL_ERROR` (MongoDB) | Already fixed — `tlsAllowInvalidCertificates=True` is in connection.py |
| `ImportError: email-validator not installed` | Already fixed — `pydantic[email]` is in requirements.txt |
| Cold start timeout (free tier) | Free tier sleeps after 15min inactivity. First request takes ~30s. Upgrade to Starter ($7/mo) for always-on. |
| Build OOM (memory) | `sentence-transformers` removed — now using Cohere API, build should be fine |

---

## Part 2 — Deploy Frontend to Vercel

### Step 1 — Create project on Vercel
1. Go to [vercel.com](https://vercel.com) → **New Project**
2. Import your GitHub repo
3. Set these fields:

| Field | Value |
|-------|-------|
| **Framework Preset** | `Next.js` (auto-detected) |
| **Root Directory** | `frontend` |
| **Build Command** | `npm run build` (default) |
| **Output Directory** | `.next` (default) |
| **Install Command** | `npm install` (default) |

### Step 2 — Add Environment Variables
In Vercel → your project → **Settings** → **Environment Variables**:

```
NEXT_PUBLIC_API_URL = https://cliniccare-api.onrender.com
```

> This is the only frontend env var needed. It points the frontend to your Render backend.

### Step 3 — Deploy
Click **Deploy**. Vercel builds Next.js and gives you a URL like `https://cliniccare-xyz.vercel.app`.

### Step 4 — Update CORS on Render
Go back to Render → your backend → **Environment** → update:
```
CORS_ORIGINS = https://cliniccare-xyz.vercel.app,http://localhost:3000
```
Then **Save** — Render will redeploy automatically.

### Step 5 — Verify frontend
Open your Vercel URL → login with:
- `admin@cliniccare.in` / `Admin@123`
- `dr.anika.sharma@cliniccare.in` / `Doctor@123`

---

## Part 3 — Custom Domain (Optional)

### Vercel custom domain
Vercel dashboard → your project → **Domains** → add `cliniccare.yourdomain.com`
Add the CNAME record to your DNS provider as shown.

### Render custom domain
Render dashboard → your service → **Custom Domains** → add `api.cliniccare.yourdomain.com`
Then update `NEXT_PUBLIC_API_URL` on Vercel to point to it.

---

## Part 4 — Auto-deploy on git push

Both platforms auto-deploy when you push to `master` by default.

| Push to | Triggers |
|---------|----------|
| `master` | Render backend redeploy + Vercel frontend redeploy |
| Feature branch | No deploy (safe to push WIP) |

To disable auto-deploy: Render → Settings → **Auto-Deploy** → Off.

---

## Environment Variables Quick Reference

### Render (backend) — full list
| Key | Source |
|-----|--------|
| `MONGODB_URL` | MongoDB Atlas → Connect → Drivers |
| `SECRET_KEY` | Any random 64-char hex string |
| `CHROMA_API_KEY` | ChromaDB Cloud dashboard |
| `CHROMA_TENANT` | ChromaDB Cloud dashboard |
| `COHERE_API_KEY` | dashboard.cohere.com/api-keys |
| `OPENAI_API_KEY` | EURI dashboard or platform.openai.com |
| `SUPABASE_DB_URL` | Supabase → Settings → Database → Connection string (Transaction) |
| `REDIS_URL` | Upstash → your Redis → Connect details |
| `SMTP_PASSWORD` | Gmail → Google Account → App Passwords |

### Vercel (frontend) — full list
| Key | Value |
|-----|-------|
| `NEXT_PUBLIC_API_URL` | `https://your-render-service.onrender.com` |
