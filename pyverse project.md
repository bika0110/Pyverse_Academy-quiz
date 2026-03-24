# PyVerse Academy — CLAUDE.md
> This file guides Claude Code and all AI agents working on this project.
> Read this fully before writing any code.
> Architecture decisions finalized via ADR v1.0 (March 2026).

---

## 🎯 Project Vision

**PyVerse Academy** is a freemium quiz & learning platform for a coaching institute
in Cooch Behar, West Bengal. It serves four types of users:

| User Type | Who | Access | Account Creation |
|---|---|---|---|
| **Guest** | Anyone on the internet | 2 sample quizzes, top 3 leaderboard | No account needed (anon Supabase session) |
| **Free Student** | Self sign-up on /register | 5 sample quizzes, top 5 leaderboard, last 3 results | Email + password + email verification |
| **Paid Student** | Teacher-created accounts only | Full access to all features | Teacher creates via Student Mgmt panel |
| **Teacher** | Institute staff | Full admin + content management | Created via Supabase dashboard / seed script |

**Business Goal:** Free users see enough to get excited → contact PyVerse → become
paid students. This is a marketing funnel AND a product.

**Role Upgrade Path:**
- Free → Paid: Teacher searches student by email in Student Management → clicks "Upgrade to Paid" → updates role + sets created_by + assigns to batch (offline payment verification via UPI/cash)
- Teacher can also "Downgrade to Free" or "Deactivate" a student (sets is_active = false)

---

## 🏗️ Tech Stack

| Layer | Technology | Reason |
|---|---|---|
| Frontend + Backend | **Next.js 14 (App Router)** | Full-stack, Vercel-native, SSR + API routes + middleware |
| Database | **Supabase (PostgreSQL)** | RLS, Auth, Storage, Realtime |
| Auth | **Supabase Auth** | Email/password + role-based access |
| File Storage | **Supabase Storage** | PDF, images, question assets |
| AI Generation | **Google Gemini API (gemini-1.5-flash)** | Free tier, 1500 req/day, JSON output, with retry + review |
| Styling | **Tailwind CSS** | Utility-first, fast development |
| Validation | **Zod** | Runtime input validation on all user inputs |
| Toasts | **react-hot-toast** | Lightweight notification system (5KB) |
| Error Tracking | **Sentry (free tier)** | Production error monitoring (Phase 5) |
| Monitoring | **Vercel Analytics** | Traffic + performance monitoring (Phase 5) |
| Deployment (dev) | **Vercel** | GitHub auto-deploy, preview deployments |
| Deployment (prod) | **Vercel + pyverse.in** | Vercel hosts everything; Hostinger is DNS/domain registrar only |
| Domain Registrar | **Hostinger** | Purchase pyverse.in (~₹799–999/yr), point DNS to Vercel |
| Version Control | **GitHub** | Source of truth |

### ⚠️ Deployment Note (ADR-001)
**Hostinger is NOT used for hosting.** Hostinger's shared hosting cannot run Next.js App Router (no SSR, no edge functions, no server components). Vercel hosts both dev and prod. Hostinger DNS config:
- A record → 76.76.21.21 (Vercel)
- CNAME www → cname.vercel-dns.com
- Vercel: Add custom domain pyverse.in, enable auto SSL

---

## 📁 Project Folder Structure

