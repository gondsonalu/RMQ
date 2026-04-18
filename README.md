# 🎓 ReadyMadeQuiz v2.0 — Complete SaaS Exam Platform

**Full-stack SaaS with Next.js 14 + Express + MongoDB**
✅ Build: 36 pages, 0 errors | ✅ Backend: 26 files, 0 errors

---

## 🚀 Quick Start (3 commands)

```bash
# 1. Backend
cd backend && npm install
cp .env.example .env        # Edit: set MONGODB_URI, JWT_SECRET, JWT_REFRESH_SECRET
npm run seed                # Seeds sample data
npm run dev                 # → http://localhost:5000

# 2. Frontend (new terminal)
cd frontend && npm install
npm run dev                 # → http://localhost:3000
```

**Seeded credentials:**
| Role | Email | Password |
|------|-------|----------|
| Super Admin | admin@readymadequiz.com | Admin@123 |
| Student | student@example.com | Student@123 |

**Admin panel:** `http://localhost:3000/secure-admin-portal-xyz`

---

## 🔑 Environment Variables

### `backend/.env` (3 required for local dev)

```env
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/readymadequiz
JWT_SECRET=any_64_char_random_string
JWT_REFRESH_SECRET=different_64_char_string
# All others optional — see .env.example for full list
```

### `frontend/.env.local` (pre-configured, works out-of-box)

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api    # already set
NEXT_PUBLIC_SITE_URL=http://localhost:3000        # already set
```

---

## 🆕 What's New in v2.0

### 🔐 4-Tier Role System
| Role | Access |
|------|--------|
| `user` | Normal user dashboard |
| `support` | Admin panel, read-only |
| `content_manager` | Questions + Quizzes |
| `admin` | Full admin access |
| `super_admin` | Everything + user roles |

Change a user's role via Admin Panel → Users → Role button

### ❓ Professional Question Bank
- Mandatory classification: Exam → Subject → Topic → Difficulty
- Smart topic dropdowns (auto-populates based on subject)
- 5 question types: MCQ, Multi-select, True/False, Integer, Image-Based
- Image upload for questions AND each option
- PYQ flagging with year
- Duplicate detection on save
- Accuracy tracking per question

### 📥 Bulk Upload System
- **CSV, XLSX, Excel, JSON** all supported
- Downloadable sample templates (3 formats)
- Row-level error reporting
- Duplicate detection
- Progress bar
- Required columns: `exam, subject, topic, question, optionA-D, correctAnswer, difficulty`

### 🎲 Shuffle System
- Random question order per user
- Random option order per question (configurable per quiz)
- Auto-generate quiz from question bank with difficulty mix (30% easy / 50% medium / 20% hard)

### 🖼 Image Question Support
- Upload images with questions (stored in `/uploads/`)
- Per-option images for image-based MCQs
- Mobile-responsive image display
- URL or file upload

### 📊 Enhanced Admin Analytics
- Questions by exam (bar chart)
- Questions by subject (pie chart)
- Hardest questions table (lowest accuracy)
- Revenue + signup charts on dashboard

### ⚡ Performance
- `lean()` on all read queries
- Compound MongoDB indexes on all hot paths
- Debounced search inputs
- Next.js production compression
- Skeleton loaders everywhere
- Pagination on all lists

---

## 📂 Full Structure

```
readymadequiz/
├── backend/
│   ├── middleware/auth.js      4-tier role auth
│   ├── models/
│   │   ├── User.js             Extended roles + attemptedQuestions
│   │   ├── Quiz.js             Shuffle config + image fields + autoGenerate
│   │   ├── Result.js
│   │   └── Payment.js
│   ├── routes/
│   │   ├── admin.js            Full admin CRUD + bulk upload + analytics
│   │   ├── quizzes.js          Shuffle delivery + image questions
│   │   └── … (13 more)
│   ├── utils/seed.js           Seeds super_admin + sample quizzes
│   └── .env.example            All 13 variables documented
│
└── frontend/
    ├── pages/
    │   ├── secure-admin-portal-xyz/index.js   937-line CMS with:
    │   │   ├── Dashboard (charts, stats, recent activity)
    │   │   ├── Question Bank (filter, search, add/edit/delete)
    │   │   ├── Bulk Upload (CSV/XLSX/JSON + templates + error report)
    │   │   ├── Quiz Manager (create/edit + auto-generate)
    │   │   ├── User Manager (roles, status, plan)
    │   │   ├── Payments (history table)
    │   │   ├── Coupons (create/list)
    │   │   └── Analytics (question stats)
    │   └── … (35 user-facing pages)
    ├── lib/api.js              + updateUserRole + bulkUpload
    └── … (components, styles)
```

---

## 📥 Bulk Upload CSV Format

```csv
exam,subject,topic,question,optionA,optionB,optionC,optionD,correctAnswer,explanation,difficulty,marks,negative_marks,tags,imageURL,is_pyq,year,type
SSC CGL,Reasoning,Coding Decoding,If A=1 B=2 then CAT=?,3+1+20,26,6+1+20,can't say,c,"CAT = 3+1+20 = 24",medium,1,0.25,reasoning|coding,,false,,mcq
```

**Download templates:** Admin Panel → Bulk Upload → Download Template (CSV/XLSX/JSON)

---

## 🚢 Deploy to Production

```bash
# Frontend → Vercel
cd frontend && npx vercel --prod
# Set env: NEXT_PUBLIC_API_URL=https://your-backend.onrender.com/api

# Backend → Render
# Root: backend | Build: npm install | Start: node server.js
# Add all env vars from .env.example
```
