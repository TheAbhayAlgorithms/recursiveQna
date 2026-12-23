# RecursiveQnA

Interactive, multi-tier academic Q&A platform and threaded peer discussion ecosystem built with Next.js 16, React 19, SQLite/PostgreSQL, and Google GenAI.

Live demo: [https://recursiveqna.vercel.app](https://recursiveqna.vercel.app)

## Key Features

- **Recursive Threaded Discussions**: Questions and answers support nested discussion threads for focused academic peer review.
- **Authentication**: Supports email/password (`bcryptjs` + `jsonwebtoken`) and Google OAuth (`app/api/auth/google/`).
- **Database Support**: Works with SQLite (`better-sqlite3`) locally or PostgreSQL (`postgres`, `@supabase/supabase-js`).
- **AI & Email Integrations**: Includes `@google/genai` and `nodemailer` support.

## Tech Stack

- **Framework**: Next.js 16.3 (App Router), React 19, TypeScript
- **Database & Auth**: `better-sqlite3`, `postgres`, `@supabase/supabase-js`, `bcryptjs`, `jsonwebtoken`
- **AI & Utilities**: `@google/genai`, `nodemailer`, `lucide-react`

## Prerequisites

- Node.js 20+ and npm

## Installation & Running

```bash
git clone https://github.com/TheAbhayAlgorithms/recursiveQna.git
cd recursiveQna
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Available scripts in `package.json`:

- `npm run dev` — Start development server
- `npm run build` — Build for production
- `npm run start` — Start production server
- `npm run lint` — Run Next.js ESLint

## Environment Variables

Google OAuth variables referenced in `app/api/auth/google/`:

| Variable | Purpose |
| :--- | :--- |
| `GOOGLE_CLIENT_ID` / `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |

## Folder Structure

```text
.
├── app/            # Next.js App Router pages and API routes (auth, questions, etc.)
├── components/     # React UI components
├── lib/            # Database, auth, and helper modules
├── public/         # Static assets
├── scripts/        # Setup/utility scripts
└── middleware.ts   # Request middleware
```

## Design Decisions & Known Limitations

- **No automated test suite**: `package.json` includes `npm run lint` and `npm run build`, but no unit or E2E tests.

## Contributing

1. Fork the repository and create a feature branch.
2. Run `npm run lint` and `npm run build` before opening a pull request.
