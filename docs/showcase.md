# Interview Showcase — College FAQ Helper

Live app: https://college-faq-helper.onrender.com
Repository: https://github.com/Shivasooryan-777/College-FAQ-Helper

## 5-Minute Story Script

| Time | Show | Say |
|------|------|-----|
| 0:00 | `docs/intent.md` | "Students kept walking to the office for the same simple questions. I set measurable goals: under 10 seconds to answer, at least 8/10 test questions matching the right section, and never inventing a rule." |
| 0:30 | Live app (`college-faq-helper.onrender.com`) | Ask one known question (*"When does the library open?"*), one unknown (*"Who won the cricket match?"*), and one empty submit to show validation. |
| 1:50 | `docs/design.md` | "I use a simple retrieval-first flow: validate input, find the best matching FAQ section, then send only that section to the AI with strict rules and `<faq>`/`<question>` fences." |
| 3:20 | `tests/` & GitHub Actions | "19 automated `pytest` tests mock the AI so tests are fast, free, and repeatable. Every push runs them in GitHub Actions." |
| 4:10 | `README.md` limits | "Word matching misses unusual phrasing. Next, I would add embedding/vector search and better per-user rate limiting." |

## Design Choices & Trade-Offs

| Choice | What you gained | What you gave up |
|--------|-----------------|------------------|
| Word matching | Simple, readable, zero extra cost | Misses different wording or synonyms |
| No database | No stored personal data, minimal setup | No chat history or admin edit screen |
| Fallback to FAQ text | Works even when the AI is down or unkeyed | Longer, plainer answers |
| One shared call limit (10/min) | Protects free API quota | One heavy user can hit the limit for all |
| Free hosting (Render) | Zero cost, auto-deploy from GitHub | Sleeps after idle (~1 min cold start) |

## One-Sentence File Guide

- `app.py` — Flask routes (`/`, `/api/ask`, `/health`), request size limit, and privacy-safe logging.
- `service.py` — Core decision logic: validation, search, rate limit, AI call, `"UNKNOWN"` handling, and FAQ fallback.
- `faq.py` — Loads `data/faq.md` and scores sections by matching words (headings count double).
- `ai.py` — Calls Gemini (or any OpenAI-compatible API) with system rules, `<faq>`/`<question>` fences, and a 20s timeout.
- `limiter.py` — Sliding-window rate limiter allowing 10 AI calls per 60 seconds.
- `try_api.py` — Quick smoke-test script for local or live `/api/ask`.
- `tests/test_faq.py` & `tests/test_app.py` — 19 automated tests with monkeypatched AI calls.
- `.github/workflows/tests.yml` — Runs `pytest` automatically on every push and pull request.
