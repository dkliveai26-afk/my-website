# PROJECT_DOCUMENT.md — Dilkhush Kumar Portfolio + Supabase Integration

> Full backup of the project structure, architecture, source code, and admin panel.
> Last updated: June 2026

---

## 1. Directory Layout

```
workspace/
├── PROJECT_DOCUMENT.md               ← this file (full backup)
├── artifacts/
│   ├── api-server/                   ← Express API server (not used by portfolio)
│   ├── mockup-sandbox/               ← Vite component preview (design tool)
│   └── portfolio/                    ← Main portfolio website (React + Vite)
│       ├── .env                      ← VITE_SUPABASE_URL, VITE_SUPABASE_KEY, VITE_ADMIN_PASSWORD
│       ├── index.html                ← Entry HTML, favicon (profile.png), meta tags
│       ├── package.json
│       ├── tsconfig.json
│       ├── vite.config.ts
│       ├── public/
│       │   ├── profile.png           ← Avatar — used as browser tab favicon only
│       │   ├── favicon.svg
│       │   ├── opengraph.jpg
│       │   └── robots.txt
│       └── src/
│           ├── main.tsx              ← React entry point
│           ├── App.tsx               ← Router + providers (includes /admin route)
│           ├── index.css             ← Tailwind + dark theme CSS variables
│           ├── lib/
│           │   ├── supabase.ts       ← Supabase client (reads VITE_ env vars)
│           │   └── utils.ts          ← cn() class merging utility
│           ├── hooks/
│           │   ├── use-toast.ts
│           │   └── use-mobile.tsx
│           ├── pages/
│           │   ├── Home.tsx          ← Renders all sections in order
│           │   ├── Admin.tsx         ← 🔐 Secret admin dashboard (NEW)
│           │   └── not-found.tsx
│           └── components/
│               ├── Navbar.tsx
│               ├── HeroSection.tsx
│               ├── StatisticsSection.tsx
│               ├── AboutSection.tsx
│               ├── ServicesSection.tsx
│               ├── SkillsSection.tsx
│               ├── TechStackSection.tsx
│               ├── ProjectsSection.tsx
│               ├── AchievementsSection.tsx
│               ├── ExperienceSection.tsx
│               ├── TestimonialsSection.tsx
│               ├── FaqSection.tsx
│               ├── ContactSection.tsx  ← Supabase form insert
│               ├── Footer.tsx
│               ├── LoadingScreen.tsx
│               ├── WhatsAppButton.tsx
│               └── ui/               ← shadcn/ui component library
```

---

## 2. How to Access the Admin Panel

| Item | Value |
|---|---|
| **URL (dev)** | `http://localhost/admin` |
| **URL (deployed)** | `https://your-domain.replit.app/admin` |
| **Password** | `Dilkhush@2026` |

> The `/admin` route is **unlisted** — it does not appear in the Navbar or anywhere in the public site. Only someone who knows the URL can find it.

### Changing the Admin Password

**Option A — Change in `.env` file:**
```env
VITE_ADMIN_PASSWORD=YourNewPassword123
```
Then restart the dev server.

**Option B — Change in Replit Secrets/Env Vars:**
Update the `VITE_ADMIN_PASSWORD` key in Replit's shared environment variables.

**Option C — Hardcode fallback (last resort):**
In `src/pages/Admin.tsx`, line 1:
```typescript
const ADMIN_PASSWORD = import.meta.env.VITE_ADMIN_PASSWORD ?? "Dilkhush@2026";
//                                                              ^^^^^^^^^^^^^^
//                                                              change this fallback
```

### Session Persistence
Login is stored in `sessionStorage` (key: `dk_admin_auth`). It persists across page reloads within the same browser tab but clears when the tab is closed.

---

## 3. How Supabase Integration Works

### Contact Form → Supabase Flow

```
User fills form → Submit → react-hook-form validates
  → onSubmit() called
  → supabase.from("messages").insert([{ name, email, phone, message, created_at }])
  → Supabase REST API → stores row in Postgres "messages" table
  → Success: animated glassmorphism popup modal shown, form reset
  → Error: inline red error banner with Supabase error message
```

### Admin Panel → Supabase Flow

```
Admin visits /admin → enters password → sessionStorage session created
  → Dashboard mounts → fetchMessages() called
  → supabase.from("messages").select("*").order("created_at", { ascending: false })
  → Messages rendered as cards with Name, Email, Phone, Message, Timestamp

Delete flow:
  → Click Delete (first click = confirmation prompt)
  → Click "Confirm?" (second click = execute)
  → supabase.from("messages").delete().eq("id", msg.id)
  → Message removed from UI optimistically
```

