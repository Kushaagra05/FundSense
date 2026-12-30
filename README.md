# FundSense

AI-assisted mutual fund analyzer for Indian investors. Search any Indian mutual fund, see its NAV and returns, compare funds, plan SIPs, estimate tax, track a portfolio and ask an AI questions about a fund, with explanations in Hinglish.

**Live demo:** https://fundsense-app.vercel.app

> FundSense is a research and learning tool. You cannot buy or sell mutual funds through it.

---

## Features

**Fund research**
- Live fund search across the Indian mutual fund database
- Fund detail page with current NAV, 1-day change, 1M / 6M / 1Y returns and 3Y CAGR
- Risk label based on the fund's name and category
- Share button (native share sheet on mobile, copy link on desktop)
- Add or remove the fund from your watchlist

**AI fund chat**
- Ask questions about a specific fund
- Answers are short, bullet-style and in Hinglish
- Powered by the OpenAI API through a server-side Next.js route, so the API key is never exposed to the browser

**Compare**
- Side-by-side comparison of two funds with a verdict

**Calculators**
- SIP calculator with year-by-year breakdown
- Optional: pick a fund and use its actual historical return (3Y CAGR, falling back to 1Y) as the expected return
- Tax calculator for equity and debt funds (STCG / LTCG) with a plain-language explanation

**Risk quiz**
- 7-question investor profile quiz with a progress indicator
- Result explained in Hinglish
- Personalised fund-category recommendation based on your monthly SIP budget, with fund suggestions pulled from the fund database

**Portfolio and watchlist** (requires login for cloud sync)
- Simple mode (amount + date, historical NAV fetched automatically) and Advanced mode (units + purchase NAV)
- Live current value and gain/loss per holding
- Portfolio Health Score out of 100 with feedback
- "Should I Exit?" AI verdict per holding
- Watchlist with live NAV, 1Y return and 3Y CAGR
- Weekly watchlist summary (cached in the browser's localStorage for 7 days)
- Guests can use the portfolio and watchlist with browser localStorage; logged-in users get them saved in Supabase

**Other**
- Email/password login and Google Sign-in (Supabase Auth)
- Market ticker for Nifty 50 and Sensex (data may be delayed)
- Responsive layout with a mobile hamburger menu
- Tooltips explaining terms such as NAV, units and CAGR
- Loading skeletons, custom 404 page, footer disclaimer, SEO metadata

---

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | Next.js (App Router), React, TypeScript |
| Styling | Tailwind CSS |
| Auth and database | Supabase (Auth, PostgreSQL, Row Level Security) |
| AI | OpenAI API |
| Fund data | [MFAPI.in](https://www.mfapi.in) (free, community-run API based on AMFI data) |
| Market data | Yahoo Finance (unofficial endpoint, via a server-side API route) |
| Hosting | Vercel |

---

## Project structure

```
.
├── fundsense-app/          # The Next.js application
│   └── src/
│       ├── app/
│       │   ├── page.tsx            # Home / search
│       │   ├── fund/[code]/        # Fund detail
│       │   ├── compare/            # Fund comparison
│       │   ├── sip/                # SIP + tax calculators
│       │   ├── quiz/               # Risk quiz + recommendations
│       │   ├── portfolio/          # Portfolio, health score, watchlist
│       │   ├── auth/               # Login / signup / OAuth callback
│       │   └── api/
│       │       ├── fund-chat/      # AI chat route
│       │       └── market-data/    # Market ticker route
│       ├── components/             # Navbar, Footer, FundChatWidget, Tooltip
│       └── lib/supabase.ts         # Supabase client
└── *.html                  # Early static prototypes (legacy, kept for reference)
```

---

## Getting started

### Prerequisites
- Node.js 18 or newer
- A [Supabase](https://supabase.com) project
- An [OpenAI](https://platform.openai.com) API key

### 1. Clone and install

```bash
git clone https://github.com/Kushaagra05/FundSense.git
cd FundSense/fundsense-app
npm install
```

### 2. Environment variables

Create `fundsense-app/.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
OPENAI_API_KEY=your-openai-api-key
```

Never commit `.env.local`.

### 3. Database setup

Run in the Supabase SQL Editor:

```sql
create table portfolios (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id),
  code int8,
  name text,
  units float8,
  buy_nav float8,
  date text,
  created_at timestamptz default now()
);

create table watchlist (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id),
  code int8,
  name text,
  created_at timestamptz default now()
);

alter table portfolios enable row level security;
alter table watchlist enable row level security;

-- Users can only access their own rows
create policy "own portfolios select" on portfolios for select using (auth.uid() = user_id);
create policy "own portfolios insert" on portfolios for insert with check (auth.uid() = user_id);
create policy "own portfolios update" on portfolios for update using (auth.uid() = user_id);
create policy "own portfolios delete" on portfolios for delete using (auth.uid() = user_id);

create policy "own watchlist select" on watchlist for select using (auth.uid() = user_id);
create policy "own watchlist insert" on watchlist for insert with check (auth.uid() = user_id);
create policy "own watchlist update" on watchlist for update using (auth.uid() = user_id);
create policy "own watchlist delete" on watchlist for delete using (auth.uid() = user_id);
```

### 4. Google Sign-in (optional)

Enable the Google provider in Supabase (Authentication, then Providers), add your Google OAuth Client ID and Secret, and add Supabase's callback URL to the authorized redirect URIs in Google Cloud Console.

### 5. Run

```bash
npm run dev
```

Open http://localhost:3000.

---

## Limitations

- **Not an investing platform.** FundSense cannot place orders or connect to brokers.
- **Not financial advice.** FundSense is not a SEBI-registered advisor. AI responses can be wrong or incomplete; verify before making decisions.
- **Depends on MFAPI.in**, a free third-party service with no uptime guarantee. When it is down, fund data will not load.
- **Market ticker is unofficial and may be delayed.**
- Risk labels and red-flag style checks are simple name- and return-based heuristics, not formal risk ratings.

---

## Data sources

- Fund NAV data: [MFAPI.in](https://www.mfapi.in)
- Market indices: Yahoo Finance

## Author

Built by [Kushaagra Mishra](https://github.com/Kushaagra05).
