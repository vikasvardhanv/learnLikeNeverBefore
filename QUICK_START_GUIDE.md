# Quick Start Guide: Build Your AI Educational Platform MVP

## Get Started in 1 Week

This guide will help you build a working MVP with:
- Lesson plan generator (AI-powered)
- Quiz generator
- Basic gamification (points + leaderboard)
- User authentication

---

## Prerequisites

### Required Accounts (All Free to Start)
1. **GitHub** - Code repository
2. **Anthropic** - Claude API ($5 free credit)
3. **Vercel** - Frontend hosting (free tier)
4. **Railway** or **Render** - Backend hosting (free tier)
5. **Supabase** - Database (free tier, includes PostgreSQL + Auth)

### Local Development Tools
```bash
# Install these on your machine
- Node.js 18+ (https://nodejs.org/)
- Python 3.11+ (https://www.python.org/)
- Git (https://git-scm.com/)
- VS Code or your preferred editor
- Docker Desktop (optional, for local DB)
```

---

## Step 1: Backend Setup (Day 1)

### Create Project Structure
```bash
mkdir learn-platform
cd learn-platform
mkdir backend frontend
cd backend
```

### Initialize Python Project
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install fastapi uvicorn anthropic pydantic python-jose passlib python-multipart supabase
pip freeze > requirements.txt
```

### Create FastAPI Application
**File: `backend/main.py`**
```python
from fastapi import FastAPI, HTTPException, Depends
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from anthropic import Anthropic
import os
from typing import Optional

app = FastAPI()

# CORS configuration
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # Next.js dev server
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Initialize Claude client
claude_client = Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

# Pydantic models
class LessonPlanRequest(BaseModel):
    subject: str
    grade_level: str
    topic: str
    duration: int  # in minutes
    standards: Optional[str] = None

class QuizRequest(BaseModel):
    topic: str
    difficulty: str  # easy, medium, hard
    num_questions: int
    question_type: str  # mcq, short_answer, true_false

# Endpoints
@app.get("/")
def read_root():
    return {"message": "Learn Platform API", "version": "0.1.0"}

@app.post("/api/lesson-plan/generate")
async def generate_lesson_plan(request: LessonPlanRequest):
    """Generate a lesson plan using Claude"""

    prompt = f"""You are an expert educator. Create a detailed lesson plan with the following requirements:

Subject: {request.subject}
Grade Level: {request.grade_level}
Topic: {request.topic}
Duration: {request.duration} minutes
Standards: {request.standards or 'General curriculum standards'}

Please structure the lesson plan with these sections:
1. Learning Objectives (3-5 specific, measurable objectives)
2. Materials Needed
3. Introduction/Hook (5-10 minutes)
4. Main Activity (detailed step-by-step)
5. Assessment/Check for Understanding
6. Closure
7. Differentiation Strategies (for varied learners)
8. Extension Activities (for advanced students)

Format the output in clear markdown."""

    try:
        # Use Claude Haiku for cost efficiency (simple task)
        message = claude_client.messages.create(
            model="claude-3-5-haiku-20241022",
            max_tokens=2000,
            messages=[{"role": "user", "content": prompt}]
        )

        lesson_plan = message.content[0].text

        return {
            "success": True,
            "lesson_plan": lesson_plan,
            "model_used": "claude-3-5-haiku",
            "tokens_used": message.usage.input_tokens + message.usage.output_tokens
        }

    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/api/quiz/generate")
async def generate_quiz(request: QuizRequest):
    """Generate quiz questions using Claude"""

    prompt = f"""Generate {request.num_questions} {request.question_type} questions on the topic: {request.topic}
Difficulty level: {request.difficulty}

Format each question as JSON with this structure:
{{
    "question": "The question text",
    "options": ["A", "B", "C", "D"],  // for MCQ only
    "correct_answer": "The correct answer",
    "explanation": "Brief explanation of why this is correct",
    "difficulty": "{request.difficulty}"
}}

Return a JSON array of questions."""

    try:
        message = claude_client.messages.create(
            model="claude-3-5-haiku-20241022",
            max_tokens=1500,
            messages=[{"role": "user", "content": prompt}]
        )

        quiz_content = message.content[0].text

        return {
            "success": True,
            "questions": quiz_content,
            "model_used": "claude-3-5-haiku"
        }

    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

