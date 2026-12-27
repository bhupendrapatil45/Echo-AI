# ECHO AI

A minimal dark personal AI chat app powered by Groq.

## What is included
- Email/password registration and login
- Private conversations per account
- Create, rename and delete chats
- Groq chat completion
- PDF, DOCX and TXT upload (up to 8 MB); extracted text is sent as context
- Markdown rendering
- Responsive dark UI
- Render deployment blueprint

## Run locally (Windows)

### 1. Requirements
Install Python 3.12 and Node.js 20+.

### 2. Backend
Open CMD in the project folder:

```bat
cd backend
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Edit `backend/.env` and add your Groq API key. Keep it private.

Start the API:
```bat
uvicorn app.main:app --reload --port 8000
```

### 3. Frontend
Open a second CMD:
```bat
cd frontend
npm install
npm run dev
```
Open http://localhost:5173

The Vite dev server needs a proxy to the backend. Create `frontend/vite.config.js` with:
```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    proxy: { '/api': 'http://127.0.0.1:8000' }
  }
})
```

## Deploy to Render
1. Push this project to a new GitHub repository.
2. In Render, choose **New > Blueprint** and connect the repository.
3. Render reads `render.yaml` and creates the web service and PostgreSQL database.
4. In the service Environment settings, set `GROQ_API_KEY` to your key.
5. Deploy. The frontend and backend are served from the same web service.

Render may change its free database availability, retention, and pricing. Check the current plan before relying on free persistent storage. Free web services can spin down after inactivity.

## Important
- Never commit `.env` or paste your Groq key into frontend code.
- The included MVP extracts text from PDF/DOCX/TXT in memory; it does not permanently store uploaded original files.
- Use HTTPS in production (Render provides it).
- Before inviting public users, add email verification, rate limiting, password reset, abuse controls, and database migrations/backups.
- Change `SECRET_KEY` to a long random value in production.
