# Warranty Platform — Frontend Deployment

This is the **Next.js 14** frontend for the Warranty Intelligence Platform, designed to be deployed on **Vercel**.

## Features

- **Login** — Role-based authentication (Admin, Reviewer, User)
- **Upload** — Drag-and-drop PDF upload with progress tracking
- **Documents** — Document listing with status badges and pipeline visualization
- **Review** — Multi-step review workflow with metadata editing
- **Chat** — AI-powered query sessions with confidence scoring and evidence display
- **Dashboard** — Analytics overview with stats and charts

## Deploy to Vercel

1. Push this folder to a GitHub repository (or use a monorepo with root directory configured)
2. Connect the repo to [Vercel](https://vercel.com)
3. Set the **Root Directory** to `Deployed/frontend-deploy` (if using the monorepo)
4. Add the following environment variables in **Settings > Environment Variables**:

   | Variable | Value | Purpose |
   |---|---|---|
   | `NEXT_PUBLIC_API_URL` | `/api` | Makes browser calls relative — proxied by Vercel (fixes HTTPS→HTTP Mixed Content) |
   | `NEXT_PUBLIC_BACKEND_URL` | `http://YOUR_EC2_IP:3001` | Real EC2 address used by `next.config.js` rewrites (server-side only, never sent to browser) |

   > **Why two variables?** The browser can only make HTTPS calls from a Vercel-hosted site. Setting `NEXT_PUBLIC_API_URL=/api` makes all API calls go to `https://your-app.vercel.app/api/...`, which Vercel's edge network then proxies to your EC2 HTTP backend — bypassing the Mixed Content restriction entirely.

5. Deploy

## Local Development

```bash
# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local
# Edit .env.local with your backend URL
nano .env.local

# Start dev server
npm run dev
```

The app will be available at `http://localhost:3000`.

## Demo Credentials

| Role | Email | Password |
|---|---|---|
| Admin | `admin@demo.com` | `admin123` |
| Reviewer | `reviewer@demo.com` | `reviewer123` |
| User | `user@demo.com` | `user123` |

## Tech Stack

- **Next.js 14** (App Router)
- **TypeScript**
- **Tailwind CSS**
- **React Hooks** for state management

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── layout.tsx          # Root layout
│   ├── page.tsx            # Login page
│   ├── globals.css         # Global styles
│   └── (dashboard)/        # Dashboard route group
│       ├── layout.tsx      # Dashboard layout (sidebar + topbar)
│       ├── dashboard/      # Analytics dashboard
│       ├── upload/         # PDF upload page
│       ├── documents/      # Document listing + detail
│       ├── review/         # Review listing + detail
│       └── chat/           # Chat sessions
├── components/             # Reusable UI components
├── hooks/                  # Custom React hooks
└── lib/                    # API client, auth helpers, types
```