# Health check
@app.get("/health")
def health_check():
    return {"status": "healthy"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### Create Environment File
**File: `backend/.env`**
```bash
ANTHROPIC_API_KEY=your_api_key_here
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_anon_key
```

### Test Backend Locally
```bash
# Run the server
uvicorn main:app --reload

# Test in another terminal
curl http://localhost:8000/
curl -X POST http://localhost:8000/api/lesson-plan/generate \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "Mathematics",
    "grade_level": "8",
    "topic": "Linear Equations",
    "duration": 45
  }'
```

---

## Step 2: Frontend Setup (Day 2)

### Initialize Next.js Project
```bash
cd ../frontend
npx create-next-app@latest . --typescript --tailwind --app
```

Select:
- ✅ TypeScript
- ✅ Tailwind CSS
- ✅ App Router
- ❌ src directory (optional)

### Install Dependencies
```bash
npm install axios react-hook-form zustand lucide-react
npm install -D @types/node
```

### Create API Client
**File: `frontend/lib/api.ts`**
```typescript
import axios from 'axios';

const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000';

export const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

export interface LessonPlanRequest {
  subject: string;
  grade_level: string;
  topic: string;
  duration: number;
  standards?: string;
}

export interface QuizRequest {
  topic: string;
  difficulty: 'easy' | 'medium' | 'hard';
  num_questions: number;
  question_type: 'mcq' | 'short_answer' | 'true_false';
}

export const generateLessonPlan = async (data: LessonPlanRequest) => {
  const response = await api.post('/api/lesson-plan/generate', data);
  return response.data;
};

export const generateQuiz = async (data: QuizRequest) => {
  const response = await api.post('/api/quiz/generate', data);
  return response.data;
};
```

### Create Lesson Plan Generator Page
**File: `frontend/app/lesson-plan/page.tsx`**
```typescript
'use client';

import { useState } from 'react';
import { useForm } from 'react-hook-form';
import { generateLessonPlan, LessonPlanRequest } from '@/lib/api';

export default function LessonPlanPage() {
  const [lessonPlan, setLessonPlan] = useState<string>('');
  const [loading, setLoading] = useState(false);
  const { register, handleSubmit, formState: { errors } } = useForm<LessonPlanRequest>();

  const onSubmit = async (data: LessonPlanRequest) => {
    setLoading(true);
    try {
      const result = await generateLessonPlan(data);
      setLessonPlan(result.lesson_plan);
    } catch (error) {
      console.error('Error generating lesson plan:', error);
      alert('Failed to generate lesson plan. Please try again.');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="container mx-auto px-4 py-8 max-w-4xl">
      <h1 className="text-4xl font-bold mb-8">AI Lesson Plan Generator</h1>

      <form onSubmit={handleSubmit(onSubmit)} className="space-y-6 bg-white p-6 rounded-lg shadow-md">
        <div>
          <label className="block text-sm font-medium mb-2">Subject</label>
          <input
            {...register('subject', { required: true })}
            className="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500"
            placeholder="e.g., Mathematics"
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-2">Grade Level</label>
          <select
            {...register('grade_level', { required: true })}
            className="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500"
          >
            <option value="">Select grade</option>
            {[...Array(12)].map((_, i) => (
              <option key={i + 1} value={i + 1}>Grade {i + 1}</option>
            ))}
          </select>
        </div>

        <div>
          <label className="block text-sm font-medium mb-2">Topic</label>
          <input
            {...register('topic', { required: true })}
            className="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500"
            placeholder="e.g., Quadratic Equations"
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-2">Duration (minutes)</label>
          <input
            type="number"
            {...register('duration', { required: true, min: 15, max: 120 })}
            className="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500"
            placeholder="45"
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-2">Standards (optional)</label>
          <input
            {...register('standards')}
            className="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500"
            placeholder="e.g., Common Core 8.EE.C.7"
          />
        </div>

        <button
          type="submit"
          disabled={loading}
          className="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700 disabled:bg-gray-400 font-medium"
        >
          {loading ? 'Generating...' : 'Generate Lesson Plan'}
        </button>
      </form>

      {lessonPlan && (
        <div className="mt-8 bg-white p-6 rounded-lg shadow-md">
          <h2 className="text-2xl font-bold mb-4">Your Lesson Plan</h2>
          <div className="prose max-w-none" dangerouslySetInnerHTML={{ __html: lessonPlan }} />
        </div>
      )}
    </div>
  );
}
```

### Create Home Page
**File: `frontend/app/page.tsx`**
```typescript
import Link from 'next/link';

export default function Home() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100">
      <div className="container mx-auto px-4 py-16">
        <div className="text-center mb-16">
          <h1 className="text-6xl font-bold text-gray-900 mb-4">
            Learn Platform
          </h1>
          <p className="text-xl text-gray-600 max-w-2xl mx-auto">
            AI-powered tools to make teaching more engaging and effective
          </p>
        </div>

        <div className="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
          <Link href="/lesson-plan">
            <div className="bg-white p-8 rounded-xl shadow-lg hover:shadow-xl transition cursor-pointer">
              <h2 className="text-2xl font-bold mb-4">Lesson Plan Generator</h2>
              <p className="text-gray-600">
                Create comprehensive lesson plans in minutes with AI assistance
              </p>
            </div>
          </Link>

          <Link href="/quiz">
            <div className="bg-white p-8 rounded-xl shadow-lg hover:shadow-xl transition cursor-pointer">
              <h2 className="text-2xl font-bold mb-4">Quiz Generator</h2>
              <p className="text-gray-600">
                Generate customized quizzes for any topic and difficulty level
              </p>
            </div>
          </Link>
        </div>
      </div>
    </div>
  );
}
```

### Test Frontend
```bash
npm run dev
# Open http://localhost:3000 in your browser
```

---

## Step 3: Database Setup (Day 3)

### Setup Supabase
1. Go to https://supabase.com/
2. Create new project
3. Wait for database to initialize (~2 minutes)
4. Copy your project URL and anon key

### Create Database Schema
In Supabase SQL Editor, run:
```sql
-- Users table
CREATE TABLE users (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  full_name TEXT,
  role TEXT CHECK (role IN ('student', 'teacher', 'parent', 'admin')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Lesson plans table
CREATE TABLE lesson_plans (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  teacher_id UUID REFERENCES users(id),
  subject TEXT NOT NULL,
  grade_level TEXT NOT NULL,
  topic TEXT NOT NULL,
  content TEXT NOT NULL,
  duration INTEGER,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Quizzes table
CREATE TABLE quizzes (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  teacher_id UUID REFERENCES users(id),
  title TEXT NOT NULL,
  topic TEXT NOT NULL,
  difficulty TEXT,
  questions JSONB NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Student responses table
CREATE TABLE student_responses (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  student_id UUID REFERENCES users(id),
  quiz_id UUID REFERENCES quizzes(id),
  answers JSONB NOT NULL,
  score INTEGER,
  completed_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Gamification: Points table
CREATE TABLE student_points (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  student_id UUID REFERENCES users(id),
  points INTEGER DEFAULT 0,
  level INTEGER DEFAULT 1,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security (RLS)
ALTER TABLE lesson_plans ENABLE ROW LEVEL SECURITY;
ALTER TABLE quizzes ENABLE ROW LEVEL SECURITY;
ALTER TABLE student_responses ENABLE ROW LEVEL SECURITY;

-- RLS Policies (teachers can only see their own content)
CREATE POLICY "Teachers can view own lesson plans"
  ON lesson_plans FOR SELECT
  USING (auth.uid() = teacher_id);

CREATE POLICY "Teachers can create lesson plans"
  ON lesson_plans FOR INSERT
  WITH CHECK (auth.uid() = teacher_id);
```

### Connect Backend to Supabase
```bash
# In backend directory
pip install supabase
```

**Update `backend/main.py`:**
```python
from supabase import create_client, Client
import os

supabase: Client = create_client(
    os.getenv("SUPABASE_URL"),
    os.getenv("SUPABASE_KEY")
)

# Add endpoint to save lesson plan
@app.post("/api/lesson-plan/save")
async def save_lesson_plan(lesson_data: dict):
    try:
        result = supabase.table("lesson_plans").insert({
            "teacher_id": lesson_data["teacher_id"],
            "subject": lesson_data["subject"],
            "grade_level": lesson_data["grade_level"],
            "topic": lesson_data["topic"],
            "content": lesson_data["content"],
            "duration": lesson_data["duration"]
        }).execute()

        return {"success": True, "id": result.data[0]["id"]}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

---

## Step 4: Deploy (Day 4)

### Deploy Backend to Railway

1. **Create Railway account**: https://railway.app/
2. **Create new project** → Deploy from GitHub
3. **Add environment variables**:
   - `ANTHROPIC_API_KEY`
   - `SUPABASE_URL`
   - `SUPABASE_KEY`
4. **Copy public URL** (e.g., `https://your-app.railway.app`)

### Deploy Frontend to Vercel

```bash
# In frontend directory
npm run build  # Test build locally first

# Deploy
npx vercel

# Add environment variable in Vercel dashboard:
# NEXT_PUBLIC_API_URL = https://your-app.railway.app
```

---

## Step 5: Add Authentication (Day 5)

### Setup Supabase Auth in Frontend
```bash
npm install @supabase/supabase-js @supabase/auth-helpers-nextjs
```

**File: `frontend/lib/supabase.ts`**
```typescript
import { createClient } from '@supabase/supabase-js';

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);
```

**File: `frontend/app/login/page.tsx`**
```typescript
'use client';

import { useState } from 'react';
import { supabase } from '@/lib/supabase';
import { useRouter } from 'next/navigation';

export default function LoginPage() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const router = useRouter();

  const handleLogin = async (e: React.FormEvent) => {
    e.preventDefault();
    const { error } = await supabase.auth.signInWithPassword({
      email,
      password,
    });

    if (error) {
      alert(error.message);
    } else {
      router.push('/dashboard');
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <div className="max-w-md w-full bg-white p-8 rounded-lg shadow-md">
        <h2 className="text-3xl font-bold mb-6 text-center">Login</h2>
        <form onSubmit={handleLogin} className="space-y-4">
          <input
            type="email"
            placeholder="Email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            className="w-full px-4 py-2 border rounded-lg"
            required
          />
          <input
            type="password"
            placeholder="Password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            className="w-full px-4 py-2 border rounded-lg"
            required
          />
          <button
            type="submit"
            className="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700"
          >
            Login
          </button>
        </form>
      </div>
    </div>
  );
}
```

---

## Step 6: Add Basic Gamification (Day 6-7)

### Create Leaderboard API
**Backend: `main.py`**
```python
@app.get("/api/leaderboard")
async def get_leaderboard(limit: int = 10):
    try:
        result = supabase.table("student_points")\
            .select("*, users(full_name)")\
            .order("points", desc=True)\
            .limit(limit)\
            .execute()

        return {"success": True, "leaderboard": result.data}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/api/points/award")
async def award_points(student_id: str, points: int, reason: str):
    try:
        # Get current points
        current = supabase.table("student_points")\
            .select("*")\
            .eq("student_id", student_id)\
            .execute()

        if current.data:
            new_points = current.data[0]["points"] + points
            result = supabase.table("student_points")\
                .update({"points": new_points})\
                .eq("student_id", student_id)\
                .execute()
        else:
            result = supabase.table("student_points")\
                .insert({"student_id": student_id, "points": points})\
                .execute()

        return {"success": True, "new_points": new_points}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

### Create Leaderboard Component
**Frontend: `app/leaderboard/page.tsx`**
```typescript
'use client';

import { useEffect, useState } from 'react';
import { api } from '@/lib/api';

export default function LeaderboardPage() {
  const [leaderboard, setLeaderboard] = useState([]);

  useEffect(() => {
    const fetchLeaderboard = async () => {
      const response = await api.get('/api/leaderboard');
      setLeaderboard(response.data.leaderboard);
    };
    fetchLeaderboard();
  }, []);

  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-4xl font-bold mb-8">Leaderboard</h1>
      <div className="bg-white rounded-lg shadow-md overflow-hidden">
        <table className="w-full">
          <thead className="bg-gray-50">
            <tr>
              <th className="px-6 py-3 text-left">Rank</th>
              <th className="px-6 py-3 text-left">Student</th>
              <th className="px-6 py-3 text-left">Points</th>
              <th className="px-6 py-3 text-left">Level</th>
            </tr>
          </thead>
          <tbody>
            {leaderboard.map((entry, index) => (
              <tr key={entry.id} className="border-t">
                <td className="px-6 py-4">{index + 1}</td>
                <td className="px-6 py-4">{entry.users.full_name}</td>
                <td className="px-6 py-4">{entry.points}</td>
                <td className="px-6 py-4">Level {entry.level}</td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
}
```

---

## Next Steps

### Week 2: Enhance & Iterate
- [ ] Add quiz-taking interface for students
- [ ] Implement auto-grading for MCQ quizzes
- [ ] Create teacher dashboard (view student progress)
- [ ] Add ability to save/edit lesson plans
- [ ] Implement markdown rendering for lesson plans

### Week 3: Beta Testing
- [ ] Recruit 5-10 teachers to test
- [ ] Setup analytics (PostHog or Mixpanel)
- [ ] Create feedback form
- [ ] Fix bugs based on feedback
- [ ] Add most-requested features

### Week 4: Polish & Marketing
- [ ] Improve UI/UX (professional design)
- [ ] Add landing page with features
- [ ] Create demo video (Loom)
- [ ] Write documentation
- [ ] Share on Twitter, LinkedIn, Reddit (r/Teachers, r/education)

---

## Cost Estimation (MVP Phase)

### Free Tier Usage
- **Vercel**: Free (frontend hosting)
- **Railway/Render**: Free tier ($5 credit)
- **Supabase**: Free tier (500MB database, 50K monthly active users)
- **Anthropic API**: $5 free credit

### Paid Costs (if you exceed free tier)
- **Claude API**: ~$50-100/month (for 100-500 users)
- **Railway**: $5-20/month (if free tier runs out)
- **Domain**: $10/year (optional)

**Total MVP Cost: $0-150/month**

---

## Troubleshooting

### Common Issues

**CORS errors:**
```python
# In backend main.py, ensure CORS is configured properly
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # In production, use specific domain
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**API key errors:**
```bash
# Check environment variables are set
echo $ANTHROPIC_API_KEY  # Should print your key

# In Vercel/Railway, double-check env vars in dashboard
```

**Database connection errors:**
```bash
# Test Supabase connection
curl https://your-project.supabase.co/rest/v1/users \
  -H "apikey: your-anon-key"
```

---

## Resources

### Tutorials
- FastAPI Docs: https://fastapi.tiangolo.com/
- Next.js Docs: https://nextjs.org/docs
- Anthropic Docs: https://docs.anthropic.com/
- Supabase Docs: https://supabase.com/docs

### Communities
- r/FastAPI (Reddit)
- Next.js Discord
- r/edutech (Reddit)
- IndieHackers.com (for startup advice)

### Design Resources
- Tailwind UI Components: https://tailwindui.com/
- shadcn/ui: https://ui.shadcn.com/
- Lucide Icons: https://lucide.dev/

---

## Success Checklist

After 1 week, you should have:
- ✅ Working backend API (lesson plan + quiz generation)
- ✅ Frontend with at least 2 features
- ✅ Database with user authentication
- ✅ Deployed to production (accessible via URL)
- ✅ Basic gamification (points system)
- ✅ 1-2 beta testers giving feedback

**Congratulations! You have a working MVP. Now iterate based on user feedback.**

---

## Questions?

Create an issue in your GitHub repo and tag relevant communities for help. The developer community is very helpful for early-stage projects!

Good luck building! 🚀
