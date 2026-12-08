# SiteIQ — AI Intelligence Platform for Data Centre EPC Projects

A hackathon prototype for exploring EPC project information through one interface. The project combines a React/Vite frontend, a FastAPI backend, and a Python AI core for document-grounded Q&A, specification checks, and schedule-risk analysis. The interface also includes supply-chain and commissioning views with sample data.

> Team project by **Mustafa Bhagat** and **Taher Madraswala** for the ET AI Hackathon 2026. This cleaned snapshot is based on the [shared project repository](https://github.com/tahermadraswala/AI-Intelligence-Platform-for-Data-Centre-EPC-Project).

## Project structure

- `frontend/` — React 19, Vite, React Router, Tailwind CSS, and Lucide icons
- `aibackend/backend/` — FastAPI routes, services, schemas, and SQLite integration
- `aibackend/ai_core/` — document retrieval and AI agent code
- `aibackend/data/` — mock schedule and document inputs
- `.env.example` — safe environment-variable template

## Requirements

- Node.js and npm
- Python 3.10 or later
- A Groq API key for live AI-agent calls

## Run locally

1. Copy the safe template to `.env` and add your own key:

   ```powershell
   Copy-Item .env.example .env
   ```

   On macOS or Linux, use `cp .env.example .env`.

   Keep `.env` private; it is ignored by Git.

2. Install and start the backend from the project root:

   ```bash
   python -m venv .venv
   # Activate the virtual environment, then:
   pip install -r aibackend/backend/requirements.txt
   pip install -r aibackend/ai_core/requirements.txt
   cd aibackend/backend
   uvicorn app.main:app --reload --port 8000
   ```

   API documentation: <http://localhost:8000/docs>

3. In a second terminal, start the frontend:

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

   The Vite development server proxies `/api` requests to the backend on port 8000.

4. Create a production frontend build when needed:

   ```bash
   npm run build
   ```

## Notes

- The backend stores its SQLite database and uploaded files locally at runtime; generated state is excluded from this package.
- The Chroma vector store is also generated locally. Add source documents and ingest them before using document retrieval.
- The frontend includes sample data and can display its views without a deployed backend; live API and AI features require the backend and `GROQ_API_KEY`.
- This project does not include a license. Ask the contributors before reusing or redistributing it.

## Credits

Built by **Mustafa Bhagat** and **Taher Madraswala** for the **ET AI Hackathon 2026**.