```
pyverse-academy/
├── app/
│   ├── (public)/               # Guest accessible routes
│   │   ├── page.tsx            # Landing page
│   │   ├── login/page.tsx      # Login (students + teachers)
│   │   ├── register/page.tsx   # Free student self-signup
│   │   ├── reset-password/page.tsx   # Password reset request
│   │   ├── update-password/page.tsx  # Password update (from magic link)
│   │   ├── demo/page.tsx       # Free sample quizzes
│   │   └── leaderboard/page.tsx # Public leaderboard (truncated, NOT blurred)
│   │
│   ├── (student)/              # Student routes (protected: paid_student, free_student)
│   │   ├── dashboard/page.tsx
│   │   ├── quiz/[id]/page.tsx  # Take quiz
│   │   ├── results/page.tsx    # Results history
│   │   ├── leaderboard/page.tsx # Full leaderboard (paid only, free gets truncated)
│   │   └── achievements/page.tsx
│   │
│   ├── (teacher)/              # Teacher routes (protected: teacher only)
│   │   ├── dashboard/page.tsx
│   │   ├── students/page.tsx   # Add/remove/manage/upgrade students
│   │   ├── batches/page.tsx    # Class/batch management
│   │   ├── questions/
│   │   │   ├── page.tsx        # Question bank
│   │   │   ├── create/page.tsx # Manual create
│   │   │   ├── ai/page.tsx     # AI generate (with review step)
│   │   │   └── upload/page.tsx # PDF/Excel/Image upload
│   │   ├── quizzes/
│   │   │   ├── page.tsx        # All quizzes
│   │   │   └── create/page.tsx # Assemble quiz from questions
│   │   ├── results/page.tsx    # All students results + analytics
│   │   └── settings/page.tsx
│   │
│   ├── api/                    # Next.js API routes
│   │   ├── ai/generate/route.ts      # Gemini API proxy (rate limited: 20 req/hr per teacher)
│   │   ├── leaderboard/route.ts      # Leaderboard with role-based truncation
│   │   ├── upload/pdf/route.ts       # PDF parse + extract questions
│   │   ├── upload/excel/route.ts     # Excel/CSV bulk import
│   │   └── upload/image/route.ts     # Image OCR via Gemini
│   │
│   ├── error.tsx               # Global error boundary
│   ├── loading.tsx             # Global loading state
│   ├── not-found.tsx           # Custom 404 page
│   └── global-error.tsx        # Root error boundary
│
├── components/
│   ├── ui/                     # Reusable UI components (Toast provider here)
│   ├── quiz/                   # Quiz-specific components
│   ├── teacher/                # Teacher panel components
│   └── leaderboard/            # Leaderboard components
│
├── lib/
│   ├── supabase/
│   │   ├── client.ts           # Browser client
│   │   ├── server.ts           # Server client
│   │   └── middleware.ts       # Auth middleware
│   ├── gemini.ts               # Gemini API helper (with retry + JSON parsing)
│   ├── validators.ts           # Zod schemas (ALL defined here — see below)
│   ├── constants.ts            # App-wide constants + feature gates
│   └── rate-limit.ts           # In-memory rate limiter
│
├── middleware.ts               # Route protection (Next.js middleware)
├── .env.local                  # Local env vars (NEVER commit)
├── .env.example                # Template (commit this)
├── CLAUDE.md                   # This file
└── README.md                   # Project documentation
```

---

## 🗄️ Supabase Database Schema

