# CareerPilot AI — Frontend

React + Vite + Tailwind frontend for the 4 MVP modules: Career Discovery,
Resume Analyzer, JD Analyzer, Interview Coach. Talks to your FastAPI backend
running on `http://localhost:8000`.

## Setup

```
npm install
npm run dev
```

Opens at `http://localhost:5173`. Keep your backend (`uvicorn app.main:app --reload`)
running at the same time — this frontend calls it directly.

## ⚠️ Before you run it: check the endpoint paths

I wired the frontend to these assumed routes, based on your router file names:

| Module            | Assumed endpoint                  |
|--------------------|------------------------------------|
| Career Discovery   | `POST /api/career/discover`        |
| Resume Analyzer    | `POST /api/resume/analyze` (multipart, field name `file`) |
| JD Analyzer        | `POST /api/jd/analyze`             |
| Interview Coach    | `POST /api/interview/questions` *(confirmed working)* |

Open `http://localhost:8000/docs` and check the actual path + request body
for each router. If any differ from the table above, open
`src/lib/api.js` and update the `ENDPOINTS` object — that's the only
place paths are defined, so one edit per mismatch fixes it everywhere.

Also check the request body field names match what each router's Pydantic
model expects (e.g. `job_description` for JD Analyzer, `education` /
`skills` / `interests` / `strengths` / `goals` for Career Discovery). If a
router expects different field names, adjust the `body: {...}` object in
the matching component under `src/components/`.

## Notes

- Streaming: each module reads the response body as a stream and renders
  chunks as they arrive, so long Gemini responses appear progressively
  instead of after a long wait.
- If you see a CORS error in the browser console, make sure your backend's
  `FRONTEND_ORIGIN` in `.env` is set to `http://localhost:5173` and that
  `main.py`'s CORS middleware actually reads that value.
