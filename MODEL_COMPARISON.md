# AI Model Comparison Matrix for Educational Platform

## Quick Reference: Which Model for Which Task?

| Task | Recommended Model | Alternative | Cost/1M tokens | Latency | Notes |
|------|------------------|-------------|----------------|---------|-------|
| **Complex Lesson Planning** | Claude 3.5 Sonnet | GPT-4 Turbo | $3-15 | 5-10s | Best reasoning |
| **Simple Quiz Generation** | Claude 3.5 Haiku | Llama 3.1 8B | $0.25-1.25 | 1-3s | 10x cheaper |
| **Real-time Assessment** | Fine-tuned Llama 8B | Mistral 7B | $0.10-0.30 | <500ms | Self-hosted |
| **Semantic Search** | text-embedding-3-large | bge-large-en-v1.5 | $0.13 | <100ms | API or self-host |
| **Image Understanding** | GPT-4 Vision | Claude 3.5 Sonnet | $10-15 | 5-10s | Vision + text |
| **Conversational Tutor** | Fine-tuned Llama 8B + RAG | GPT-4 | $0.20-0.50 | 1-2s | With textbook context |
| **Analytics & Insights** | GPT-4 Turbo | Claude Sonnet | $3-10 | 3-5s | Complex reasoning |
| **Gamification Narratives** | Fine-tuned Mistral 7B | Claude Haiku | $0.15-0.40 | 1-2s | Creative generation |

---

## Detailed Model Profiles

### 1. Claude 3.5 Sonnet (Anthropic)

**Best For:** Complex reasoning, lesson planning, multi-step problems

**Specifications:**
- Context Window: 200K tokens
- Output: Up to 8K tokens
- Training Cutoff: April 2024
- Strengths: Best-in-class reasoning, excellent at following instructions, great for structured output

**Performance:**
- MATH benchmark: 78.3% (state-of-the-art)
- MMLU (General Knowledge): 88.7%
- HumanEval (Coding): 92.0%

**Pricing:**
- Input: $3.00 per 1M tokens
- Output: $15.00 per 1M tokens
- Caching: $0.30/$1.50 (90% discount for cached context)

**Educational Use Cases:**
- Generate comprehensive lesson plans with differentiation
- Create challenging problem sets with detailed solutions
- Analyze complex student work (essays, projects)
- Design multi-week curriculum units

**Sample Request Cost:**
```
Lesson plan generation:
Input: 5,000 tokens (curriculum standards + requirements) = $0.015
Output: 3,000 tokens (detailed lesson plan) = $0.045
Total: $0.06 per lesson plan

With caching (repeated curriculum standards):
First request: $0.06
Subsequent: ~$0.048 (20% savings)

At scale (10,000 lessons/month): $600-480/month
```

**When NOT to Use:**
- Simple, repetitive tasks (use Haiku instead - 10x cheaper)
- Real-time applications requiring <500ms latency
- High-volume, low-complexity requests

---

### 2. Claude 3.5 Haiku (Anthropic)

**Best For:** Fast, simple tasks at scale

**Specifications:**
- Context Window: 200K tokens
- Output: Up to 8K tokens
- Speed: ~3x faster than Sonnet
- Strengths: Excellent cost/performance ratio

**Pricing:**
- Input: $0.25 per 1M tokens
- Output: $1.25 per 1M tokens
- **10x cheaper than Sonnet**

**Educational Use Cases:**
- Quick quiz question generation
- Flashcard creation
- Simple concept explanations
- Multiple choice question distractors
- Summarizing reading passages

**Sample Request Cost:**
```
Quiz question generation:
Input: 1,000 tokens (topic + context) = $0.00025
Output: 500 tokens (5 MCQ questions) = $0.000625
Total: ~$0.0009 per quiz (5 questions)

At scale (100,000 quizzes/month): $90/month
Compare to Sonnet: $900/month (10x more expensive)
```

**Performance vs Sonnet:**
- Simple tasks: 95% as good, 10x cheaper ✅
- Complex reasoning: 70-80% as good ❌
- Speed: 3x faster ✅

**Recommendation:** Use Haiku for 70-80% of requests, save Sonnet for complex tasks

---

### 3. GPT-4 Turbo (OpenAI)

**Best For:** Reliability, extensive third-party tools, vision tasks

**Specifications:**
- Context Window: 128K tokens
- Training Cutoff: December 2023
- Multimodal: Text + Vision
- Strengths: Huge ecosystem, reliable, well-documented

**Pricing:**
- Input: $10.00 per 1M tokens
- Output: $30.00 per 1M tokens
- Vision: Additional ~$0.01 per image