```sql
-- Enums
CREATE TYPE user_role AS ENUM ('teacher', 'paid_student', 'free_student');
CREATE TYPE board_type AS ENUM ('cbse', 'icse', 'wbbse');

-- Profiles (extends Supabase auth.users)
CREATE TABLE profiles (
  id UUID REFERENCES auth.users PRIMARY KEY,
  full_name TEXT NOT NULL,
  role user_role NOT NULL DEFAULT 'free_student',
  board board_type,                   -- CBSE, ICSE, or WBBSE
  class INTEGER,                      -- 6 to 12
  roll_no TEXT,
  phone TEXT,
  avatar_url TEXT,
  is_active BOOLEAN DEFAULT true,
  created_by UUID REFERENCES profiles(id), -- teacher who created this student
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Batches (e.g., "Class 9 CBSE - 2026 Morning Batch")
CREATE TABLE batches (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  class INTEGER NOT NULL,
  board board_type,
  subject TEXT,
  teacher_id UUID REFERENCES profiles(id),
  invite_code TEXT UNIQUE,            -- optional batch access code
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Student-Batch mapping
CREATE TABLE student_batches (
  student_id UUID REFERENCES profiles(id),
  batch_id UUID REFERENCES batches(id),
  joined_at TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (student_id, batch_id)
);

-- Question Bank
CREATE TABLE questions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  teacher_id UUID REFERENCES profiles(id),
  subject TEXT NOT NULL,
  board board_type,
  topic TEXT,
  question_text TEXT NOT NULL,
  question_image_url TEXT,            -- optional image in question
  option_a TEXT NOT NULL,
  option_b TEXT NOT NULL,
  option_c TEXT NOT NULL,
  option_d TEXT NOT NULL,
  correct_answer CHAR(1) NOT NULL CHECK (correct_answer IN ('A','B','C','D')),
  explanation TEXT,                   -- why this answer is correct
  difficulty TEXT CHECK (difficulty IN ('easy','medium','hard')),
  source TEXT CHECK (source IN ('manual','ai','pdf','excel','image')),
  is_sample BOOLEAN DEFAULT false,    -- true = visible to free/guest users
  is_active BOOLEAN DEFAULT true,     -- soft delete (ADR-003)
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Question-Class mapping (many-to-many, replaces single class column) (ADR-003)
CREATE TABLE question_classes (
  question_id UUID REFERENCES questions(id) ON DELETE CASCADE,
  class INTEGER NOT NULL CHECK (class BETWEEN 6 AND 12),
  PRIMARY KEY (question_id, class)
);

-- Quizzes
CREATE TABLE quizzes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  teacher_id UUID REFERENCES profiles(id),
  title TEXT NOT NULL,
  subject TEXT,
  class INTEGER,
  board board_type,
  description TEXT,
  duration_minutes INTEGER DEFAULT 30,
  total_marks INTEGER,
  passing_marks INTEGER,
  is_sample BOOLEAN DEFAULT false,    -- true = free users can attempt
  is_active BOOLEAN DEFAULT true,
  deleted_at TIMESTAMPTZ DEFAULT NULL, -- soft delete (ADR-003)
  starts_at TIMESTAMPTZ,              -- NULL = always available
  ends_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Quiz-Question mapping (ordered)
CREATE TABLE quiz_questions (
  quiz_id UUID REFERENCES quizzes(id) ON DELETE CASCADE,
  question_id UUID REFERENCES questions(id),
  order_index INTEGER,
  marks INTEGER DEFAULT 1,
  PRIMARY KEY (quiz_id, question_id)
);

-- Quiz-Batch assignment
CREATE TABLE quiz_batches (
  quiz_id UUID REFERENCES quizzes(id),
  batch_id UUID REFERENCES batches(id),
  PRIMARY KEY (quiz_id, batch_id)
);

-- Student Quiz Attempts
CREATE TABLE attempts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id UUID REFERENCES profiles(id),
  quiz_id UUID REFERENCES quizzes(id),
  started_at TIMESTAMPTZ DEFAULT NOW(),
  submitted_at TIMESTAMPTZ,
  score INTEGER,
  total_marks INTEGER,
  percentage DECIMAL(5,2),
  time_taken_seconds INTEGER,
  is_completed BOOLEAN DEFAULT false
);

-- Per-question answers in attempt (ADR-003: added timestamps)
CREATE TABLE attempt_answers (
  attempt_id UUID REFERENCES attempts(id) ON DELETE CASCADE,
  question_id UUID REFERENCES questions(id),
  selected_answer CHAR(1),
  is_correct BOOLEAN,
  answered_at TIMESTAMPTZ DEFAULT NOW(),      -- when student answered this question
  time_spent_seconds INTEGER,                 -- seconds spent on this question
  PRIMARY KEY (attempt_id, question_id)
);

-- Badges
CREATE TABLE badges (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  description TEXT,
  icon TEXT,                          -- emoji or icon name
  condition_type TEXT,                -- 'rank_1', 'streak_7', 'perfect_score', etc.
  condition_value INTEGER
);

-- Student Badges earned
CREATE TABLE student_badges (
  student_id UUID REFERENCES profiles(id),
  badge_id UUID REFERENCES badges(id),
  earned_at TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (student_id, badge_id)
);

-- AI Usage Tracking (ADR-004)
CREATE TABLE ai_usage (
  usage_date DATE PRIMARY KEY DEFAULT CURRENT_DATE,
  request_count INTEGER DEFAULT 0
);

-- Leaderboard Materialized View (ADR-003)
CREATE MATERIALIZED VIEW leaderboard_summary AS
  SELECT
    student_id,
    subject,
    class,
    board,
    AVG(percentage) AS avg_score,
    COUNT(*) AS quiz_count,
    MAX(submitted_at) AS last_active
  FROM attempts
  WHERE is_completed = true
  GROUP BY student_id, subject, class, board;

CREATE UNIQUE INDEX ON leaderboard_summary (student_id, subject, class, board);
-- Refresh via: REFRESH MATERIALIZED VIEW CONCURRENTLY leaderboard_summary;
-- Trigger on: attempt completion (via Supabase Edge Function or DB trigger)
```