### Environment Variables

| Variable | Purpose | Where set |
|---|---|---|
| `VITE_SUPABASE_URL` | Supabase project URL | `.env` + Replit shared env |
| `VITE_SUPABASE_KEY` | Supabase anon/publishable key | `.env` + Replit shared env |
| `VITE_ADMIN_PASSWORD` | Admin panel password | `.env` + Replit shared env |

> `VITE_` prefix is required — Vite only exposes env vars with this prefix to the browser bundle via `import.meta.env`.

---

## 4. Supabase Table Setup

Run this SQL in **Supabase Dashboard → SQL Editor**:

```sql
-- Create the messages table
CREATE TABLE IF NOT EXISTS messages (
  id          bigserial PRIMARY KEY,
  name        text      NOT NULL,
  email       text      NOT NULL,
  phone       text,
  message     text      NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now()
);

-- Enable Row Level Security
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;

-- Allow anonymous users to INSERT (contact form)
CREATE POLICY "Allow anon insert" ON messages
  FOR INSERT TO anon
  WITH CHECK (true);

-- Allow anonymous users to SELECT (needed for admin reads via anon key)
CREATE POLICY "Allow anon select" ON messages
  FOR SELECT TO anon
  USING (true);

-- Allow anonymous users to DELETE (needed for admin delete via anon key)
CREATE POLICY "Allow anon delete" ON messages
  FOR DELETE TO anon
  USING (true);
```

> **Note:** Since the portfolio uses the **anon/publishable** key, RLS policies grant anon access. The admin password in the frontend is the only gate. For a production hardened setup, consider using Supabase Auth or a backend API route instead.

---

## 5. Key Source Files (Full Code)

### `artifacts/portfolio/.env`

```env
VITE_SUPABASE_URL=https://bkwfyimcfgelcbxbzzkx.supabase.co
VITE_SUPABASE_KEY=sb_publishable_OIQsJBD7YqJpIRSISEdaAQ__6D37wcp
VITE_ADMIN_PASSWORD=Dilkhush@2026
```

---

### `artifacts/portfolio/src/lib/supabase.ts`

```typescript
import { createClient } from "@supabase/supabase-js";

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL as string;
const supabaseKey = import.meta.env.VITE_SUPABASE_KEY as string;

if (!supabaseUrl || !supabaseKey) {
  console.error("Missing Supabase environment variables.");
}

export const supabase = createClient(supabaseUrl, supabaseKey);
```

---

### `artifacts/portfolio/src/App.tsx`

```typescript
import { Switch, Route, Router as WouterRouter } from "wouter";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { Toaster } from "@/components/ui/toaster";
import { TooltipProvider } from "@/components/ui/tooltip";
import NotFound from "@/pages/not-found";
import Home from "@/pages/Home";
import AdminPage from "@/pages/Admin";

const queryClient = new QueryClient();

function Router() {
  return (
    <Switch>
      <Route path="/" component={Home} />
      <Route path="/admin" component={AdminPage} />
      <Route component={NotFound} />
    </Switch>
  );
}

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <TooltipProvider>
        <WouterRouter base={import.meta.env.BASE_URL.replace(/\/$/, "")}>
          <Router />
        </WouterRouter>
        <Toaster />
      </TooltipProvider>
    </QueryClientProvider>
  );
}

export default App;
```

---

### `artifacts/portfolio/src/pages/Admin.tsx` (full source)

```typescript
import { useState, useEffect, useCallback } from "react";
import { motion, AnimatePresence } from "framer-motion";
import {
  Lock, LogOut, Trash2, RefreshCw, Mail, Phone,
  MessageSquare, User, Clock, ShieldCheck, AlertCircle, Inbox,
} from "lucide-react";
import { supabase } from "@/lib/supabase";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";

const ADMIN_PASSWORD = import.meta.env.VITE_ADMIN_PASSWORD ?? "Dilkhush@2026";

interface Message {
  id: number;
  name: string;
  email: string;
  phone: string | null;
  message: string;
  created_at: string;
}

// LoginScreen — password gate
// Dashboard — fetches + displays + deletes messages
// MessageCard — single message card with two-step delete confirm
// AdminPage (default export) — combines login + dashboard with AnimatePresence transition

// Session stored in sessionStorage under "dk_admin_auth"
// Password read from VITE_ADMIN_PASSWORD env var, fallback "Dilkhush@2026"
// Fetch: supabase.from("messages").select("*").order("created_at", { ascending: false })
// Delete: supabase.from("messages").delete().eq("id", id)
```

