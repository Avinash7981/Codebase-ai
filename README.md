# Codebase AI

[Open Codebase AI](https://codebase-ai-1.onrender.com)

Explore a public GitHub repository by asking questions about its source. The dashboard pairs answers with retrieved file excerpts so you can check the evidence yourself.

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
