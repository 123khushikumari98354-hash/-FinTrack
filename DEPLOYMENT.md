# Deployment Guide

Backend on **Render**, frontend on **Vercel**, database on **MongoDB Atlas** (all have free tiers).

## 1. Push the project to GitHub

```powershell
git init
git add .
git commit -m "Initial commit: FinTrack"
git branch -M main
git remote add origin https://github.com/<your-username>/fintrack.git
git push -u origin main
```

Before pushing, run `git status` and confirm `server/.env` is **not** listed.

## 2. Deploy the backend to Render

1. Sign in at https://render.com with GitHub and choose *New* -> *Web Service* -> select your repository.
2. Settings:
   - **Root Directory:** `server`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Health Check Path:** `/api/health`
   - (Or use *Blueprint* and let Render read `render.yaml`.)
3. Add environment variables:

| Key | Value |
|-----|-------|
| NODE_ENV | production |
| MONGO_URI | your Atlas connection string |
| JWT_SECRET | a long random string (different from your local one) |
| JWT_EXPIRES_IN | 7d |
| CLIENT_URL | your Vercel URL, for example `https://fintrack.vercel.app` (add after step 3) |

4. Deploy. Your API URL will look like `https://fintrack-api.onrender.com`. Open `/api/health` to check it.
5. In Atlas, *Network Access* must allow `0.0.0.0/0`, because Render's IP addresses change.

Free Render services sleep after inactivity, so the first request can take about 30 to 60 seconds.

## 3. Deploy the frontend to Vercel

1. Sign in at https://vercel.com with GitHub and *Add New Project* -> select the repository.
2. Settings:
   - **Root Directory:** `client`
   - **Framework Preset:** Vite (build command `npm run build`, output `dist`)
3. Environment variable:

| Key | Value |
|-----|-------|
| VITE_API_URL | `https://<your-render-service>.onrender.com/api` |

4. Deploy. `client/vercel.json` already makes page refreshes on routes such as `/dashboard` work.

## 4. Connect the two

Go back to Render and set `CLIENT_URL` to your exact Vercel URL (no trailing slash). You can list several URLs separated by commas, for example `https://fintrack.vercel.app,http://localhost:5173`. Redeploy the backend after changing it.

## Checklist

- [ ] `https://<render-url>/api/health` returns `status: ok` and `database: connected`
- [ ] Registering and logging in works on the Vercel site
- [ ] No CORS errors in the browser console (if you see one, `CLIENT_URL` does not match your Vercel URL)
- [ ] `.env` files are not in GitHub