---

### `artifacts/portfolio/src/components/ContactSection.tsx` (key logic)

```typescript
const onSubmit = async (data: ContactFormValues) => {
  setSubmitState("loading");
  try {
    const { error } = await supabase.from("messages").insert([{
      name: data.name,
      email: data.email,
      phone: data.phone ?? null,
      message: data.message,
      created_at: new Date().toISOString(),
    }]);
    if (error) throw error;
    setShowSuccess(true);   // triggers animated modal
    form.reset();
  } catch (err: any) {
    setErrorMsg(err?.message ?? "Something went wrong.");
    setSubmitState("error");
  }
};
```

---

## 6. Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 + Vite 7 |
| Language | TypeScript 5.9 |
| Styling | Tailwind CSS v4 |
| Animations | Framer Motion |
| UI Components | shadcn/ui (Radix UI) |
| Icons | lucide-react + react-icons |
| Forms | react-hook-form + zod |
| Routing | wouter |
| Database | Supabase (Postgres) |
| Supabase Client | @supabase/supabase-js v2 |
| Package Manager | pnpm workspaces |

---

## 7. Section Order (Home.tsx)

1. `LoadingScreen` — animated logo intro
2. `Navbar` — fixed, smooth scroll, active section tracker
3. `HeroSection` — animated code editor, role switcher, CTA buttons
4. `StatisticsSection` — animated counters
5. `AboutSection` — bio + tech icons
6. `ServicesSection` — service cards
7. `SkillsSection` — animated skill bars
8. `TechStackSection` — scrolling marquee
9. `ProjectsSection` — 3D tilt cards (CoreX = live, others = Coming Soon)
10. `AchievementsSection` — achievement badges
11. `ExperienceSection` — timeline
12. `TestimonialsSection` — testimonial cards
13. `FaqSection` — custom Framer Motion accordion (NOT Radix — causes hook errors)
14. `ContactSection` — **Supabase form** with success modal + error handling
15. `Footer` — clickable email/phone/WhatsApp
16. `WhatsAppButton` — fixed floating button with hover tooltip

---

## 8. Web Audio API Success Sound

When the contact form submits successfully, a short `playSuccessSound()` is called using the **browser's built-in Web Audio API** — no external audio files required.

### How it works

```typescript
function playSuccessSound() {
  const ctx = new AudioContext();
  // Ascending C-major arpeggio: C5 → E5 → G5 → C6
  const notes = [523.25, 659.25, 783.99, 1046.5];
  notes.forEach((freq, i) => {
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.connect(gain); gain.connect(ctx.destination);
    osc.type = "sine";
    osc.frequency.value = freq;
    const t = ctx.currentTime + i * 0.11;
    gain.gain.setValueAtTime(0, t);
    gain.gain.linearRampToValueAtTime(0.22, t + 0.015);
    gain.gain.exponentialRampToValueAtTime(0.001, t + 0.38);
    osc.start(t); osc.stop(t + 0.4);
  });
}
```

- Four sine-wave oscillators, each 110ms apart
- Short attack (15ms), fast exponential decay (380ms)
- Wrapped in try/catch — silently fails on unsupported browsers
- Triggered immediately before `setShowSuccess(true)` in `onSubmit`

---

## 9. Full Mobile Responsiveness (Added June 2026)

All sections were audited and fixed for mobile, tablet, and desktop:

| Fix | Details |
|---|---|
| **Global overflow** | `overflow-x: hidden` on `html` and `body` prevents any horizontal scrollbar |
| **HeroSection** | Smaller heading size (`text-4xl` → sm → md → lg), email/phone with `truncate`, button size `default` instead of `lg`, `px-4 sm:px-6` |
| **TechStackSection** | Marquee rows now use `width: max-content` + inline `overflow: hidden` on section — no more horizontal bleed on mobile |
| **StatisticsSection** | Changed from `flex-wrap` with fixed `w-[150px]` items to `grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5` |
| **AchievementsSection** | Stats grid gap `gap-4 sm:gap-6 lg:gap-8`; text reduced to `text-3xl sm:text-4xl md:text-5xl`; badge cards stack to 1-col on mobile |
| **ExperienceSection** | Timeline node/line positions use `sm:` breakpoints for better small-screen sizing; content padding `pl-12 sm:pl-16` |
| **ContactSection** | Form card padding `p-5 sm:p-8`; section padding `py-16 sm:py-24`; grid gap `gap-8 md:gap-12` |
| **All sections** | Consistent `px-4 sm:px-6 md:px-12` horizontal padding |