**Performance:**
- MATH: 73.7% (good, but below Claude Sonnet)
- MMLU: 86.4%
- HumanEval: 88.1%

**When to Use Over Claude:**
- Need vision capabilities (diagram analysis, handwriting recognition)
- Integrating with OpenAI ecosystem (DALL-E, Whisper, etc.)
- Existing OpenAI infrastructure

**Cost Comparison:**
```
Same lesson plan task:
Input: 5,000 tokens = $0.05
Output: 3,000 tokens = $0.09
Total: $0.14 (vs Claude Sonnet $0.06)

GPT-4 is ~2.3x more expensive than Claude Sonnet
```

**Educational Use Cases:**
- Analyze student handwritten work (vision)
- Explain math diagrams and graphs (vision)
- When Claude API is down (fallback)

---

### 4. Llama 3.1 70B (Meta) - Open Source

**Best For:** Fine-tuning for specific educational subjects

**Specifications:**
- Parameters: 70 billion
- Context Window: 128K tokens
- License: Llama 3.1 Community License (free for commercial use)
- Strengths: Can fine-tune, deploy on own infrastructure

**Performance (Base Model):**
- MATH: 68.0%
- MMLU: 85.2%
- HumanEval: 80.5%

**After Fine-Tuning on Educational Data:**
- Subject-specific accuracy: 80-90%+ (outperforms GPT-4 on domain tasks)
- Reasoning: Comparable to GPT-4 Turbo on trained subjects

**Deployment Options:**

#### Option A: Self-Hosted (AWS/GCP)
```yaml
Instance: 2x NVIDIA A100 40GB (tensor parallelism)
Cost: $12/hour = $8,640/month (on-demand)
      OR $3,024/month (spot instances, 65% discount)

Serving: vLLM (optimized inference)
Throughput: ~1,500 tokens/sec
Requests/month: ~4 million (estimated)
Cost per 1M tokens: $0.76 (spot) vs $2.16 (on-demand)
```

#### Option B: Managed API (Together.ai, Replicate)
```yaml
Cost: $0.88 per 1M tokens (Together.ai)
No infrastructure management
Instant scaling
Good for starting out
```

**Break-Even Analysis:**
```
Self-hosted spot instances: $3,024/month
Together.ai equivalent: $3,024 / $0.88 = 3.4M tokens/month

If usage > 3.4M tokens/month → Self-host is cheaper
If usage < 3.4M tokens/month → Use Together.ai

At 10M tokens/month:
- Together.ai: $8,800/month
- Self-hosted (spot): $3,024/month
- Savings: $5,776/month (66% cheaper)
```

**Fine-Tuning Cost:**
```yaml
Dataset: 25,000 examples (one subject)
GPU: 1x A100 80GB
Time: 24-48 hours
Cost: $2.00/hour x 48 hours = $96 per subject

Using Vast.ai (cheaper): ~$40-50 per subject

Total for 5 subjects: $200-250 (one-time cost)
```

**When to Fine-Tune:**
- Need domain expertise (math, science specific)
- Want to reduce reliance on APIs
- Usage > 3M tokens/month (economics make sense)
- Want full control over model behavior

---

### 5. Llama 3.1 8B (Meta) - Open Source

**Best For:** Fast, real-time applications, cost-effective at scale

**Specifications:**
- Parameters: 8 billion
- Context Window: 128K tokens
- Speed: 3-4x faster than 70B
- Strengths: Can run on smaller GPUs (A10G, RTX 4090)

**Performance (Base):**
- MATH: 51.9% (decent for size)
- MMLU: 69.4%
- HumanEval: 72.4%

**After Fine-Tuning:**
- Subject-specific tasks: 75-85% accuracy
- Much better than base model
- Excellent for focused use cases

**Deployment:**
```yaml
Instance: 1x NVIDIA A10G (24GB VRAM)
Cost: $1.50/hour = $1,080/month (on-demand)
      OR $378/month (spot instances)

Can run multiple 8B models on 1x A100 80GB:
- Math tutor (Llama 8B fine-tuned)
- Science explainer (Llama 8B fine-tuned)
- Reading coach (Llama 8B fine-tuned)
Cost: Same as one 70B model, but 3x specialized models

Throughput: ~2,000 tokens/sec per model
Latency: <500ms (real-time capable)
```

**Cost Comparison:**
```
Together.ai: $0.20 per 1M tokens

Self-hosted (spot A10G):
$378/month ÷ 10M tokens = $0.04 per 1M tokens

5x cheaper than managed API
75x cheaper than GPT-4 Turbo
```

