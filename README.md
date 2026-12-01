# FitCheck Platform

**Official FYP Title:** FitCheck: Gamified AI Fashion Styling System  
**Group ID:** `F26-SE-04` (Sr. # `SE-42`)  
**Institution:** Faculty of Information Technology & Computer Science (FoIT&CS), University of Central Punjab (UCP)

---

## Project Overview

FitCheck is an anthropometric, fit-calibrated virtual styling and AI live-mirror platform tailored for Pakistani fashion and apparel. Rather than functioning as an abstract dress-up simulation, FitCheck combines customer body measurements, ControlNet + Stable Diffusion humanized avatar synthesis, 33-point MediaPipe Pose live camera overlays, OpenAI aesthetic harmony critiques, partner brand dimensional size charts, and real-time Socket.io community challenge voting.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js, React, Tailwind CSS |
| **Backend** | Node.js, Express.js, Socket.io, BullMQ |
| **Database & Cache** | PostgreSQL, Redis, Cloudinary CDN |
| **AI & Computer Vision** | Replicate (ControlNet + Stable Diffusion), MediaPipe Pose (33-point), OpenAI API |
| **Testing & CI** | Jest, Mocha/Chai, PyTest, GitHub Actions |

---

## Repository Folder Structure

```text
FitCheck-Platform/
├── .github/
│   ├── workflows/                  # Automated Pos/Neg CI test & lint pipelines
│   └── PULL_REQUEST_TEMPLATE.md    # Mandatory US-xx + TC-xx PR checklist
├── frontend/
│   ├── public/assets/              # Static branding assets and garment placeholders
│   ├── src/
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   │   ├── login/          # User authentication route (US-02)
│   │   │   │   └── register/       # User registration route (US-01)
│   │   │   ├── anthropometric-avatar/ # Body measurement input & avatar studio (US-03)
│   │   │   ├── catalogue/          # Pakistani designer catalogue & size matrices (US-04)
│   │   │   ├── studio/             # Fit-calibrated layering & live camera mirror (US-05, US-08)
│   │   │   ├── wardrobe/           # Digital wardrobe & outbound shop links (US-10)
│   │   │   ├── challenges/         # Daily cultural styling challenges (US-06)
│   │   │   ├── voting/             # Real-time Socket.io voting & XP leaderboard (US-07, US-09)
│   │   │   └── admin/              # Brand catalogue & moderation dashboard (US-11)
│   │   ├── components/
│   │   │   ├── ui/                 # Shared reusable interface primitives
│   │   │   ├── auth/               # Login & registration form components
│   │   │   ├── avatar/             # Anthropometric sliders & avatar preview UI
│   │   │   └── studio/             # Outfit canvas & MediaPipe mirror controls
│   │   ├── hooks/                  # Custom React hooks
│   │   ├── lib/                    # API client and ease/fit calculation utilities
│   │   └── store/                  # Client state management
│   └── tests/                      # Frontend component & UI unit tests (US-12)
├── backend/
│   ├── src/
│   │   ├── config/                 # Database, Redis, JWT, and environment configuration
│   │   ├── controllers/            # Express route controllers
│   │   ├── jobs/                   # BullMQ avatar queue workers & daily challenge schedulers
│   │   ├── middleware/             # Auth guards, rate limiting, and error handlers
│   │   ├── routes/                 # REST API route definitions
│   │   ├── services/               # Business logic and external AI/CDN adapters
│   │   ├── sockets/                # Socket.io challenge voting & leaderboard rooms
│   │   └── validators/             # Strict Zod request & size-matrix schemas
│   └── tests/                      # Backend Jest/Mocha Pos & Neg test suites (US-12)
├── database/
│   ├── migrations/                 # PostgreSQL relational schema migrations
│   └── seeds/                      # Verified brand size charts and challenge seeds
├── ai-services/
│   ├── controlnet-avatar/          # Humanized anthropometric avatar synthesis pipeline
│   ├── pose-mirror/                # 33-landmark MediaPipe Pose real-time overlay utilities
│   └── style-harmony/              # OpenAI body-archetype & color harmony critic
├── docs/                           # Architecture notes and API specifications
├── .env.example                    # Safe environment variable template
└── .gitignore                      # Ignores dependencies, build output, and .env secrets
```

---

## GitFlow Branching & Rulesets

This repository follows a protected dual-branch **GitFlow** workflow:

1. **`main`**: Production/milestone-ready branch protected by the **`protect-main`** ruleset (direct pushes blocked; requires approved release Pull Request from `develop`).
2. **`develop`**: Active integration branch protected by the **`protect-develop`** ruleset where sprint stories are integrated and verified.
3. **`feature/US-xx-short-name`**: Feature branches cut from `develop` (one branch per User Story `US-01`..`US-12`), merged back into `develop` via reviewed Pull Requests using [PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md).

---

## Development Team (`F26-SE-04`)

| Roll Number | Member | Role |
| :--- | :--- | :--- |
| `L1F23BSSE0131` | **Aqib Ali** | Scrum Master & Full-Stack Developer |
| `L1F23BSSE0071` | **Faran Ashiq** | Backend & AI Integration Developer |
| `L1F23BSSE0164` | **Zoha Bajwa** | Frontend & UI/UX Developer |
| `L1F23BSSE0085` | **Abdul Rehman** | QA & Database Developer |
