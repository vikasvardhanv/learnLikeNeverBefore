# Competitive Feature Map & Signature Algorithms

This document summarizes how our platform will outpace TeachBetter.ai and other 2025 top tools (Spotlightr list, ClassPoint, Moodle, Canvas, 360Learning) and where bespoke model training will amplify differentiation.

## Headline Differentiators (vs. market)
- **Live Class Co-Pilot:** Real-time pulse checks, adaptive hints, and slide/whiteboard overlays during instruction—missing in most lesson-generation tools.
- **Adaptive Mastery Graph:** Knowledge graph + Item Response Theory (IRT) drives per-learner difficulty, regrouping, and auto-remediation in minutes, not weeks.
- **Narrative Gamification Suite:** Quests, guilds, boss battles, and skill trees (not just badges); teacher-configurable campaigns aligned to standards.
- **Generative Labs & Multimodal AI:** Virtual science/math labs, diagram/handwriting understanding, code execution sandboxes, and AR hooks.
- **Teacher Creation Studio:** One-click standards-aligned units, remixable templates, versioning, and exports to Canvas/Moodle/Google Classroom.
- **Marketplace & Remix Economy:** Teachers publish, remix, monetize, and auto-localize assets; quality signals from usage, outcomes, and peer review.
- **Predictive Insight Ops:** Early-warning signals for disengagement or misconceptions; suggests interventions, groupings, and home extensions.
- **Safety & Transparency:** LlamaGuard + policy prompts, provenance tags on AI outputs, human review queue for flagged items.

## Model Strategy (train-if-needed mindset)
- **Router-first:** Claude 3.5 Sonnet for complex planning/analysis; Claude 3.5 Haiku or fine-tuned Llama 3.1 8B for fast tasks; GPT-4 Vision for diagrams/handwriting; text-embedding-3-large (or self-hosted bge-large) for retrieval.
- **Fine-tuning plan:** Subject-specialized Llama 3.1 70B (math/science/ELA) for rigor; Llama 3.1 8B for latency-critical tutor/assessment flows. Train when data quality is high and volume justifies cost (>3M tokens/month per subject).
- **RAG + Knowledge Graph:** Textbooks, labs, curriculum standards, and marketplace assets embedded; graph edges encode prerequisites and misconceptions to guide retrieval and adaptation.
- **Guardrails:** Safety classifier + policy prompts + human-in-loop for flagged content.

## Signature Algorithm: Adaptive Engagement Engine (AEE)
**Goal:** Personalize what a learner sees next by balancing mastery, engagement, and cognitive load—our unique selling point.

### Core Signals
- Mastery: IRT difficulty estimates, per-concept accuracy, time-to-correct.
- Engagement: Streaks, dwell time, interaction type preference (video, practice, reading), fatigue (error slope).
- Context: Device/bandwidth, language, accommodations, class pacing.
- Provenance: Source quality (curated vs. marketplace vs. generated) and recency.

### Decision Loop (every interaction)
1. **Diagnose:** Update learner state using Bayesian/IRT update on the current item (p(correct), theta, item difficulty b).
2. **Retrieve:** Pull candidate items from vector search + knowledge graph filtered by prerequisites and misconceptions.
3. **Rank with Bandits:** Contextual bandit ranks candidates on a joint score: `score = α·mastery_gain + β·engagement + γ·novelty - δ·cognitive_load`.
4. **Diversify:** Enforce topical and modality diversity (video/practice/text) within a short horizon to prevent boredom.
5. **Assign:** Deliver the next item (quiz, mini-lesson, quest step) and log outcomes for online learning.
6. **Safeguard:** Run safety/policy checks; route edge cases to human review.

### Why It Wins
- Moves beyond “generate content” to “optimize outcomes” with measurable lifts in mastery and session length.
- Keeps latency low (<500ms) by using an 8B fine-tuned model for the loop and caching embeddings/scores.
- Continuously improves via online learning; can be A/B tested per classroom/district.

## Feature Stack by Pillar
- **Creation:** Standards-aware generators, remix/save/version, export to LMS, auto-rubrics, DI variants (ELL/IEP-ready).
- **Delivery:** Live polls, cold-call queue, adaptive hints, timer-aware slides, offline-friendly mobile.
- **Learning:** Tutor chat with Socratic mode + RAG, multimodal reasoning (vision + text), math/code sandbox with execution.
- **Gamification:** Quests/chapters, guilds, boss battles, collectible badges, leaderboards, seasonal events.
- **Assessment:** Auto-graded MCQ/short-answer/code, rubric assist, handwriting/diagram understanding, rapid feedback.
- **Insights:** Early-warning risk scores, grouping suggestions, mastery maps, SEL/engagement drift alerts, weekly parent digest.
- **Ecosystem:** Marketplace with revenue share, remix lineage, ratings, outcome-based ranking; LTI 1.3 + gradebook write-back (Canvas/Moodle/GC).
- **Trust:** Safety filters, provenance labels on AI outputs, audit trails, FERPA/COPPA/GDPR modes, consent logging.

## Implementation Notes
- Start API-first (Claude + OpenAI embeddings) with semantic caching and router; layer fine-tuned 8B models for AEE and tutor flows once usage and data justify.
- Instrument everything: bandit decisions, retrieval context, safety flags, and learning outcomes to prove ROI and refine the AEE.
- Keep “human override” everywhere—teachers can pin, edit, or veto AI choices; marketplace curation blends human ratings with outcome signals.
