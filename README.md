# CGPA Pulse ⚡

> **The smartest way to track, predict, and own your academic journey — built for MRSPTU Bathinda students, by one of them.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-cgpa--pulse.vercel.app-7c3aed?style=for-the-badge&logo=vercel)](https://cgpa-pulse.vercel.app)
[![Backend](https://img.shields.io/badge/Backend-Render-46E3B7?style=for-the-badge&logo=render)](https://cgpa-pulse-backend.onrender.com)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![PWA Ready](https://img.shields.io/badge/PWA-Installable-5A0FC8?style=for-the-badge&logo=pwa)](https://cgpa-pulse.vercel.app)

---

## What Is This?

Every MRSPTU student has been there — results drop, and you're frantically punching numbers into a calculator trying to figure out if your CGPA went up or down. Spreadsheets. WhatsApp forwards. Manual arithmetic at 2am.

**CGPA Pulse eliminates all of that.**

It's a full-stack progressive web app where MRSPTU students enter their internal and external marks, see a live SGPA preview as they type, track their cumulative CGPA, predict what they need to hit a target, and see where they stand on a leaderboard — all from their phone, installed like a native app.

It supports **two grading systems** because MRSPTU runs two: the B.Tech scheme for **Engineering** and the PCI/UGC-CBCS scheme for **Pharmacy** (B.Pharm, Pharm.D, M.Pharm). The calculator, grade table, predictor and target tools all switch automatically based on your programme.

---

## Features

### Programmes Supported

On first launch you pick a department, then land straight in your programme's calculator.

| Department | Programmes | Units | Grading scheme |
|------------|-----------|-------|----------------|
| **Engineering** | CSE, CSE (AI & ML), ECE, EE, ME, Civil, Textile | 8 semesters | B.Tech (A+ to F) |
| **University Departments → Pharmacy** | B.Pharm | 8 semesters | PCI (O to F) |
| | Pharm.D | 5 academic years | PCI (O to F) |
| | M.Pharm | 4 semesters | PCI (O to F) |

Branch codes used internally: `CSE`, `AIML`, `ECE`, `EE`, `ME`, `CIVIL`, `TE`, `BPHARM`, `PHARMD`, `MPHARM`.

Switching department later is one tap — a hint banner after the switch tells you exactly where the programme switcher lives on laptop (branch button in the second bar) and on mobile (initials avatar → *Current Branch / Programme*).

### Core Calculator Engine
- **Live SGPA preview** — updates as you type each mark, before you save
- **Scheme-aware mark limits** — input boxes enforce the correct internal/external maximum per subject type, per programme
- **Partial save detection** — unfilled subjects are flagged and SGPA is shown as an estimate with a `~` prefix
- **Quick SGPA entry** — already know your SGPA? Skip mark entry with ⚡ Quick SGPA
- **Delete records** — remove any semester's data cleanly

### Subject Customisation
- **Hide subjects** — drop obsolete subjects from the SGPA calculation
- **Add subjects** — custom subjects with their own credits and type (pharmacy offers the full set of pharmacy subject types)
- **Elective picker** — dropdown of official electives per branch, plus a free-text "Other"
- Everything persists in the database across sessions

### CGPA Predictor & Target
- **Target CGPA calculator** — enter a goal, get the average SGPA needed across remaining semesters (or years, for Pharm.D)
- **Grade predictor** — enter internal marks, see the external marks needed for each grade; the target grade highlights the *minimum* grade that gets you there, not always the top one
- **Credit-aware** — hidden and custom subjects are reflected in every calculation

### Leaderboard
- **Automatic** — save your first semester and you appear on the board. There is no opt-in step and no opt-out
- **Overall tab** — everyone, with filter pills for each programme
- **My Branch tab** — only students in your own programme
- Medal rankings (🥇🥈🥉), branch badges, CGPA colour coding, and your own rank highlighted
- The board is fetched lazily when you open the tab, so it never slows down app load

### Backlogs Tracker
- Mark any subject as a backlog from the marks panel
- Dedicated Backlogs tab across all semesters, with a ⚠ badge in the navigation

### Mobile-First UX
- **Hybrid marks layout** — subject grid on top, sticky input dock at the bottom; tap a subject to load it into the dock
- **← Prev / Next →** with Enter-key flow from internal to external to next subject
- **Bottom tab bar** (mobile only) with four core tabs plus a "More" sheet
- **Installable PWA** — add to home screen, with an iOS-specific guide and a gentle install prompt
- 16px mark inputs so iOS Safari doesn't zoom on focus

### Authentication
- **Google OAuth only** — no passwords
- **Sliding 30-day session** — the refresh token rotates on every use, so active users are never logged out; inactive users expire after 30 days
- **Instant restore** — a local flag lets returning users skip straight to a session restore (access cookie first, refresh cookie as fallback) while first-time visitors see the login page with no spinner
- **Onboarding** — four steps: username → branch/programme → current semester/year → quick guide

### Developer Identity
- Terminal boot sequence on the login page, floating grade cards background
- **[ Developer Console ]** About modal with tech stack, GitHub and LinkedIn links

---

## Grading Systems

### Engineering — MRSPTU B.Tech

Grade is looked up from **total marks out of 100**.

| Marks | Grade | Points |
|-------|-------|--------|
| 91–100 | A+ | 10 |
| 81–90 | A | 9 |
| 71–80 | B+ | 8 |
| 61–70 | B | 7 |
| 51–60 | C | 6 |
| 46–50 | D | 5 |
| 40–45 | E | 4 |
| Below 40 | F | 0 |

| Subject type | Internal | External | Total |
|--------------|----------|----------|-------|
| Theory | 40 | 60 | 100 |
| Lab / Practical / Training | 60 | 40 | 100 |

### Pharmacy — PCI / UGC-CBCS

Grade is looked up from the **percentage of the subject's own total marks**, so a practical out of 50 and a theory paper out of 100 are graded on the same scale. There is no A+, B+, E or separate D band.

| Percentage | Grade | Points |
|------------|-------|--------|
| 90–100% | O | 10 |
| 80–89% | A | 9 |
| 70–79% | B | 8 |
| 60–69% | C | 7 |
| 50–59% | D | 6 |
| Below 50% | F | 0 |

| Subject type | Internal | External | Total |
|--------------|----------|----------|-------|
| Theory (standard) | 25 | 75 | 100 |
| Practical (standard) | 15 | 35 | 50 |
| NUE theory (Communication Skills, Remedial Biology) | 15 | 35 | 50 |
| NUE theory (Computer Applications, Environmental Sciences) | 25 | 50 | 75 |
| NUE practical | 10 | 15 | 25 |
| Practice School (B.Pharm Sem 7) | 25 | 125 | 150 |
| Project Work (B.Pharm Sem 8) | 0 | 150 | 150 |

> **NUE** = Non-University Examination, assessed internally by the college. Its marks still count towards SGPA.

PCI's pass rule is **at least 50% in theory and at least 50% in practical, separately**. The Grade Table page explains this rule; the calculator itself grades each subject independently.

### Formulas (both schemes)

```
SGPA = Σ(Grade Points × Credits) ÷ Σ(Credits of all subjects in the semester)
CGPA = Σ(SGPA × Semester Credits) ÷ Σ(Credits of all saved semesters)
Percentage = CGPA × 10
```

Unfilled subjects contribute 0 grade points but their credits still count in the SGPA denominator. Hidden subjects are excluded from both sides; custom subjects are included with their credits.

> **Data accuracy:** B.Pharm subject codes follow the PCI B.Pharm CBCS syllabus. Pharm.D follows the MRSPTU 2016-batch syllabus. M.Pharm uses a representative Pharmaceutics-stream structure, since M.Pharm subjects vary by specialisation. If your syllabus differs, use **Customise Subjects**, or open an issue / PR.

---

## Tech Stack

### Frontend
```
React 18             — UI with hooks, context, lazy-loaded pages
Vite                 — build tool, HMR, code splitting
@react-oauth/google  — Google sign-in
React Hot Toast      — notifications
Axios                — API client with response-envelope interceptor
PWA (manifest + SW)  — installable, offline-capable
CSS variables        — instant theme switching
```

### Backend
```
Node.js + Express      — REST API
MongoDB + Mongoose     — database with compound indexes
JWT (httpOnly cookies) — access + rotating refresh tokens
Helmet                 — security headers
express-rate-limit     — brute-force protection
express-mongo-sanitize — NoSQL injection protection
Joi                    — request validation
Winston + Morgan       — logging
```

### Infrastructure
```
Vercel         — frontend hosting
Render         — backend hosting
MongoDB Atlas  — managed database
cron-job.org   — keeps Render warm
```

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                   Vercel (Frontend)                      │
│                                                          │
│  AuthContext ─► ThemeContext ─► AppDataContext           │
│       │                              │                   │
│  Google OAuth                  faculty · branch · scheme │
│  session restore               marks · hist · leaderboard│
│                                                          │
│  DepartmentPicker ─► BranchSelect ─► Calculator + tabs   │
└──────────────────────────┬───────────────────────────────┘
                           │  HTTPS · httpOnly cookies
┌──────────────────────────▼───────────────────────────────┐
│                   Render (Backend)                       │
│                                                          │
│  /health            — keep-warm ping                     │
│  /api/auth          — Google sign-in, refresh, me, logout│
│  /api/user          — profile, branch, username, sem     │
│  /api/semesters     — marks, quick SGPA, backlogs, etc.  │
│  /api/leaderboard   — ranked entries, branch filters     │
│                                                          │
│  Helmet · CORS · mongoSanitize · rate limits · Joi       │
└──────────────────────────┬───────────────────────────────┘
                           │  Mongoose
┌──────────────────────────▼───────────────────────────────┐
│                    MongoDB Atlas                         │
│  users · semesterdatas · leaderboards                    │
└──────────────────────────────────────────────────────────┘
```

### How the two grading schemes stay separate

Every programme carries a `scheme` (`"engineering"` or `"pharmacy"`). `AppDataContext` exposes the current `faculty` and `scheme`, and everything downstream reads them:

- `getMaxMarks(type, scheme)` decides the input limits
- `getGrade(total, scheme, maxTotal)` picks the grade table and converts to a percentage where needed
- `calcSGPA`, `getPredictorBreakdown` and `calcTarget` all take the scheme
- The Grade Table, Calculator, Predictor, History and Target pages render faculty-appropriate labels ("Year 1" vs "Sem 1", correct mark structures)

---

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB Atlas account (free tier works)
- Google Cloud Console project with OAuth 2.0 credentials

### Clone & Install

```bash
git clone https://github.com/KhushneetKaur/cgpa-pulse.git
cd cgpa-pulse

cd frontend && npm install
cd ../backend && npm install
```

### Environment Variables

**`frontend/.env`**
```env
VITE_API_URL=http://localhost:5000/api
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```

**`backend/.env`**
```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://user:pass@cluster.mongodb.net/cgpa-pulse
JWT_SECRET=your_64_char_hex_secret
JWT_ACCESS_EXPIRES=15m
JWT_REFRESH_EXPIRES=30d
CLIENT_URL=http://localhost:5173
COOKIE_SAMESITE=lax
GOOGLE_CLIENT_ID=your_google_client_id
```

### Run Locally

```bash
# Terminal 1 — backend
cd backend && npm run dev

# Terminal 2 — frontend
cd frontend && npm run dev
```

Frontend: `http://localhost:5173` · Backend: `http://localhost:5000`

---

## Project Structure

```
cgpa-pulse/
├── frontend/
│   ├── public/                 # manifest.json, sw.js, icons
│   └── src/
│       ├── components/         # NavBar, BottomTabBar, SubjectRow, MobileMarksPanel,
│       │                       # BranchSelect, BranchHintBanner, modals, install prompts
│       ├── context/            # AuthContext, ThemeContext, AppDataContext
│       ├── data/
│       │   ├── branches.js           # Engineering branches + subjects
│       │   ├── pharmacyBranches.js   # B.Pharm, Pharm.D, M.Pharm + electives
│       │   ├── gradeTable.js         # Both grade tables + scheme-aware helpers
│       │   └── electiveOptions.js
│       ├── hooks/              # usePWAInstall, usePredictor
│       ├── pages/              # Calculator, History, Target, Predictor, Backlogs,
│       │   │                   # Leaderboard, GradeTable, DepartmentPicker
│       │   └── login/          # Login flow, terminal, About
│       ├── services/           # Axios layers: auth, user, semester, leaderboard
│       └── utils/              # calculations.js, constants
│
└── backend/
    └── src/
        ├── config/             # db, env validation, logger
        ├── controllers/        # auth, user, semester, leaderboard
        ├── middleware/         # auth, rate limit, validation, error handler
        ├── models/             # User, SemesterData, Leaderboard
        ├── routes/             # auth, user, semesters, leaderboard
        ├── services/           # auth, semester, leaderboard business logic
        └── utils/              # ApiError, ApiResponse, Joi validators
```

---

## API Reference

All responses use the envelope `{ success, statusCode, message, data }`.

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/google` | Verify Google token, sign in or create account |
| GET | `/api/auth/me` | Current user |
| POST | `/api/auth/refresh` | Rotate access and refresh tokens |
| POST | `/api/auth/logout` | Clear cookies |

### User
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/user/profile` | Get profile |
| PUT | `/api/user/branch` | Set branch (faculty is derived server-side) |
| PUT | `/api/user/faculty` | Set faculty |
| PUT | `/api/user/username` | Change username (30-day cooldown) |
| GET | `/api/user/check-username` | Availability check with suggestions |
| PUT | `/api/user/current-sem` | Set current semester / year |
| POST | `/api/user/app-install` | Record a PWA install |

### Semesters
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/semesters/:branch` | All semesters + CGPA |
| POST | `/api/semesters/:branch/:sem` | Save detailed marks |
| POST | `/api/semesters/:branch/:sem/quick` | Save quick SGPA |
| DELETE | `/api/semesters/:branch/:sem` | Delete a semester |
| PUT | `/api/semesters/:branch/:sem/backlog` | Toggle backlog |
| PUT | `/api/semesters/:branch/:sem/elective` | Set elective name |
| POST | `/api/semesters/:branch/:sem/custom-subjects` | Add custom subject |
| DELETE | `/api/semesters/:branch/:sem/custom-subjects/:code` | Remove custom subject |
| PATCH | `/api/semesters/:branch/:sem/subjects/:code/visibility` | Hide / restore subject |

Saving, quick-saving or deleting a semester also refreshes the user's leaderboard entry.

### Leaderboard
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/leaderboard?branch=&faculty=&limit=` | Ranked entries. `branch` defaults to `ALL`, `limit` defaults to 50 (max 100) |

---

## Security

- **httpOnly JWT cookies** — tokens are never readable from JavaScript
- **`SameSite=None; Secure`** in production, cookies scoped to `path=/` so logout reliably clears them
- **Refresh-token rotation** — every refresh issues a new token
- **Google token verification** — tokens are validated against Google's `userinfo` endpoint, never trusted from the client
- **Helmet** security headers, strict **CORS** allow-list
- **Rate limiting** — separate limiters for auth, reads and writes
- **Joi validation** on every body and query; branch codes validated against a central registry
- **express-mongo-sanitize** against NoSQL operator injection
- **30-day username cooldown**, enforced server-side

---

## Performance

- Pages are **lazy-loaded** and code-split
- The leaderboard is **fetched only when its tab opens**, not during app load
- A **non-blocking `/health` ping** wakes Render while the session restores in parallel
- A cron job pings `/health` every 10 minutes to avoid cold starts
- Theme variables are applied synchronously so dark/light switching has no lag
- Heavy components are memoised, with stable callbacks on list items

---

## Adding a New Programme

The branch registry is designed to grow. To add one (say, BCA):

1. **Data** — create a `bcaBranches.js` shaped like `pharmacyBranches.js`: `name`, `short`, `color`, `scheme`, `semLabel`, `semesters → subjects[]` with `code`, `name`, `type`, `credits`
2. **Grading** — if it has a new scheme or subject types, extend `getMaxMarks` and `getGrade` in `gradeTable.js`
3. **Backend validation** — add the codes to the branch arrays in `utils/validators.js`, plus any new subject types and the faculty to `VALID_FACULTIES`
4. **Frontend wiring** — register the data in `AppDataContext` (`getBranchData`, `inferFaculty`, `setBranch`), then add the department card and default branch in `DepartmentPickerPage`
5. **Faculty-aware views** — check pages that branch on `faculty` (NavBar, BranchSelect, Customise modal, Calculator, Leaderboard filters)

The `User`, `SemesterData` and `Leaderboard` models deliberately have no `enum` on `branch`, so new programmes need no database migration.

---

## Deployment

### Frontend → Vercel
```bash
# Environment variables in the Vercel dashboard:
VITE_API_URL=https://your-backend.onrender.com/api
VITE_GOOGLE_CLIENT_ID=your_google_client_id

vercel --prod
```

### Backend → Render
```
PORT=10000
NODE_ENV=production
MONGO_URI=mongodb+srv://...
JWT_SECRET=...
JWT_ACCESS_EXPIRES=15m
JWT_REFRESH_EXPIRES=30d
CLIENT_URL=https://your-app.vercel.app
COOKIE_SAMESITE=none
GOOGLE_CLIENT_ID=...
```

**Cold-start tip:** schedule a job at `cron-job.org` to hit `https://your-backend.onrender.com/health` every 10 minutes.

---

## Roadmap

- [ ] More MRSPTU programmes: BCA, B.Sc, B.Arch, FST
- [ ] Enforce PCI's separate theory/practical pass condition in the calculator
- [ ] Notifications for result season
- [ ] Export CGPA report as PDF
- [ ] Share CGPA card as an image
- [ ] Grade-improvement suggestions based on current performance

---

## About the Developer

Built by **Khushneet Kaur** — final-year B.Tech CSE student at GZSCCET, affiliated with MRSPTU Bathinda.

This started as "I just need a quick calculator" and turned into a full-stack production app with OAuth, a PWA, two grading systems, a leaderboard, grade prediction, subject customisation, and a terminal boot sequence on the login page. That escalated quickly.

[![GitHub](https://img.shields.io/badge/GitHub-KhushneetKaur-181717?style=flat-square&logo=github)](https://github.com/KhushneetKaur)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Khushneet%20Kaur-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/khushneet)

---

## License

MIT — use it, fork it, learn from it. Just don't claim you built it.

---

<div align="center">

**Made with ✨ for every MRSPTU student who's ever calculated their CGPA by hand at 2am**

[cgpa-pulse.vercel.app](https://cgpa-pulse.vercel.app) · Not affiliated with MRSPTU · Free forever

</div>