---

## 🔐 Row Level Security (RLS) Policies

```sql
-- CRITICAL: Enable RLS on ALL tables
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE batches ENABLE ROW LEVEL SECURITY;
ALTER TABLE student_batches ENABLE ROW LEVEL SECURITY;
ALTER TABLE questions ENABLE ROW LEVEL SECURITY;
ALTER TABLE question_classes ENABLE ROW LEVEL SECURITY;
ALTER TABLE quizzes ENABLE ROW LEVEL SECURITY;
ALTER TABLE quiz_questions ENABLE ROW LEVEL SECURITY;
ALTER TABLE quiz_batches ENABLE ROW LEVEL SECURITY;
ALTER TABLE attempts ENABLE ROW LEVEL SECURITY;
ALTER TABLE attempt_answers ENABLE ROW LEVEL SECURITY;
ALTER TABLE badges ENABLE ROW LEVEL SECURITY;
ALTER TABLE student_badges ENABLE ROW LEVEL SECURITY;
ALTER TABLE ai_usage ENABLE ROW LEVEL SECURITY;

-- Profiles: users see only their own, teachers see their students
CREATE POLICY "users_own_profile" ON profiles
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "teachers_see_students" ON profiles
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid() AND role = 'teacher'
    )
  );

CREATE POLICY "teachers_manage_profiles" ON profiles
  FOR UPDATE USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid() AND role = 'teacher'
    )
  );

-- Questions: teachers manage their own, students see assigned only
-- IMPORTANT: All queries must filter WHERE is_active = true for student-facing views
CREATE POLICY "teachers_manage_questions" ON questions
  FOR ALL USING (teacher_id = auth.uid());

CREATE POLICY "students_see_assigned_questions" ON questions
  FOR SELECT USING (
    is_active = true AND
    EXISTS (
      SELECT 1 FROM quiz_questions qq
      JOIN quiz_batches qb ON qq.quiz_id = qb.quiz_id
      JOIN student_batches sb ON qb.batch_id = sb.batch_id
      WHERE qq.question_id = questions.id
      AND sb.student_id = auth.uid()
    )
  );

-- Sample questions: visible to everyone (guests too via anon key)
CREATE POLICY "sample_questions_public" ON questions
  FOR SELECT USING (is_sample = true AND is_active = true);

-- Quizzes: filter out soft-deleted (deleted_at IS NOT NULL)
CREATE POLICY "teachers_manage_quizzes" ON quizzes
  FOR ALL USING (teacher_id = auth.uid());

CREATE POLICY "students_see_assigned_quizzes" ON quizzes
  FOR SELECT USING (
    deleted_at IS NULL AND
    EXISTS (
      SELECT 1 FROM quiz_batches qb
      JOIN student_batches sb ON qb.batch_id = sb.batch_id
      WHERE qb.quiz_id = quizzes.id
      AND sb.student_id = auth.uid()
    )
  );

CREATE POLICY "sample_quizzes_public" ON quizzes
  FOR SELECT USING (is_sample = true AND deleted_at IS NULL);

-- Attempts: students see only their own
CREATE POLICY "students_own_attempts" ON attempts
  FOR ALL USING (student_id = auth.uid());

-- Teachers see all attempts for their quizzes
CREATE POLICY "teachers_see_attempts" ON attempts
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM quizzes
      WHERE id = attempts.quiz_id AND teacher_id = auth.uid()
    )
  );

-- Attempt answers: follow attempt access
CREATE POLICY "students_own_answers" ON attempt_answers
  FOR ALL USING (
    EXISTS (
      SELECT 1 FROM attempts
      WHERE id = attempt_answers.attempt_id AND student_id = auth.uid()
    )
  );

-- Badges: public read
CREATE POLICY "badges_public_read" ON badges
  FOR SELECT USING (true);

-- Student badges: own read
CREATE POLICY "students_own_badges" ON student_badges
  FOR SELECT USING (student_id = auth.uid());

-- AI usage: teachers can read/update
CREATE POLICY "teachers_ai_usage" ON ai_usage
  FOR ALL USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid() AND role = 'teacher'
    )
  );
```

---

## 🌐 Environment Variables

