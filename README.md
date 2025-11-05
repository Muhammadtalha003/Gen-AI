# AI Code Reviewer

Full-stack app with a React frontend and Node.js + Express backend that reviews code using the OpenAI API and returns structured feedback and corrected code.

Structure

- backend/ — Express server and OpenAI integration
- frontend/ — Vite + React single-page app

Quick start

1. Backend

- Copy `backend/.env.example` to `backend/.env` and set `OPENAI_API_KEY`.

```bash
cd backend
npm install
npm run start
```

2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 and use the UI. The frontend proxies `/api` to `http://localhost:4000` by default.

Notes and next steps

- The backend calls the OpenAI Chat Completions endpoint and expects JSON output. In rare cases the model may return non-JSON; the server will return the raw output to help debugging.
- Consider adding authentication and usage limits for production.
- Add tests and CI as a follow-up.
# Gen-AI
"# Gen-AI" 
