# College FAQ Helper

Students ask a question. The app answers only from an approved college FAQ,
shows which section it used, and says "I do not know" for anything else.

Live app: https://college-faq-helper.onrender.com
*(A free server sleeps when unused. The first visit can take about a minute.)*

## How it works
Browser -> Flask server -> find FAQ section -> AI writes a short answer
from that section only. If the AI is unavailable, the FAQ text is shown.

## Features
- Answers with a source heading
- Safe "I do not know" reply
- Works even when the AI is unavailable
- Input limits and an AI call limit (10 calls/minute)
- JSON API at `/api/ask` and a health check at `/health`
- Privacy-safe logging (logs mode, source, and length — never question text)
- 19 automated tests run automatically on every push via GitHub Actions

## Run it on your computer
```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
Open `http://127.0.0.1:5000`.
To use AI answers, copy `.env.example` to `.env` and add your own key
(Gemini, or another OpenAI-compatible AI API).

## Test it
```powershell
python -m pytest -q
```

## How it was built
We followed AI-DLC: Inception, Construction, Operations. See the `docs/` folder.
AI use is recorded in `docs/ai-use.md`.
Tools used: Google Antigravity, VS Code, Python, Flask, Gemini API, pytest, GitHub Actions, Render.

## Limits
- Word matching can pick the wrong section for unusual wording.
- AI answers can be wrong. Important details must be checked.
- The call limit is shared by all visitors.

## My part
Built the College FAQ Helper end-to-end as a guided project: set up Python/Flask,
wrote keyword-based FAQ search, integrated the Gemini API with prompt fences and
fallback handling, added rate limiting and privacy-safe logging, verified 19
automated pytest tests in GitHub Actions, and deployed live on Render.
