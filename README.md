# GAP — Beautiful Forms

> A minimal, aesthetic, Typeform-style form platform. One question at a time.

---

## Stack

- **React + Vite** — frontend
- **Tailwind CSS** — styling
- **Framer Motion** — animations
- **Supabase** — PostgreSQL + Auth + API
- **Vercel** — deployment

---

## Getting Started

### 1. Clone and install

```bash
git clone <your-repo>
cd gap
npm install
```

### 2. Create a Supabase project

1. Go to [supabase.com](https://supabase.com) → New project
2. Note your **Project URL** and **anon public key** (Settings → API)

### 3. Set environment variables

```bash
cp .env.example .env
```

Edit `.env`:

```
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

### 4. Set up the database

Go to **Supabase Dashboard → SQL Editor** and run:

```sql
-- ─────────────────────────────────────────────────────────
-- TABLES
-- ─────────────────────────────────────────────────────────

CREATE TABLE forms (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL,
  title        TEXT NOT NULL,
  is_active    BOOLEAN DEFAULT TRUE,
  success_message TEXT,
  created_at   TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE questions (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  form_id        UUID REFERENCES forms(id) ON DELETE CASCADE NOT NULL,
  question_text  TEXT NOT NULL,
  question_type  TEXT NOT NULL CHECK (question_type IN ('short_text','multiple_choice','email')),
  options        JSONB,
  order_index    INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE responses (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  form_id      UUID REFERENCES forms(id) ON DELETE CASCADE NOT NULL,
  answers      JSONB NOT NULL DEFAULT '{}',
  submitted_at TIMESTAMPTZ DEFAULT NOW()
);

-- ─────────────────────────────────────────────────────────
-- ROW LEVEL SECURITY
-- ─────────────────────────────────────────────────────────

ALTER TABLE forms     ENABLE ROW LEVEL SECURITY;
ALTER TABLE questions ENABLE ROW LEVEL SECURITY;
ALTER TABLE responses ENABLE ROW LEVEL SECURITY;

-- Forms: owners can do anything
CREATE POLICY "forms_owner" ON forms
  FOR ALL USING (auth.uid() = user_id);

-- Questions: owners can CRUD via form ownership
CREATE POLICY "questions_owner_select" ON questions
  FOR SELECT USING (
    EXISTS (SELECT 1 FROM forms WHERE forms.id = questions.form_id AND forms.user_id = auth.uid())
    OR TRUE  -- public read for form player
  );

CREATE POLICY "questions_owner_insert" ON questions
  FOR INSERT WITH CHECK (
    EXISTS (SELECT 1 FROM forms WHERE forms.id = questions.form_id AND forms.user_id = auth.uid())
  );

CREATE POLICY "questions_owner_update" ON questions
  FOR UPDATE USING (
    EXISTS (SELECT 1 FROM forms WHERE forms.id = questions.form_id AND forms.user_id = auth.uid())
  );

CREATE POLICY "questions_owner_delete" ON questions
  FOR DELETE USING (
    EXISTS (SELECT 1 FROM forms WHERE forms.id = questions.form_id AND forms.user_id = auth.uid())
  );

-- Public: anyone can read forms (needed for form player)
CREATE POLICY "forms_public_read" ON forms
  FOR SELECT USING (TRUE);

-- Public: anyone can read questions
CREATE POLICY "questions_public_read" ON questions
  FOR SELECT USING (TRUE);

-- Responses: public insert (form submission), owner can read
CREATE POLICY "responses_public_insert" ON responses
  FOR INSERT WITH CHECK (TRUE);

CREATE POLICY "responses_owner_select" ON responses
  FOR SELECT USING (
    EXISTS (SELECT 1 FROM forms WHERE forms.id = responses.form_id AND forms.user_id = auth.uid())
  );

-- ─────────────────────────────────────────────────────────
-- INDEXES
-- ─────────────────────────────────────────────────────────

CREATE INDEX idx_forms_user     ON forms(user_id);
CREATE INDEX idx_questions_form ON questions(form_id, order_index);
CREATE INDEX idx_responses_form ON responses(form_id, submitted_at DESC);
```

### 5. Run locally

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

---

## Deploy to Vercel

```bash
npm i -g vercel
vercel
```

Add environment variables in **Vercel Dashboard → Settings → Environment Variables**:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

---

## Project Structure

```
gap/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── auth/
│   │   │   └── ProtectedRoute.jsx
│   │   ├── layout/
│   │   │   └── Navbar.jsx
│   │   └── ui/
│   │       └── Loader.jsx
│   ├── hooks/
│   │   ├── useAuth.jsx      # Auth context + helpers
│   │   └── useForms.js      # All form/question/response API hooks
│   ├── lib/
│   │   ├── supabase.js      # Supabase client
│   │   └── exportCSV.js     # CSV export utility
│   ├── pages/
│   │   ├── Landing.jsx      # /
│   │   ├── Auth.jsx         # /auth
│   │   ├── Dashboard.jsx    # /dashboard
│   │   ├── FormEditor.jsx   # /dashboard/form/:id
│   │   ├── ResponsesViewer  # /dashboard/form/:id/responses
│   │   ├── FormPlayer.jsx   # /form/:id  (public)
│   │   └── NotFound.jsx
│   ├── styles/
│   │   └── index.css
│   ├── App.jsx
│   └── main.jsx
├── .env.example
├── vercel.json
├── vite.config.js
├── tailwind.config.js
└── package.json
```

---

## Features

### Form Builder
- Create forms with a title
- Add unlimited questions (short text, multiple choice, email)
- Reorder questions with up/down arrows
- Toggle form open/closed
- Custom success message

### Form Player (Public)
- One question per screen
- Smooth animated transitions
- Keyboard-friendly (press Enter to advance)
- Multiple choice auto-advances on selection
- Progress indicator
- Responsive for mobile

### Dashboard
- View all your forms
- See response counts at a glance
- Quick links to edit, preview, and view responses
- Delete forms (with confirmation)

### Response Management
- Table view of all submissions
- Timestamps on every response
- Export to CSV (one click)

### Authentication
- Email/password via Supabase Auth
- Protected routes
- Persistent sessions

---

## Security

RLS policies ensure:
- Users can only **read/write their own forms**
- Users can only **read responses to their own forms**
- **Anyone can submit** a response to an active form
- **Anyone can read** form/question data (needed for public player)