```bash
# .env.local (NEVER commit this file)

# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key  # server-side only

# Google Gemini (Free AI)
GEMINI_API_KEY=your_gemini_api_key

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_APP_NAME=PyVerse Academy
```

```bash
# .env.example (commit this as template)
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
GEMINI_API_KEY=
NEXT_PUBLIC_APP_URL=
NEXT_PUBLIC_APP_NAME=
```

---

## 🤖 AI Question Generation (Gemini) — ADR-004

### Workflow (IMPORTANT: Teacher must review before saving)
1. Teacher fills form (topic, subject, class, board, count, difficulty, language)
2. API route `/api/ai/generate` calls Gemini
3. Response parsed with robust JSON extraction (see below)
4. Questions returned to UI as **DRAFT** — displayed in editable cards
5. Teacher reviews, edits, deletes bad questions
6. Teacher clicks "Save to Question Bank" → only then insert to DB

### API Route: `/api/ai/generate`

```
Input:
{
  topic: "Photosynthesis",
  subject: "Science",
  class: 8,
  board: "cbse",            // NEW: board parameter
  count: 10,
  difficulty: "medium",
  language: "english"        // or "hindi" or "hinglish"
}

Output (Gemini returns strict JSON):
[
  {
    question_text: "...",
    option_a: "...",
    option_b: "...",
    option_c: "...",
    option_d: "...",
    correct_answer: "B",
    explanation: "...",
    difficulty: "medium"
  }
]
```

### Gemini Prompt Template:
```
Generate {count} multiple choice questions on "{topic}" for Class {class} {subject} ({board} board).
Difficulty: {difficulty}.
Language: {language}.
Ensure options are plausible distractors, not obviously wrong.

Return ONLY a valid JSON array. Do NOT wrap in markdown code blocks. No markdown, no explanation, no preamble.
Each object must have: question_text, option_a, option_b, option_c, option_d,
correct_answer (A/B/C/D), explanation, difficulty.
```