**Perfect For:**
- Real-time classroom interactions
- Quick formative assessments
- In-app AI tutor (conversational)
- Auto-grading short answers
- Difficulty adjustment (adaptive learning)

**Recommendation:** Start with 8B models, upgrade to 70B only if needed

---

### 6. Mistral Large 2 (Mistral AI) - Open Source

**Best For:** Math/reasoning tasks, open-source alternative to Claude

**Specifications:**
- Parameters: 123 billion
- Context Window: 128K tokens
- License: Apache 2.0 (fully open, commercial use allowed)
- Strengths: Excellent math/reasoning, strong coding

**Performance:**
- MATH: 76.9% (almost as good as Claude Sonnet)
- MMLU: 84.0%
- HumanEval: 92.0% (excellent for code)

**Why Consider:**
- Math-heavy curriculum (rivals GPT-4)
- Need open-source license (no restrictions)
- Strong coding/STEM reasoning

**Deployment:**
```yaml
Similar to Llama 70B:
- Requires 2x A100 40GB or 1x A100 80GB
- Cost: $3,000-8,000/month (self-hosted)
- Together.ai: $0.88/M tokens
```

**Best Use Case:**
Fine-tune for high school/college STEM subjects (AP Calculus, Physics, etc.)

---

### 7. Embedding Models Comparison

#### text-embedding-3-large (OpenAI)
```yaml
Dimensions: 3072
Cost: $0.13 per 1M tokens
Performance: State-of-the-art retrieval
MTEB Score: 64.6 (very good)

Use when: Best retrieval quality matters
Example: Main textbook search (core RAG system)
```

#### text-embedding-3-small (OpenAI)
```yaml
Dimensions: 1536
Cost: $0.02 per 1M tokens (6.5x cheaper)
Performance: Still very good
MTEB Score: 62.3

Use when: Cost matters, quality still important
Example: Less critical semantic search
```

#### bge-large-en-v1.5 (Open Source)
```yaml
Dimensions: 1024
Cost: Free (self-hosted infrastructure only)
Performance: Competitive with OpenAI small
MTEB Score: 63.4

Infrastructure cost: ~$100/month (CPU instance)

Break-even: ~500M tokens/month
Below that: Use OpenAI (cheaper)
Above that: Self-host (cheaper)
```

**Recommendation:**
- Start: OpenAI text-embedding-3-large (best quality, no infrastructure)
- Scale: Switch to self-hosted if >500M tokens/month

---

## Model Selection Decision Tree

```
START: What task are you solving?

├─ Complex reasoning / lesson planning?
│  ├─ Budget available? → Claude 3.5 Sonnet ✅
│  └─ Budget constrained? → Claude 3.5 Haiku (90% as good)
│
├─ Simple, repetitive task (quiz gen, flashcards)?
│  └─ Claude 3.5 Haiku ✅ (10x cheaper than Sonnet)
│
├─ Real-time classroom interaction (<500ms latency)?
│  └─ Fine-tuned Llama 3.1 8B ✅ (self-hosted)
│
├─ Subject-specific expertise needed?
│  ├─ Usage > 3M tokens/month? → Fine-tune Llama 70B/Mistral ✅
│  └─ Usage < 3M tokens/month? → Use Claude API
│
├─ Vision tasks (diagrams, handwriting)?
│  ├─ Best quality? → GPT-4 Vision ✅
│  └─ Alternative? → Claude 3.5 Sonnet (also has vision)
│
├─ Semantic search / embeddings?
│  ├─ < 500M tokens/month? → OpenAI embeddings ✅
│  └─ > 500M tokens/month? → Self-hosted bge-large ✅
│
└─ Conversational AI tutor?
   └─ Fine-tuned Llama 8B + RAG ✅
      (Fast, cheap, context-aware)
```

---

## Recommended Model Mix for Platform

### Tier 1: MVP Phase (All API-based)
```yaml
Primary: Claude 3.5 Sonnet (complex tasks)
Secondary: Claude 3.5 Haiku (simple tasks)
Embeddings: OpenAI text-embedding-3-large
Cost: ~$500-1,000/month (100-500 users)
```

### Tier 2: Alpha/Beta (Hybrid)
```yaml
Complex: Claude 3.5 Sonnet (20% of requests)
Simple: Claude 3.5 Haiku (60% of requests)
Real-time: Self-hosted Llama 8B (20% of requests)
Embeddings: OpenAI
Cost: ~$2,000-3,000/month (1,000-5,000 users)
```

