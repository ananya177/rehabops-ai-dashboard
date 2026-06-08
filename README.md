# RehabOps AI Dashboard

A production-quality healthcare operations analytics dashboard for a fictional behavioral health / substance use disorder treatment facility. Built with Next.js 15, TypeScript, Tailwind CSS v4, Recharts, Prisma, and SQLite.

> ⚠️ **All data in this project is 100% synthetic.** No real patient information, PHI, or clinical data of any kind is present.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 15 — App Router |
| Language | TypeScript 5 |
| Styling | Tailwind CSS v4 |
| Charts | Recharts 2 |
| ORM | Prisma 5 |
| Database | SQLite (swap to PostgreSQL for production) |
| Icons | Lucide React |

---

## Project Structure

```
rehabops-ai-dashboard/
├── app/
│   ├── layout.tsx              # Root layout with sidebar
│   ├── page.tsx                # Redirects to /dashboard
│   ├── globals.css
│   ├── dashboard/page.tsx      # Main KPI dashboard
│   ├── admissions/page.tsx     # Admissions analytics
│   ├── billing/page.tsx        # Billing & revenue cycle
│   └── ai-assistant/page.tsx   # AI operational insights
├── components/
│   ├── layout/
│   │   ├── Sidebar.tsx
│   │   └── Header.tsx
│   ├── ui/
│   │   └── MetricCard.tsx
│   └── charts/
│       ├── AdmissionsChart.tsx
│       ├── OccupancyChart.tsx
│       ├── ClaimsChart.tsx
│       └── DenialRateChart.tsx
├── lib/
│   ├── syntheticData.ts        # All synthetic data generation
│   └── utils.ts
├── prisma/schema.prisma
└── scripts/seed.ts
```

---

## Getting Started

### 1. Clone & Install

```bash
git clone https://github.com/your-username/rehabops-ai-dashboard.git
cd rehabops-ai-dashboard
npm install
```

### 2. Environment Setup

Create a `.env` file:

```env
DATABASE_URL="file:./dev.db"
```

### 3. Set Up the Database

```bash
npm run db:generate   # Generate Prisma client
npm run db:push       # Push schema to SQLite
npm run db:seed       # Seed with synthetic data
```

### 4. Run Dev Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) — redirects to `/dashboard`.

---

## Pages

| Route | Description |
|-------|-------------|
| `/dashboard` | 8 KPI cards, 4 charts, recent admissions table |
| `/admissions` | Program distribution, LOS benchmarks, diagnosis breakdown, patient table |
| `/billing` | Revenue cycle, denial reasons, A/R aging, claims table |
| `/ai-assistant` | AI-generated operational insights, risks & recommendations |

---

## Synthetic Data Architecture

All data is generated deterministically in `lib/syntheticData.ts` using a seeded PRNG — no `Math.random()`, so output is reproducible.

| Entity | Count | Notes |
|--------|-------|-------|
| Patients | 80 | Seeded names, ages, programs, insurance, diagnoses |
| Billing Claims | ~240 | 1–4 per patient, seeded status/amounts |
| Monthly Admissions | 12 months | Realistic trend data |
| Occupancy Trend | 30 days | Seeded daily occupancy |

---

## HIPAA & Data Safety

1. **No real PHI** — Every name, DOB, insurance ID, and diagnosis is algorithmically generated.
2. **Deterministic** — The `seededRandom()` function uses a seed derived from loop indices only.
3. **No external calls** — No API calls to EHRs, clearinghouses, or health information systems.
4. **Clearly labeled** — Every page displays a "Synthetic Data Only" notice.
5. **Not for clinical use** — Never connect to real patient data or use for operational decisions.

---

## Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run db:generate` | Regenerate Prisma client |
| `npm run db:push` | Push schema to database |
| `npm run db:seed` | Seed synthetic records |
| `npm run db:studio` | Open Prisma Studio |

---

## License

MIT — free for portfolio, demo, or educational use.

*All patient data is synthetic. Not for clinical use.*
