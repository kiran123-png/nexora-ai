# NEXORA AI — Unified Multi-Model AI SaaS Platform

Open `nexora-ai.code-workspace` in **Visual Studio Code** to develop, debug, and run both the Django ASGI backend and React Vite frontend.

## Quick Start (Windows / VS Code)
1. Configure API keys in `backend/.env` (copy from `backend/.env.example`).
2. Run backend migrations & seed defaults:
   ```powershell
   cd backend
   .\venv\Scripts\python.exe manage.py makemigrations
   .\venv\Scripts\python.exe manage.py migrate
   .\venv\Scripts\python.exe manage.py seed_nexora
   .\venv\Scripts\python.exe manage.py runserver 127.0.0.1:8000
   ```
3. Run frontend:
   ```powershell
   cd frontend
   npm.cmd install
   npm.cmd run dev
   ```
4. Open `http://localhost:5173` in your browser.
   - Default Admin Login: `admin` / `NexoraAdmin123!`
   - Admin Design Studio: `/admin-panel` (customize colors, fonts, hero copy, announcements, and module visibility live).