---

## 10. All Modified / Created Files

| File | Type | Description |
|---|---|---|
| `artifacts/portfolio/index.html` | Modified | Favicon → profile.png, meta tags, page title |
| `artifacts/portfolio/.env` | Created | VITE_SUPABASE_URL, VITE_SUPABASE_KEY, VITE_ADMIN_PASSWORD |
| `artifacts/portfolio/src/lib/supabase.ts` | Created | Supabase client singleton |
| `artifacts/portfolio/src/App.tsx` | Modified | Added `/admin` route |
| `artifacts/portfolio/src/pages/Admin.tsx` | Created | 🔐 Admin login + dashboard + delete |
| `artifacts/portfolio/src/index.css` | Modified | `overflow-x: hidden` on html/body; global box-sizing |
| `artifacts/portfolio/src/components/HeroSection.tsx` | Modified | Full mobile responsiveness |
| `artifacts/portfolio/src/components/StatisticsSection.tsx` | Modified | Grid layout, mobile text sizes |
| `artifacts/portfolio/src/components/TechStackSection.tsx` | Modified | Marquee overflow fix, mobile pill sizing |
| `artifacts/portfolio/src/components/AchievementsSection.tsx` | Modified | Mobile gap/text sizes, stacked badge cards |
| `artifacts/portfolio/src/components/ExperienceSection.tsx` | Modified | Mobile timeline sizing and padding |
| `artifacts/portfolio/src/components/ContactSection.tsx` | Modified | Web Audio ding + mobile padding fixes |
| `artifacts/portfolio/src/components/Footer.tsx` | Modified | Clickable email/phone/WhatsApp |
| `artifacts/portfolio/src/components/WhatsAppButton.tsx` | Modified | Hover tooltip, cleaner animation |
| `artifacts/portfolio/src/components/ProjectsSection.tsx` | Modified | CoreX live link; others Coming Soon |
| `artifacts/portfolio/package.json` | Modified | Added @supabase/supabase-js |

---

## 9. Contact Info

- **Email:** d.klive.ai26@gmail.com
- **Phone / WhatsApp:** +91 8709304727
- **GitHub:** https://github.com/dilkhush-kumar
- **Live Project (CoreX):** https://corex-fitness-website.vercel.app/

---

## 11. Magic Link Auth System (Added June 2026)

### Architecture

| File | Role |
|---|---|
| `src/lib/auth-context.tsx` | React context — holds `user`, `loading`, `signOut`; wraps whole app |
| `src/App.tsx` | Wraps `<Router>` with `<AuthProvider>` |
| `src/components/Navbar.tsx` | Consumes `useAuth()`; renders login modal or user chip |

### How it works

**Auth state bootstrap (auth-context.tsx)**
```typescript
supabase.auth.getSession()          // → initial user on mount
supabase.auth.onAuthStateChange()   // → live updates (login/logout/token refresh)
```
Both update a single `user: User | null` state. Components read it via `useAuth()`.

**Sending a magic link**
```typescript
await supabase.auth.signInWithOtp({
  email: email.trim(),
  options: { shouldCreateUser: true },
});
```
Supabase emails a one-time link. Clicking it sets a session cookie and fires `onAuthStateChange` → navbar updates automatically.

**Logout**
```typescript
await supabase.auth.signOut();
```
Clears the session; `onAuthStateChange` fires with `null` → UI resets instantly.

### Navbar UI states

| State | Desktop | Mobile |
|---|---|---|
| **Loading** | Pulsing circle placeholder | Hidden |
| **Logged out** | "Login" + "Hire Me" buttons | "Login with Magic Link" + "Hire Me" in menu |
| **Logged in** | Avatar circle + truncated email + red "Logout" button | Avatar + email + "Logout" button in menu |

### Login modal (LoginModal component)
- Glassmorphism card, spring-animated, appears below the navbar
- Backdrop `blur-sm` + `bg-black/50`; clicking backdrop closes it
- Inline animated state machine: `idle → loading → sent | error`
- On success shows a `CheckCircle` confirmation with the user's email — no external toast needed
- All errors show inline in a red pill

### Supabase config required
The magic link redirect URL must be added in **Supabase Dashboard → Auth → URL Configuration → Redirect URLs**:
```
https://your-domain.replit.app/**
http://localhost/**
```
Without this, Supabase will reject the OTP sign-in from non-whitelisted origins.

---

*End of PROJECT_DOCUMENT.md*
