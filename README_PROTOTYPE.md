# 30-Day Prototype Plan (Demo-Ready)

Goal: Ship a demoable prototype in 30 days that proves our unique value (Live Class Co-Pilot + Adaptive Engagement Engine + narrative gamification) and is credible to teachers/VCs.

## Must-Have Demo Scope
- Live Class Co-Pilot: Real-time pulse check + “explain another way” overlay.
- Adaptive Path (AEE v0): Per-learner next-step selection using signals + bandit heuristic.
- Tutor Chat: Socratic mode with RAG from a small curated corpus.
- Gamification: Quests/points/leaderboard, teacher-configurable.
- Creation: Lesson/quiz generator with standards field; save + remix.
- Safety: Guardrail prompt, provenance tag on AI outputs.
- Analytics: Simple dashboard (engagement + risk flags).
- LMS export: Google Classroom/Canvas export (even if manual CSV) for credibility.

## Tech Baseline (no surprises)
- Frontend: Next.js 14 + TS + Tailwind + shadcn/ui, Socket.io client.
- Backend: FastAPI + Postgres (Supabase), Redis (or Upstash) for cache, Socket.io server (Node).
- AI: Claude 3.5 Haiku/Sonnet via API, OpenAI embeddings, semantic cache; no fine-tune in month unless trivial 8B run is feasible in Week 4.
- Infra: Vercel (frontend), Railway/Render (backend), Supabase (DB/auth/storage), Pinecone free tier or pgvector for RAG.

## Daily Plan (4 weeks)
**Week 1 — Foundations & Co-Pilot Skeleton**
- Day 1: Repo hygiene, env templates, CI lint/test, Vercel/Render projects, Supabase project, keys.
- Day 2: FastAPI skeleton (auth, health, rate-limit), Redis cache wiring, Claude client wrapper, model router (Haiku default, Sonnet override).
- Day 3: Next.js shell (layout, auth gates), design tokens, shadcn install; stub dashboard + nav.
- Day 4: Lesson/quiz generator API + UI; save to Supabase; semantic cache for identical prompts.
- Day 5: RAG v0 (chunk 1-2 OpenStax chapters), embeddings + pgvector/Pinecone; retrieval endpoint; tutor API uses RAG.
- Day 6: Socket.io server + client; live pulse check (Yes/No/IDK) pipeline; store events.
- Day 7: QA & harden: CORS, error states, loading skeletons; deploy both stacks; smoke tests.

**Week 2 — Adaptive Engine & Gamification**
- Day 8: Knowledge graph stub (JSON) for 1 subject; map to chunk metadata; add prerequisite tags.
- Day 9: AEE v0: contextual bandit heuristic scoring (mastery_gain + engagement + novelty - load); wire into next-step endpoint.
- Day 10: Tutor UI polish (Socratic prompt, guardrail), provenance labels on AI responses.
- Day 11: Gamification API (points, quests, badges), leaderboard query; UI widgets.
- Day 12: Teacher Creation Studio v0: remix/save versions; standards field; export (PDF/CSV).
- Day 13: Live Class Co-Pilot overlay: “explain another way” button inserts AI response; pulse results panel.
- Day 14: QA + usability pass; latency trimming (cache, batching); deploy and test flows end-to-end.

**Week 3 — Insights, Safety, LMS Credibility**
- Day 15: Analytics API: session counts, quiz accuracy, pulse responses; simple dashboard cards.
- Day 16: Risk flags: engagement drop heuristic, misconception tags from tutor turns; surface in dashboard.
- Day 17: Safety pass: LlamaGuard/policy prompt wrapper; flagged content queue table.
- Day 18: LMS export: Google Classroom/Canvas CSV export; LTI placeholder link + doc describing integration.
- Day 19: Mobile-friendly polish; offline-friendly read mode; accessibility quick wins (aria labels, focus states).
- Day 20: Demo data seeding: sample classes, students, lessons, quests; fixture script.
- Day 21: QA + perf sweep; draft release notes; capture logs for demo stability.

**Week 4 — Demo Polish & Narrative**
- Day 22: Generative Labs v0: one science interactive (text + diagram explanation) using vision model; code sandbox for math/CS examples.
- Day 23: Story-based quest templates (3-5 steps), boss battle screen; teacher config form.
- Day 24: AEE tuning: adjust weights, add diversity constraint; A/B flag in config.
- Day 25: Demo script + clickpath; prepare screencast; collect metrics snapshot (latency, cache hit).
- Day 26: Pitch collateral: 1-pager (problem, solution, moat), system diagram, cost summary.
- Day 27: Dry-run with friendly teachers/advisors; note objections; patch critical UX gaps.
- Day 28: Bug bash; freeze dependencies; add uptime/health page; backup plan if RAG down (fallback prompt).
- Day 29: Final perf pass; pre-render key pages; ensure env vars locked; create demo accounts.
- Day 30: Record final demo video; rehearse live demo; ship “Demo” tag; prepare FAQ for VCs.

## Success Criteria (for demo)
- p95 latency < 1.5s for gen calls; live pulse < 300ms round-trip.
- RAG improves answer quality vs. no-RAG in a quick side-by-side.
- AEE shows different next steps for two mock students (visible difference).
- Co-Pilot overlay works live; pulse results update in real-time.
- Gamification screen functional with quests/points/leaderboard.
- Safety: flagged example flows into queue; provenance label visible.
- Export shows how to land content into Classroom/Canvas (CSV/steps).

## Guardrails & De-risking
- Cache aggressively; fall back to Haiku if Sonnet slow; have offline stub for RAG.
- Human override everywhere (teacher can pin/veto recommendations).
- Log every AI call and decision for post-demo debugging; keep a reset script for data.

## Nice-to-Haves (only if time remains)
- Simple fine-tune of an 8B model on math Q&A (small LoRA) to showcase future path.
- Voice in/out (Whisper + TTS) for accessibility.
- Basic Canvas LTI launch URL (static) to show intent.
