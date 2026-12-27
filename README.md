# ✨ ECHO AI

### Your Personal AI Assistant

ECHO AI is a modern, intelligent AI chatbot powered by Groq LLMs. Built with React, FastAPI, and Python, it provides a clean conversational experience with secure authentication, chat history, and document understanding.

Designed with a minimal and elegant dark interface, ECHO AI aims to make AI conversations simple, fast, and accessible.

---

## 🚀 Features

- **AI-Powered Conversations** – Chat with an AI assistant powered by Groq.
- **User Authentication** – Secure email and password registration and login.
- **Chat History** – Access your previous conversations.
- **New Chat** – Start fresh conversations anytime.
- **Rename & Delete Chats** – Organize your conversations.
- **Document Upload** – Upload PDF, DOCX, and TXT files.
- **Document Understanding** – Ask questions about uploaded documents.
- **Markdown Support** – Read formatted AI responses.
- **Responsive Interface** – Modern interface for desktop and mobile.
- **Cloud Deployment** – Deployment configuration for Render.

---

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- JavaScript
- CSS
- Framer Motion
- Lucide React
- React Markdown

### Backend
- Python
- FastAPI
- Uvicorn
- SQLAlchemy
- Groq API
- JWT Authentication

### Database
- SQLite (local development)
- PostgreSQL (deployment)

### Document Processing
- PyMuPDF
- python-docx

### Deployment
- Render
- GitHub

---

## 📁 Project Structure

```text
ECHO-AI/
│
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   └── main.py
│   │
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── style.css
│   │
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── render.yaml
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:

- Python 3.12
- Node.js 20 or newer
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/ECHO-AI.git
```

Navigate into the project:

```bash
cd ECHO-AI
```

### 2. Backend Setup

Create a Python virtual environment:

**Windows:**

```cmd
py -3.12 -m venv venv
```

Activate it:

```cmd
venv\Scripts\activate
```

Install dependencies:

```cmd
pip install -r backend/requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the `backend` directory.

Copy the contents from `backend/.env.example` and configure:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
SECRET_KEY=your_long_random_secret
DATABASE_URL=sqlite:///./echo.db
CORS_ORIGINS=*
TOKEN_HOURS=72
```

Get your Groq API key:

https://console.groq.com/keys

**Important:** Never upload your actual API key or `.env` file to GitHub.

### 4. Start the Backend

From the project root:

```cmd
uvicorn backend.app.main:app --reload --port 8000
```

Backend URL:

http://127.0.0.1:8000

API Documentation:

http://127.0.0.1:8000/docs

Health Check:

http://127.0.0.1:8000/api/health

### 5. Frontend Setup

Open another terminal:

```cmd
cd frontend
```

Install frontend dependencies:

```cmd
npm install
```

Start the development server:

```cmd
npm run dev
```

Frontend URL:

http://localhost:5173

---

## 🌐 Deployment on Render

ECHO AI includes a `render.yaml` configuration for deployment using Render Blueprint.

### Deployment Steps

1. Push the project to GitHub.
2. Create a Render account.
3. Connect your GitHub repository.
4. Select **New → Blueprint**.
5. Select your ECHO-AI repository.
6. Render reads the `render.yaml` configuration.
7. Add your `GROQ_API_KEY` in environment variables.
8. Deploy the application.

The deployment configuration creates a web service and a PostgreSQL database.

Render Dashboard:

https://dashboard.render.com/

---

## 🔐 Security

- API keys are stored in backend environment variables.
- Passwords are hashed before storage.
- Authentication uses JWT tokens.
- User conversations are associated with their accounts.
- Environment files and sensitive credentials should never be committed.

For production use, configure a strong secret key, HTTPS, rate limiting, email verification, and database backups.

---

## 🔮 Future Improvements

- Voice-based conversations
- AI-powered web search
- Image understanding
- Conversation export
- Custom AI personalities
- More document formats
- Improved memory and context management

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a Pull Request.

---

## 📄 License

This project is currently available for personal and educational development.

A formal open-source license can be added when the project is ready for public distribution.

---

## 💜 Acknowledgements

- [Groq](https://groq.com/) – AI inference
- [FastAPI](https://fastapi.tiangolo.com/) – Backend framework
- [React](https://react.dev/) – Frontend library
- [Render](https://render.com/) – Cloud deployment

---

**Built with ❤️ as ECHO AI — Your Personal AI Assistant.**
