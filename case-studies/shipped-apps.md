# Shipped apps

[← Back](../README.md)

Six full-stack AI apps I built and deployed in 2026, each with a React frontend on Vercel and a FastAPI backend on Render.

| App | What it does | Key tech | Live |
| --- | --- | --- | --- |
| **Lexio** | Ask questions about any PDF and get answers with page citations | RAG, embeddings, cosine similarity, FastAPI | [lexio-eta.vercel.app](https://lexio-eta.vercel.app) |
| **AgentBase** | AI lead qualification with five industry agents (real estate, clinic, barbershop, law firm, auto) and HOT/WARM/COLD scoring | LLM agents, lead dashboard | [agentbase-cyan.vercel.app](https://agentbase-cyan.vercel.app) |
| **HookLab Studio** | Scores ad creatives on hook strength, retention, CTA and pacing, and writes rewrites | Vision AI, Whisper for video audio | [hooklab-alpha.vercel.app](https://hooklab-alpha.vercel.app) |
| **Briefly** | Summarizes text, audio and YouTube links into TL;DR, key points and action items | Whisper, transcript API | [briefly-neon-two.vercel.app](https://briefly-neon-two.vercel.app) |
| **CodeAtlas** | GitHub repo intelligence: file tree, architecture analysis, stack detection and AI Q&A over the code | FastAPI, LLM API | [codeatlas-ten.vercel.app](https://codeatlas-ten.vercel.app) |
| **GymLog** | AI gym coach with progress tracking and plateau detection | PWA, LLM API | [gymlog-orcin-psi.vercel.app](https://gymlog-orcin-psi.vercel.app) |

Also built: a WhatsApp AI trainer (Python, FastAPI, Supabase, Twilio, APScheduler) with an automatic progression engine and four coaching personalities.

## Lessons from shipping these

- **Deploys:** pinned Python 3.11 and Pydantic 1.10.13 in `render.yaml` to stop build failures across all backends
- **Security:** after a secret-scanning alert, I revoked and rotated the keys, scrubbed `.env` files from git history, and verified all nine repos were clean before making them public
- **PDF parsing:** replaced PyMuPDF with pypdf when it failed to build on the host
