# Codebase AI

[Open Codebase AI](https://codebase-ai-1.onrender.com)

Ask a question about a public GitHub repository and open the source lines behind the answer.

![Codebase AI — The answer explains how Student Finance Manager calculates savings, alongside its JavaScript source.](docs/screenshots/codebase-ai.png)

*The answer explains how Student Finance Manager calculates savings, alongside its JavaScript source.*

## Technology stack

| Layer | Technology | Role |
| --- | --- | --- |
| Dashboard | Next.js 14, React 18, TypeScript and Tailwind CSS 3 | Build a static interface served alongside the API |
| Source viewer | Monaco Editor | Open retrieved files at the cited lines |
| API | FastAPI, Uvicorn and Pydantic | Validate requests and expose progress and query routes |
| Index | GitPython and SQLite | Read a checkout and store searchable excerpts |
| Generation | Gemini with Flash-Lite fallback, optional OpenAI | Turn selected excerpts into a response |

## How it works

Start with [the backend services](backend/app/services). The ingestion service selects files, then the parser locates Python definitions or uses simpler sections for formats such as HTML and JavaScript. The chunker keeps original line offsets when splitting long sections. The default setup does not require Tree-sitter or a downloaded embedding model.

The retrieval service selects relevant excerpts for the model. The [dashboard](frontend/app/dashboard/page.tsx) uses their paths and line numbers to open the source viewer. Read the surrounding function before relying on an answer, especially when the relevant code spans several files.

## Try it

1. Paste `https://github.com/Avinash7981/ai-project` and select **Analyze Repository**.
2. Wait until indexing completes.
3. Ask “How does the app calculate monthly expenses?” Select a source to inspect its code.

## Architecture

FastAPI clones the public repository with GitPython, filters files and splits supported code and documentation into chunks. A local SQLite index stores chunks and vectors. Retrieval combines text, symbol and vector scores. The selected excerpts and question go to Gemini by default. Next.js exports a static frontend served by FastAPI.

The standard installation uses a lightweight parser and deterministic fallback vectors. These provide limited semantic matching. Results can omit relevant files. Source links show the retrieved context and do not prove every generated claim.

## Run locally

Use Git, Python 3.11 and Node.js 20. Set `GEMINI_API_KEY` in your shell or an untracked backend environment file. Set `LLM_MODEL` to a Gemini model available to your account if needed.

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
(cd frontend && npm ci && npm run build)
PORT=8000 bash start.sh
```

Open [localhost](http://localhost:8000/). The API exposes interactive documentation at `/docs`.

| Request | Purpose |
| --- | --- |
| POST /api/repositories | Start indexing with a repository_url |
| GET /api/repositories/{id}/status | Read progress and chunk counts |
| POST /api/repositories/{id}/query | Submit a question and retrieve an answer with sources |

## Demo limits

Use small, public repositories only. Never submit credentials or confidential code. The hosted service accepts HTTPS GitHub repository links. Indexes can disappear after a redeploy. Model availability and provider quotas can affect response times and answers.

## Checks and troubleshooting

After indexing the example, ask for the title in `ai.html`. Open the citation and check that the displayed range contains the title. If the dashboard reports a missing index, return home and analyze the repository again. If indexing completes but answers fail, check the model name, server key and provider quota. Rebuild the frontend after client changes because the server serves exported files.