### JSON Parsing Strategy (lib/gemini.ts):
1. Try `JSON.parse(response)` directly
2. Strip markdown fences: `response.replace(/```json?\n?/g, '').replace(/```/g, '').trim()`
3. Extract array using regex: `response.match(/\[.*\]/s)`
4. If all fail, return error to teacher with raw response for manual copy

### Error Handling:
- Gemini returns invalid JSON → retry up to 2 times with stricter prompt
- Gemini rate limited (429) → show "AI generation limit reached, try after X minutes"
- Gemini down (5xx) → show "AI service temporarily unavailable. Add questions manually."
- Empty/partial response → show whatever was parsed + warning "Only X of Y questions generated"

### Usage Monitoring (ai_usage table):
- API route increments counter before calling Gemini
- If count > 1200 (80% of 1500) → show warning to teacher
- If count > 1450 → block new requests with "Daily AI limit reached"

---

## 📤 Question Upload Methods

### 1. Manual — Single question form with image upload option
### 2. AI Generate — Gemini API (above) with mandatory review step
### 3. Excel/CSV Bulk Upload
```
Expected columns:
question_text | option_a | option_b | option_c | option_d | correct_answer | subject | board | class | topic | difficulty | explanation | image_url
```
### 4. PDF Upload — Send to Gemini with prompt to extract MCQs as JSON
### 5. Image Upload — Send image to Gemini Vision to extract questions

---

## ✅ Zod Validation Schemas (lib/validators.ts) — ADR-006

Define ALL schemas here before any API route uses them:

```typescript
import { z } from 'zod';

export const boardEnum = z.enum(['cbse', 'icse', 'wbbse']);
export const difficultyEnum = z.enum(['easy', 'medium', 'hard']);
export const roleEnum = z.enum(['teacher', 'paid_student', 'free_student']);

export const questionSchema = z.object({
  subject: z.string().min(1).max(100),
  board: boardEnum,
  classes: z.array(z.number().int().min(6).max(12)).min(1),
  topic: z.string().max(200).optional(),
  question_text: z.string().min(1).max(2000),
  question_image_url: z.string().url().optional(),
  option_a: z.string().min(1).max(500),
  option_b: z.string().min(1).max(500),
  option_c: z.string().min(1).max(500),
  option_d: z.string().min(1).max(500),
  correct_answer: z.enum(['A', 'B', 'C', 'D']),
  difficulty: difficultyEnum,
  explanation: z.string().max(1000).optional(),
  is_sample: z.boolean().default(false),
});

export const quizSchema = z.object({
  title: z.string().min(1).max(200),
  subject: z.string().min(1).max(100),
  class: z.number().int().min(6).max(12),
  board: boardEnum,
  description: z.string().max(500).optional(),
  duration_minutes: z.number().int().min(5).max(180),
  passing_marks: z.number().int().min(0).optional(),
  question_ids: z.array(z.string().uuid()).min(1).max(100),
  is_sample: z.boolean().default(false),
});

export const studentSchema = z.object({
  full_name: z.string().min(1).max(100),
  email: z.string().email(),
  class: z.number().int().min(6).max(12),
  board: boardEnum,
  phone: z.string().regex(/^[6-9]\d{9}$/).optional(), // Indian mobile format
  roll_no: z.string().max(20).optional(),
});

export const aiGenerateSchema = z.object({
  topic: z.string().min(1).max(200),
  subject: z.string().min(1).max(100),
  class: z.number().int().min(6).max(12),
  board: boardEnum,
  count: z.number().int().min(1).max(20),
  difficulty: difficultyEnum,
  language: z.enum(['english', 'hindi', 'hinglish']),
});

export const batchSchema = z.object({
  name: z.string().min(1).max(200),
  class: z.number().int().min(6).max(12),
  board: boardEnum,
  subject: z.string().max(100).optional(),
});
```

---

## 🎮 Freemium Feature Gates — ADR-005

**Dual gating: Server-side (API/RLS) for data security + Client-side (UI) for experience.**
- Leaderboard data is TRUNCATED server-side (not blurred with CSS)
- Guest quiz count tracked via localStorage (best effort)
- Free student limits enforced via DB queries

```typescript
// lib/constants.ts
export const FEATURE_ACCESS = {
  guest: {
    sample_quizzes: true,        // max 2 (tracked via localStorage)
    leaderboard_count: 3,        // API returns only top 3
    full_leaderboard: false,
    timer_quiz: false,
    results_history: false,
    ai_quizzes: false,
    badges: false,
    analytics: false,
  },
  free_student: {
    sample_quizzes: true,        // max 5 (DB count query)
    leaderboard_count: 5,        // API returns only top 5
    full_leaderboard: false,
    timer_quiz: false,
    results_history: 3,          // last 3 only (DB LIMIT)
    ai_quizzes: false,
    badges: false,
    analytics: false,
  },
  paid_student: {
    sample_quizzes: true,        // unlimited
    leaderboard_count: Infinity, // full leaderboard
    full_leaderboard: true,
    timer_quiz: true,
    results_history: true,       // all results
    ai_quizzes: true,
    badges: true,
    analytics: true,
  }
} as const;

// Gating implementation per feature:
// | Feature          | Server Gate                    | Client Gate              |
// |------------------|--------------------------------|--------------------------|
// | Sample quizzes   | API checks count               | Hide "Take Quiz" button  |
// | Leaderboard      | API truncates response         | Show lock + CTA          |
// | Timer quiz       | API rejects attempt creation    | Hide timer UI            |
// | Results history  | DB query with LIMIT            | Show "Upgrade" CTA       |
// | AI quizzes       | API auth check (teacher only)   | Hide route               |
// | Badges           | No badge rows for free          | Hide badges section      |
// | Analytics        | API auth check                  | Hide route               |
```

---

## 🏆 Leaderboard Design — ADR-005

**Data is truncated server-side. Never send full data to unauthorized users.**

```
PUBLIC (Guest/Free):
┌─────────────────────────────────┐
│  🏆 PyVerse Leaderboard         │
│  Class 9 · Science · This Week  │
├─────────────────────────────────┤
│  🥇 Rahul S.        98%         │
│  🥈 Priya M.        95%         │
│  🥉 Amit K.         92%         │
│  4. ████████        🔒          │  ← Placeholder rows (no data sent)
│  5. ████████        🔒          │
│                                 │
│  [Join PyVerse to see more →]   │
└─────────────────────────────────┘

PAID STUDENT (Full access):
- All ranks visible (from leaderboard_summary materialized view)
- Filter by subject, class, board, week/month/all-time
- Own rank always highlighted
- Badges shown next to names
```

API route `/api/leaderboard`:
- Reads role from auth session
- Queries leaderboard_summary materialized view
- Returns LIMIT based on role (3 for guest, 5 for free, all for paid)

---

## 🔒 Security Rules — STRICT (ADR-006)

1. **No hardcoded secrets** — all keys in `.env.local` / Vercel env vars
2. **All API routes validate** — check auth session server-side before any DB operation
3. **Zod validation** on all user inputs before DB insert (schemas in lib/validators.ts)
4. **Service role key** only used server-side (API routes), never in browser
5. **Rate limiting** (in-memory Map in lib/rate-limit.ts):
   - `/api/ai/generate`: 20 req/hour per teacher
   - `/api/upload/*`: 10 req/hour per teacher
   - `/api/auth/register`: 5 req/hour per IP
   - All other API routes: 100 req/min per user
6. **File upload validation**:
   - Max size: 10MB (server-side check)
   - Allowed MIME: PDF, Excel/CSV, JPEG/PNG/WebP
   - Magic byte verification (read file header to verify MIME matches content)
   - UUID filenames in Supabase Storage (prevent path traversal)
7. **No direct Supabase calls from browser** for sensitive operations — route through API
8. **RLS enabled on ALL tables** — never disable
9. **Never use dangerouslySetInnerHTML** — sanitize all text
10. **CORS** — restrict API routes to same origin only
11. **Soft delete** — never hard delete questions or quizzes (use is_active/deleted_at)

---

## 📱 Responsive Design Rules

- Mobile-first design
- Quiz attempt must work perfectly on mobile (students use phones)
- Teacher dashboard can be desktop-optimized but must be usable on tablet
- Touch targets minimum 44px
- Test on: 375px (mobile), 768px (tablet), 1280px (desktop)

---

## 💾 Quiz Auto-Save (Critical for Cooch Behar Internet) — ADR-007

Students may lose internet mid-quiz. Without auto-save, they lose all progress.

```typescript
// localStorage key: quiz_{quizId}_progress
// Value: { answers: { [questionId]: 'A' | 'B' | 'C' | 'D' }, time_remaining: number }

// On every answer selection → save to localStorage
// On page load → check for in-progress quiz → resume if found
// On successful submit → clear localStorage
// On quiz expiry (timer hits 0) → auto-submit whatever is saved
```

---

## 🛡️ Error Handling & Infrastructure — ADR-007

### Required in Phase 1 (not Phase 5):
- **error.tsx** per route group — catches component errors, shows friendly message + retry button
- **loading.tsx** per route group — shows skeleton/spinner during SSR
- **not-found.tsx** — custom 404 with PyVerse branding + navigation
- **global-error.tsx** — root error boundary for catastrophic failures
- **react-hot-toast** — toast notifications for all user actions (quiz saved, student added, error occurred)

### Deferred to Phase 5:
- Vercel Analytics
- Sentry error tracking
- Supabase backup strategy (weekly pg_dump for free tier)

### Deferred to Post-Launch:
- Email notifications (use WhatsApp for now)
- PWA / offline support

---

## 🚀 Development Phases (ADR-008 — Revised 6-Week Timeline)

### Phase 1 — Foundation (Week 1–2)
**Deliverable: Deployed skeleton app with auth working on pyverse.in**
- [ ] Next.js 14 project setup (App Router + Tailwind + TypeScript)
- [ ] Supabase project creation + full schema (including board, soft delete, materialized view)
- [ ] RLS policies applied to all tables
- [ ] Supabase Auth: teacher login, student login, free registration
- [ ] Password reset flow (request + update pages)
- [ ] Middleware: route protection by role (see table below)
- [ ] Error boundaries (error.tsx, loading.tsx, not-found.tsx, global-error.tsx)
- [ ] Toast notification system (react-hot-toast)
- [ ] Zod validation schemas defined (lib/validators.ts)
- [ ] Rate limiter utility (lib/rate-limit.ts)
- [ ] GitHub repo + Vercel auto-deploy + pyverse.in domain connected

### Phase 2 — Teacher Portal (Week 3–4)
**Deliverable: Teachers can create questions and quizzes**
- [ ] Teacher dashboard (overview stats)
- [ ] Question bank: manual create with image upload
- [ ] AI question generation (Gemini) with review step before save
- [ ] PDF/Excel/Image bulk upload with parsing
- [ ] Quiz creator: assemble from question bank, set timer/marks/board
- [ ] Student management: create paid students, search + upgrade free → paid
- [ ] Batch management: create batches, assign students

### Phase 3 — Student Portal (Week 4–5)
**Deliverable: Students can take quizzes and see results**
- [ ] Student dashboard (assigned quizzes, recent scores)
- [ ] Quiz attempt: timer, answer locking, auto-save to localStorage
- [ ] Results page with score breakdown + correct answers
- [ ] Leaderboard (full for paid, truncated for free — server-side)
- [ ] Badges system (basic: perfect score, first quiz, streak)

### Phase 4 — Freemium + Public (Week 5–6)
**Deliverable: Marketing-ready landing page with free quiz demo**
- [ ] Landing page with PyVerse branding + "Join Now" CTA
- [ ] Guest access: 2 sample quizzes without login
- [ ] Free student registration flow
- [ ] Feature gates fully enforced (server + client)
- [ ] Locked leaderboard rows + CTA for free users
- [ ] SEO meta tags + OG image (Next.js Metadata API)
- [ ] Mobile responsiveness audit

### Phase 5 — Polish + Launch (Week 6 + buffer)
**Deliverable: Production-ready, live on pyverse.in**
- [ ] Security audit (hardcoded keys, RLS coverage, file uploads)
- [ ] Vercel Analytics + Sentry setup
- [ ] Performance optimization (lazy loading, image optimization)
- [ ] Database backup strategy
- [ ] Final testing with 5–10 beta students
- [ ] Go live 🎉

---

## 🔑 Middleware Route Protection (ADR-002)

| Route Group | Allowed Roles | Redirect If Unauthorized |
|---|---|---|
| `/(public)/*` | Everyone (including guests) | — |
| `/(student)/*` | paid_student, free_student | /login |
| `/(teacher)/*` | teacher | /login |
| `/api/ai/*` | teacher (server-side check) | 401 JSON |
| `/api/upload/*` | teacher (server-side check) | 401 JSON |
| `/api/leaderboard` | All (response varies by role) | — |

---

## 🧑‍💻 Agent Team Instructions

When Claude Code agents review or build this project:

### Code Quality Agent
- Use TypeScript strictly — no `any` types
- Components max 200 lines — split if larger
- No console.log in production code
- All async functions have try/catch
- DRY principle — no copy-paste code

### Security Agent
- Scan for hardcoded keys in every file
- Verify RLS is enabled on all Supabase tables
- Check all API routes validate auth before DB operations
- Verify file upload validation exists (MIME + magic bytes + size)
- Check no sensitive data in client-side code
- Verify rate limiting is applied to all rate-limited endpoints
- Verify soft delete (never hard delete questions/quizzes)

### UX Agent
- Every form has loading state + error message + toast feedback
- Every destructive action has confirmation dialog
- Keyboard navigation works on quiz attempt
- Color contrast meets WCAG AA
- Empty states designed (no blank screens)
- Quiz auto-save to localStorage on every answer selection

### Backend Agent
- All Supabase queries use server client (not browser client) in API routes
- Check RLS policies cover all access patterns
- Verify no N+1 query patterns
- Check error responses return proper HTTP status codes
- Validate Gemini API error handling (rate limits, empty responses, invalid JSON)
- Verify leaderboard uses materialized view (not raw query on attempts)
- Verify all queries filter soft-deleted records (is_active = true / deleted_at IS NULL)

---

## 📞 Project Context

- **Institute:** PyVerse Academy, Cooch Behar, West Bengal
- **Target Students:** Classes 6–12 (CBSE, ICSE, WBBSE)
- **Subjects:** AI, ML, Python, Math, Science, Java, IT/CS
- **Domain (prod):** pyverse.in (purchased on Hostinger, hosted on Vercel)
- **Dev URL:** Vercel auto-generated preview URLs
- **Primary Language:** English UI, Hindi/Hinglish support in AI generation
- **Architecture Decisions:** See PyVerse_ADR_v1.docx for full rationale

---

*Last updated: March 2026*
*Architecture decisions finalized: ADR v1.0 (March 2026)*
*Maintain this file as the project evolves.*
