# 🚀 Tracker (formerly HackTrack)

**Master your hackathon journey, tasks, and internships with AI-powered tracking.**

Tracker is a premium full-stack utility designed to eliminate last-minute rushes, disorganized workflows, and missed opportunities. It turns messy text into a structured, actionable dashboard in seconds.

---

## ✨ Key Features

- **🪄 Magic Paste (AI Mode)**: Powered by **Groq Llama 3.3-70B**. Paste raw text from hackathon sites or internship listings, and watch as it automatically extracts details.
- **📊 Smart List View**: A modern, high-density dashboard. See your countdowns and status at a glance.
- **🔄 Status Lifecycle**: Track your progress from application to final result.
- **✅ Submission Checklist**: Built-in tracking for deliverables.
- **🛠️ Manual Flex**: Full support for manual entry and direct editing.
- **🚀 Task & Internship Trackers**: (Coming Soon) Dedicated modules for managing general tasks and internship applications.

---

## 🛠️ Tech Stack

- **Frontend**: React (Vite) + Vanilla CSS (Neon Midnight Theme)
- **Backend**: FastAPI (Python)
- **Database**: SQLite (Local) / PostgreSQL (Production)
- **AI Engine**: Groq API (Llama-3.3-70b-versatile)

---

## 🚀 Getting Started

### 1. Prerequisites
- Python 3.9+
- Node.js & npm
- Groq API Key

### 2. Backend Setup
```bash
cd backend
pip install -r requirements.txt
```
Create a `.env` file in the `backend/` directory:
```env
DATABASE_URL=sqlite:///./hacktrack.db
GROQ_API_KEY=your_key_here
```
Run the server:
```bash
uvicorn main:app --reload
```

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

---

## 🛡️ License
Distributed under the MIT License. See `LICENSE` for more information.

---
**Created with ❤️ by Riyaz & Team**