### Tier 3: Production Scale (Mostly Self-Hosted)
```yaml
Complex: Claude Sonnet (10% of requests)
Subject-specific: Fine-tuned Llama 70B (60% of requests)
Real-time: Fine-tuned Llama 8B (30% of requests)
Embeddings: Self-hosted bge-large
Cost: ~$5,000-10,000/month (10,000-50,000 users)
Savings: 60-70% vs all-API approach
```

### Tier 4: Enterprise Scale (Full Self-Hosted)
```yaml
Everything self-hosted except rare edge cases
Multiple fine-tuned models per subject
Advanced optimizations (quantization, distillation)
Cost: $20,000-50,000/month (100,000-500,000 users)
Cost per user: $0.10-0.20/month (very efficient)
```

---

## Model Training Priority Order

### Phase 1: First Fine-Tuned Model
```
Subject: Mathematics (highest demand)
Base Model: Llama 3.1 8B
Dataset: 25,000 examples
Training Time: 24-48 hours
Cost: $50-100
ROI: Replaces 30-40% of Claude API calls
```

### Phase 2: Core Subjects (Parallel Training)
```
1. Science (Physics, Chemistry, Biology) - Llama 8B
2. English/Reading - Llama 8B
3. History/Social Studies - Llama 8B

Total cost: $200-300
Training time: 1 week (parallel)
ROI: Replaces 60-70% of API calls
```

### Phase 3: Advanced Models
```
1. Math (Advanced) - Llama 70B or Mistral Large
   - For AP/college-level reasoning
2. Conversational Tutor - Llama 8B + RLHF
   - Trained with teacher feedback
3. Assessment Engine - Specialized 8B
   - Difficulty calibration, auto-grading
```

### Phase 4: Optimization
```
1. Model distillation (70B → 8B)
2. Multi-task learning (one model, many subjects)
3. Continuous learning (weekly updates from user data)
```

---

## Cost Projections by User Scale

### 10,000 Active Students
```yaml
API-Only Approach:
- Claude/GPT-4: $5,000/month
- Embeddings: $200/month
Total: $5,200/month ($0.52/student)

Hybrid Approach (Recommended):
- Claude API: $1,500/month (20% of load)
- Self-hosted Llama: $1,200/month (80% of load)
- Embeddings: $200/month
Total: $2,900/month ($0.29/student)
Savings: 44%
```

### 100,000 Active Students
```yaml
API-Only Approach:
- Claude/GPT-4: $50,000/month
- Embeddings: $2,000/month
Total: $52,000/month ($0.52/student)

Self-Hosted Approach (Recommended):
- Claude API: $5,000/month (edge cases)
- GPU cluster: $12,000/month (spot instances)
- Embeddings: $500/month (self-hosted)
Total: $17,500/month ($0.175/student)
Savings: 66%
```

### 1,000,000 Active Students
```yaml
Self-Hosted Only:
- GPU cluster: $60,000/month (reserved instances)
- Embeddings: $1,000/month
- Claude API: $2,000/month (rare edge cases)
Total: $63,000/month ($0.063/student)

Compare to API-only: $520,000/month
Savings: 88% ($457K/month saved)
```

---

## Final Recommendations

### Immediate Next Steps (Week 1)
1. ✅ Sign up for Claude API (start with Sonnet + Haiku)
2. ✅ Get OpenAI API for embeddings
3. ✅ Build model router (intelligently routes requests to Sonnet vs Haiku)
4. ✅ Implement aggressive caching (reduce API calls by 50-70%)

### Month 1-3 (MVP)
1. ✅ Use Claude API exclusively (validate product-market fit)
2. ✅ Collect training data while building product
3. ✅ Aim for 10,000 validated Q&A pairs

### Month 4-6 (Alpha/Beta)
1. ✅ Fine-tune first Llama 8B model (Mathematics)
2. ✅ Deploy on single A10G instance
3. ✅ A/B test: API vs fine-tuned (quality + cost)
4. ✅ Target: Replace 30-40% of API calls

### Month 7-12 (Production Scale)
1. ✅ Fine-tune 5+ subject-specific models
2. ✅ Deploy on A100 cluster (spot instances)
3. ✅ Replace 60-80% of API calls
4. ✅ Begin RLHF for conversational tutor

### Year 2+
1. ✅ Full self-hosted infrastructure
2. ✅ Advanced optimizations (distillation, quantization)
3. ✅ Continuous learning pipeline
4. ✅ Achieve <$0.10/student AI costs

---

**Key Insight:** Don't try to fine-tune everything from day 1. Start with APIs, collect data, validate PMF, then gradually shift to self-hosted models as you scale. This minimizes upfront investment while maximizing learning.
