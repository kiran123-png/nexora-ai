# Hosting NEXORA AI Through GitHub

The folder **`nexora-ai-github`** is a clean, upload-ready copy of the NEXORA AI codebase with **no** `venv/`, `node_modules/`, `.env` secrets, or local `db.sqlite3` files.

---

## Step 1: Upload the Folder to GitHub

### Option A — Directly in the Browser (No Git CLI needed)
1. Go to https://github.com/new and create a repository named **`nexora-ai`**.
2. Click **"uploading an existing file"**.
3. Open `C:\Users\dell\.gemini\antigravity\scratch\nexora-ai-github` in File Explorer, select **all files and folders inside it** (including `.gitignore`, `.github`, `backend`, `frontend`, `render.yaml`, `docker-compose.yml`), and drag them into GitHub.
4. Click **Commit changes**.

### Option B — Using Git / GitHub Desktop
```powershell
cd C:\Users\dell\.gemini\antigravity\scratch\nexora-ai-github
git init
git add .
git commit -m "Initial NEXORA AI release"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/nexora-ai.git
git push -u origin main
```

---

## Step 2: Host Live from Your GitHub Repository

### Recommended: One-Click Full-Stack Hosting on Render (Backend + PostgreSQL + React Frontend)
1. Sign in to https://render.com with your GitHub account.
2. Click **New +** -> **Blueprint** -> select your **`nexora-ai`** GitHub repository (`render.yaml` is already included!).
3. Render automatically creates:
   - `nexora-db` (PostgreSQL)
   - `nexora-ai-backend` (Django + Daphne WebSockets)
   - `nexora-ai-frontend` (React static site)
4. In Render environment variables:
   - On **nexora-ai-frontend**: set `VITE_API_BASE_URL` = your `https://nexora-ai-backend.onrender.com` URL, then redeploy frontend.
   - On **nexora-ai-backend**: set `CORS_ALLOWED_ORIGINS` = your `https://nexora-ai-frontend.onrender.com` URL, and add your `OPENAI_API_KEY`, `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, etc.

### Alternative: Vercel (Frontend) + Railway/VPS (Backend)
- **Vercel**: Import the GitHub repo, set Root Directory to `frontend`, and set `VITE_API_BASE_URL` to your deployed backend URL.
- **Docker VPS**: Run `docker compose up -d --build` on any cloud VM after copying `backend/.env.example` to `backend/.env`.

---

## Step 3: Pushing Future Updates
1. Edit code in VS Code (`nexora-ai.code-workspace`) and test locally.
2. Commit and push changes to GitHub (`git add . && git commit -m "Update ..." && git push`).
3. GitHub Actions (`.github/workflows/ci.yml`) automatically runs Django tests & React build, and Render/Vercel auto-deploy the new version.
