# ViralAI Studio — Complete Next.js 15 Project

## 📁 FOLDER STRUCTURE

```
viralai-studio/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx
│   │   ├── signup/
│   │   │   └── page.tsx
│   │   └── callback/
│   │       └── route.ts
│   ├── (dashboard)/
│   │   ├── layout.tsx              ← Protected layout with sidebar
│   │   ├── dashboard/
│   │   │   └── page.tsx
│   │   ├── generator/
│   │   │   └── page.tsx
│   │   ├── projects/
│   │   │   ├── page.tsx
│   │   │   └── [id]/
│   │   │       └── page.tsx
│   │   ├── billing/
│   │   │   └── page.tsx
│   │   └── settings/
│   │       └── page.tsx
│   ├── api/
│   │   ├── generate/
│   │   │   └── route.ts            ← Main AI generation endpoint
│   │   ├── stripe/
│   │   │   ├── checkout/
│   │   │   │   └── route.ts
│   │   │   └── webhook/
│   │   │       └── route.ts
│   │   └── credits/
│   │       └── route.ts
│   ├── layout.tsx                  ← Root layout
│   ├── page.tsx                    ← Landing page
│   └── globals.css
├── components/
│   ├── ui/                         ← shadcn/ui components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   ├── textarea.tsx
│   │   ├── select.tsx
│   │   ├── badge.tsx
│   │   ├── toast.tsx
│   │   ├── dialog.tsx
│   │   ├── dropdown-menu.tsx
│   │   └── progress.tsx
│   ├── layout/
│   │   ├── Sidebar.tsx
│   │   ├── Header.tsx
│   │   └── MobileNav.tsx
│   ├── landing/
│   │   ├── HeroSection.tsx
│   │   ├── FeaturesSection.tsx
│   │   ├── PricingSection.tsx
│   │   ├── TestimonialsSection.tsx
│   │   └── FooterSection.tsx
│   ├── dashboard/
│   │   ├── StatsCards.tsx
│   │   ├── RecentProjects.tsx
│   │   └── QuickActions.tsx
│   ├── generator/
│   │   ├── GeneratorForm.tsx
│   │   ├── GeneratingState.tsx
│   │   └── ResultDisplay.tsx
│   ├── projects/
│   │   ├── ProjectCard.tsx
│   │   └── ProjectFilters.tsx
│   └── shared/
│       ├── CreditBadge.tsx
│       ├── UpgradeModal.tsx
│       └── LoadingSpinner.tsx
├── hooks/
│   ├── useCredits.ts
│   ├── useProjects.ts
│   ├── useGenerate.ts
│   └── useUser.ts
├── lib/
│   ├── supabase/
│   │   ├── client.ts
│   │   ├── server.ts
│   │   └── middleware.ts
│   ├── stripe/
│   │   ├── client.ts
│   │   └── webhook.ts
│   ├── ai/
│   │   ├── claude.ts
│   │   ├── openai.ts
│   │   ├── groq.ts
│   │   └── router.ts               ← Multi-provider AI router
│   ├── prompts/
│   │   ├── generator.ts            ← Main generation prompts
│   │   └── languages.ts            ← Language-specific prompt adapters
│   └── utils.ts
├── store/
│   ├── useAppStore.ts              ← Zustand global store
│   └── useGeneratorStore.ts
├── types/
│   ├── database.ts                 ← Supabase generated types
│   ├── api.ts
│   └── index.ts
├── middleware.ts                   ← Auth + rate limiting
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── .env.example
└── package.json
```

---

## 🗄️ SUPABASE SQL SCHEMA

```sql
-- ═══════════════════════════════════════════════════════
-- ViralAI Studio — Complete Supabase Schema
-- ═══════════════════════════════════════════════════════

-- Enable extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pg_cron";

-- ───────────────────────────────────────────────────────
-- PROFILES (extends auth.users)
-- ───────────────────────────────────────────────────────
CREATE TABLE profiles (
  id              UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  full_name       TEXT,
  avatar_url      TEXT,
  plan            TEXT NOT NULL DEFAULT 'free'
                  CHECK (plan IN ('free', 'pro', 'premium')),
  credits         INTEGER NOT NULL DEFAULT 10,
  credits_reset_at TIMESTAMPTZ DEFAULT (NOW() + INTERVAL '30 days'),
  stripe_customer_id TEXT UNIQUE,
  brand_voice     TEXT,
  preferred_ai    TEXT DEFAULT 'auto'
                  CHECK (preferred_ai IN ('auto', 'claude-sonnet', 'gpt-4o', 'groq-llama')),
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Auto-create profile on signup
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO profiles (id, full_name, avatar_url)
  VALUES (
    NEW.id,
    NEW.raw_user_meta_data->>'full_name',
    NEW.raw_user_meta_data->>'avatar_url'
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION handle_new_user();

-- ───────────────────────────────────────────────────────
-- FOLDERS (project organization)
-- ───────────────────────────────────────────────────────
CREATE TABLE folders (
  id          UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id     UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  name        TEXT NOT NULL,
  color       TEXT DEFAULT '#3B82F6',
  icon        TEXT DEFAULT 'folder',
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- ───────────────────────────────────────────────────────
-- PROJECTS (saved generations)
-- ───────────────────────────────────────────────────────
CREATE TABLE projects (
  id            UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id       UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  folder_id     UUID REFERENCES folders(id) ON DELETE SET NULL,
  title         TEXT NOT NULL,
  platform      TEXT NOT NULL
                CHECK (platform IN ('instagram_reels','tiktok','youtube_shorts','linkedin','twitter_x')),
  language      TEXT NOT NULL DEFAULT 'english'
                CHECK (language IN ('english','urdu','hinglish')),
  tone          TEXT NOT NULL DEFAULT 'motivational',
  duration      TEXT,
  target_audience TEXT,
  topic         TEXT NOT NULL,

  -- Generated content (stored as JSONB for flexibility)
  hook          TEXT,
  script        TEXT,
  captions      JSONB DEFAULT '[]',       -- Array of 5 captions
  hashtags      JSONB DEFAULT '[]',       -- Array of 20 hashtags
  thumbnail_prompt TEXT,
  sound_suggestion TEXT,
  seo_package   JSONB DEFAULT '{}',       -- {title, description, tags}

  -- Metadata
  ai_model      TEXT,
  credits_used  INTEGER DEFAULT 1,
  is_favorite   BOOLEAN DEFAULT FALSE,
  is_archived   BOOLEAN DEFAULT FALSE,
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  updated_at    TIMESTAMPTZ DEFAULT NOW()
);

-- ───────────────────────────────────────────────────────
-- CREDIT TRANSACTIONS (audit trail)
-- ───────────────────────────────────────────────────────
CREATE TABLE credit_transactions (
  id          UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id     UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  amount      INTEGER NOT NULL,           -- negative=deduction, positive=topup
  type        TEXT NOT NULL
              CHECK (type IN ('generation','purchase','refund','monthly_reset','bonus')),
  project_id  UUID REFERENCES projects(id) ON DELETE SET NULL,
  description TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- ───────────────────────────────────────────────────────
-- SUBSCRIPTIONS (Stripe sync)
-- ───────────────────────────────────────────────────────
CREATE TABLE subscriptions (
  id                    UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id               UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  stripe_subscription_id TEXT UNIQUE NOT NULL,
  stripe_price_id       TEXT NOT NULL,
  plan                  TEXT NOT NULL CHECK (plan IN ('pro', 'premium')),
  status                TEXT NOT NULL,    -- active, canceled, past_due, etc.
  current_period_start  TIMESTAMPTZ,
  current_period_end    TIMESTAMPTZ,
  cancel_at_period_end  BOOLEAN DEFAULT FALSE,
  created_at            TIMESTAMPTZ DEFAULT NOW(),
  updated_at            TIMESTAMPTZ DEFAULT NOW()
);

-- ───────────────────────────────────────────────────────
-- USAGE ANALYTICS
-- ───────────────────────────────────────────────────────
CREATE TABLE usage_analytics (
  id          UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id     UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  event       TEXT NOT NULL,              -- 'generation', 'export', 'share', etc.
  platform    TEXT,
  language    TEXT,
  tone        TEXT,
  metadata    JSONB DEFAULT '{}',
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- ───────────────────────────────────────────────────────
-- INDEXES
-- ───────────────────────────────────────────────────────
CREATE INDEX idx_projects_user_id ON projects(user_id);
CREATE INDEX idx_projects_platform ON projects(platform);
CREATE INDEX idx_projects_created_at ON projects(created_at DESC);
CREATE INDEX idx_credit_transactions_user_id ON credit_transactions(user_id);
CREATE INDEX idx_usage_analytics_user_id ON usage_analytics(user_id);

-- ───────────────────────────────────────────────────────
-- ROW LEVEL SECURITY
-- ───────────────────────────────────────────────────────
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE folders ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE credit_transactions ENABLE ROW LEVEL SECURITY;
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE usage_analytics ENABLE ROW LEVEL SECURITY;

-- Profiles: users can read/update only their own
CREATE POLICY "profiles_select_own" ON profiles
  FOR SELECT USING (auth.uid() = id);
CREATE POLICY "profiles_update_own" ON profiles
  FOR UPDATE USING (auth.uid() = id);

-- Folders: full CRUD for own data
CREATE POLICY "folders_all_own" ON folders
  FOR ALL USING (auth.uid() = user_id);

-- Projects: full CRUD for own data
CREATE POLICY "projects_all_own" ON projects
  FOR ALL USING (auth.uid() = user_id);

-- Credit transactions: read only for own data
CREATE POLICY "credits_select_own" ON credit_transactions
  FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "credits_insert_service" ON credit_transactions
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- Subscriptions: read only for own data (write via service role only)
CREATE POLICY "subscriptions_select_own" ON subscriptions
  FOR SELECT USING (auth.uid() = user_id);

-- ───────────────────────────────────────────────────────
-- FUNCTIONS
-- ───────────────────────────────────────────────────────

-- Deduct credits with validation
CREATE OR REPLACE FUNCTION deduct_credit(p_user_id UUID, p_project_id UUID DEFAULT NULL)
RETURNS BOOLEAN AS $$
DECLARE
  v_credits INTEGER;
BEGIN
  SELECT credits INTO v_credits FROM profiles WHERE id = p_user_id FOR UPDATE;
  IF v_credits < 1 THEN RETURN FALSE; END IF;
  UPDATE profiles SET credits = credits - 1, updated_at = NOW() WHERE id = p_user_id;
  INSERT INTO credit_transactions (user_id, amount, type, project_id, description)
  VALUES (p_user_id, -1, 'generation', p_project_id, 'AI content generation');
  RETURN TRUE;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Add credits (purchase or reset)
CREATE OR REPLACE FUNCTION add_credits(p_user_id UUID, p_amount INTEGER, p_type TEXT, p_desc TEXT DEFAULT NULL)
RETURNS VOID AS $$
BEGIN
  UPDATE profiles SET credits = credits + p_amount, updated_at = NOW() WHERE id = p_user_id;
  INSERT INTO credit_transactions (user_id, amount, type, description)
  VALUES (p_user_id, p_amount, p_type, p_desc);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Monthly credit reset (run via pg_cron)
-- SELECT cron.schedule('0 0 1 * *', $$ SELECT add_credits(id, CASE plan WHEN 'pro' THEN 200 WHEN 'premium' THEN 999999 ELSE 10 END, 'monthly_reset', 'Monthly credit reset') FROM profiles WHERE plan != 'free' $$);
```

---

## 🔐 ENVIRONMENT VARIABLES

```env
# .env.example — Copy to .env.local and fill in your values

# ── Supabase ──────────────────────────────────────────
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key

# ── AI Providers ──────────────────────────────────────
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
GROQ_API_KEY=gsk_...

# Default AI provider: 'claude' | 'openai' | 'groq' | 'auto'
DEFAULT_AI_PROVIDER=auto

# ── Stripe ────────────────────────────────────────────
STRIPE_SECRET_KEY=sk_live_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Stripe Price IDs (create in Stripe Dashboard)
STRIPE_PRO_PRICE_ID=price_...
STRIPE_PREMIUM_PRICE_ID=price_...

# ── App Config ────────────────────────────────────────
NEXT_PUBLIC_APP_URL=https://viralai.studio
NEXT_PUBLIC_APP_NAME=ViralAI Studio

# ── Rate Limiting (Upstash Redis — optional) ──────────
UPSTASH_REDIS_REST_URL=https://...
UPSTASH_REDIS_REST_TOKEN=...

# ── Analytics (optional) ──────────────────────────────
NEXT_PUBLIC_POSTHOG_KEY=phc_...
NEXT_PUBLIC_POSTHOG_HOST=https://app.posthog.com
```

---

## 📦 package.json

```json
{
  "name": "viralai-studio",
  "version": "1.0.0",
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "typecheck": "tsc --noEmit",
    "generate-types": "supabase gen types typescript --local > types/database.ts"
  },
  "dependencies": {
    "next": "15.3.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "typescript": "^5.8.0",

    "@supabase/supabase-js": "^2.47.0",
    "@supabase/ssr": "^0.5.0",

    "stripe": "^17.0.0",
    "@stripe/stripe-js": "^4.0.0",

    "@anthropic-ai/sdk": "^0.37.0",
    "openai": "^4.76.0",
    "groq-sdk": "^0.10.0",

    "zustand": "^5.0.0",
    "@tanstack/react-query": "^5.62.0",
    "@tanstack/react-query-devtools": "^5.62.0",

    "tailwindcss": "^3.4.0",
    "@radix-ui/react-dialog": "^1.1.0",
    "@radix-ui/react-dropdown-menu": "^2.1.0",
    "@radix-ui/react-select": "^2.1.0",
    "@radix-ui/react-toast": "^1.2.0",
    "@radix-ui/react-progress": "^1.1.0",
    "@radix-ui/react-tabs": "^1.1.0",
    "@radix-ui/react-tooltip": "^1.1.0",
    "lucide-react": "^0.468.0",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.1.0",
    "tailwind-merge": "^2.5.0",

    "framer-motion": "^11.0.0",
    "sonner": "^1.7.0",

    "@upstash/ratelimit": "^2.0.0",
    "@upstash/redis": "^1.34.0",

    "date-fns": "^4.1.0",
    "zod": "^3.24.0",
    "react-hook-form": "^7.54.0",
    "@hookform/resolvers": "^3.9.0"
  },
  "devDependencies": {
    "@types/node": "^22.0.0",
    "@types/react": "^19.0.0",
    "eslint": "^9.0.0",
    "eslint-config-next": "^15.3.0",
    "postcss": "^8.5.0",
    "supabase": "^1.200.0"
  }
}
```

---

## 🔧 KEY SOURCE FILES

### middleware.ts
```typescript
import { NextResponse, type NextRequest } from 'next/server'
import { createServerClient } from '@supabase/ssr'

const PROTECTED_ROUTES = ['/dashboard', '/generator', '/projects', '/billing', '/settings']
const AUTH_ROUTES = ['/login', '/signup']

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl
  let response = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll: () => request.cookies.getAll(),
        setAll: (cookies) => cookies.forEach(({ name, value, options }) =>
          response.cookies.set(name, value, options))
      }
    }
  )

  const { data: { user } } = await supabase.auth.getUser()

  // Redirect unauthenticated users from protected routes
  if (!user && PROTECTED_ROUTES.some(r => pathname.startsWith(r))) {
    return NextResponse.redirect(new URL('/login', request.url))
  }

  // Redirect authenticated users away from auth routes
  if (user && AUTH_ROUTES.some(r => pathname.startsWith(r))) {
    return NextResponse.redirect(new URL('/dashboard', request.url))
  }

  return response
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|api/stripe/webhook).*)']
}
```

---

### app/api/generate/route.ts
```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'
import { routeAI } from '@/lib/ai/router'
import { buildPrompt } from '@/lib/prompts/generator'
import { z } from 'zod'

const GenerateSchema = z.object({
  platform: z.enum(['instagram_reels', 'tiktok', 'youtube_shorts', 'linkedin', 'twitter_x']),
  language: z.enum(['english', 'urdu', 'hinglish']),
  topic: z.string().min(3).max(500),
  tone: z.string(),
  duration: z.string().optional(),
  target_audience: z.string().optional(),
  ai_model: z.string().optional(),
})

export async function POST(request: NextRequest) {
  try {
    // 1. Auth check
    const supabase = await createClient()
    const { data: { user }, error: authError } = await supabase.auth.getUser()
    if (authError || !user) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
    }

    // 2. Validate input
    const body = await request.json()
    const input = GenerateSchema.parse(body)

    // 3. Check & deduct credits atomically
    const { data: creditOk, error: creditError } = await supabase
      .rpc('deduct_credit', { p_user_id: user.id })
    if (creditError || !creditOk) {
      return NextResponse.json({ error: 'Insufficient credits' }, { status: 402 })
    }

    // 4. Build prompt
    const { systemPrompt, userPrompt } = buildPrompt(input)

    // 5. Call AI with fallback chain
    const aiResponse = await routeAI({
      system: systemPrompt,
      user: userPrompt,
      preferredModel: input.ai_model || process.env.DEFAULT_AI_PROVIDER || 'auto',
    })

    // 6. Parse structured response
    let parsed
    try {
      const clean = aiResponse.replace(/```json|```/g, '').trim()
      parsed = JSON.parse(clean)
    } catch {
      return NextResponse.json({ error: 'AI parsing failed' }, { status: 500 })
    }

    // 7. Save project to database
    const { data: project, error: insertError } = await supabase
      .from('projects')
      .insert({
        user_id: user.id,
        title: input.topic.slice(0, 100),
        platform: input.platform,
        language: input.language,
        tone: input.tone,
        duration: input.duration,
        target_audience: input.target_audience,
        topic: input.topic,
        hook: parsed.hook,
        script: parsed.script,
        captions: parsed.captions,
        hashtags: parsed.hashtags,
        thumbnail_prompt: parsed.thumbnail_prompt,
        sound_suggestion: parsed.sound_suggestion,
        seo_package: parsed.seo_package,
        ai_model: aiResponse.model,
        credits_used: 1,
      })
      .select()
      .single()

    if (insertError) throw insertError

    // 8. Track analytics
    await supabase.from('usage_analytics').insert({
      user_id: user.id,
      event: 'generation',
      platform: input.platform,
      language: input.language,
      tone: input.tone,
    })

    return NextResponse.json({ success: true, project, data: parsed })

  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json({ error: 'Invalid input', details: error.errors }, { status: 400 })
    }
    console.error('[GENERATE]', error)
    return NextResponse.json({ error: 'Generation failed' }, { status: 500 })
  }
}
```

---

### lib/ai/router.ts
```typescript
import Anthropic from '@anthropic-ai/sdk'
import OpenAI from 'openai'
import Groq from 'groq-sdk'

interface AIRequest {
  system: string
  user: string
  preferredModel: string
}

interface AIResponse {
  content: string
  model: string
  provider: string
}

/**
 * Multi-provider AI router with fallback chain:
 * Claude Sonnet → GPT-4o → Groq Llama
 */
export async function routeAI(req: AIRequest): Promise<string> {
  const providers =
    req.preferredModel === 'auto'
      ? ['claude', 'openai', 'groq']
      : [req.preferredModel.split('-')[0], 'claude', 'openai', 'groq']

  for (const provider of [...new Set(providers)]) {
    try {
      switch (provider) {
        case 'claude':
          return await callClaude(req)
        case 'openai':
          return await callOpenAI(req)
        case 'groq':
          return await callGroq(req)
      }
    } catch (err) {
      console.warn(`[AI Router] ${provider} failed, trying next:`, err)
    }
  }
  throw new Error('All AI providers failed')
}

async function callClaude({ system, user }: AIRequest): Promise<string> {
  const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY! })
  const msg = await client.messages.create({
    model: 'claude-sonnet-4-5',
    max_tokens: 4096,
    system,
    messages: [{ role: 'user', content: user }],
  })
  return (msg.content[0] as any).text
}

async function callOpenAI({ system, user }: AIRequest): Promise<string> {
  const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY! })
  const res = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: [{ role: 'system', content: system }, { role: 'user', content: user }],
    max_tokens: 4096,
  })
  return res.choices[0].message.content || ''
}

async function callGroq({ system, user }: AIRequest): Promise<string> {
  const client = new Groq({ apiKey: process.env.GROQ_API_KEY! })
  const res = await client.chat.completions.create({
    model: 'llama-3.3-70b-versatile',
    messages: [{ role: 'system', content: system }, { role: 'user', content: user }],
    max_tokens: 4096,
  })
  return res.choices[0].message.content || ''
}
```

---

### lib/prompts/generator.ts
```typescript
interface PromptInput {
  platform: string
  language: string
  topic: string
  tone: string
  duration?: string
  target_audience?: string
}

export function buildPrompt(input: PromptInput) {
  const platformMap: Record<string, string> = {
    instagram_reels: 'Instagram Reels',
    tiktok: 'TikTok',
    youtube_shorts: 'YouTube Shorts',
    linkedin: 'LinkedIn',
    twitter_x: 'Twitter/X',
  }

  const langInstructions = {
    urdu: 'Write ALL text content in proper Urdu script (نستعلیق). Use RTL-friendly formatting.',
    hinglish: 'Write in Hinglish — mix Hindi and English naturally as young Indians speak.',
    english: 'Write in engaging, contemporary English optimized for viral social media.',
  }

  const systemPrompt = `You are ViralAI — an expert viral content strategist and scriptwriter with 10+ years creating content that consistently hits 1M+ views.

Your expertise:
- Understanding platform algorithms (${platformMap[input.platform]})
- Writing hooks that stop scrollers in 3 seconds
- Crafting narratives that hold attention until the last second
- ${langInstructions[input.language as keyof typeof langInstructions]}

CRITICAL: Respond ONLY with valid JSON matching the exact schema below. No markdown, no preamble.`

  const userPrompt = `Generate viral content for this brief:
Platform: ${platformMap[input.platform]}
Language: ${input.language}
Topic: "${input.topic}"
Tone: ${input.tone}
Duration: ${input.duration || '30-60 seconds'}
Target Audience: ${input.target_audience || 'General social media users'}

Return this exact JSON structure:
{
  "hook": "The viral hook (3-5 seconds of speech)",
  "script": "Full script with timestamps [0:00], speaker directions, and text",
  "captions": ["caption1", "caption2", "caption3", "caption4", "caption5"],
  "hashtags": ["#tag1", "#tag2", ... (exactly 20 hashtags)],
  "thumbnail_prompt": "Detailed image generation prompt for Flux/Ideogram/Midjourney",
  "sound_suggestion": "Trending sound/music recommendations with reasoning",
  "seo_package": {
    "title_options": ["title1", "title2", "title3"],
    "description": "Full SEO-optimized description",
    "tags": ["tag1", "tag2", ...]
  }
}`

  return { systemPrompt, userPrompt }
}
```

---

### app/api/stripe/checkout/route.ts
```typescript
import { NextRequest, NextResponse } from 'next/server'
import Stripe from 'stripe'
import { createClient } from '@/lib/supabase/server'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, { apiVersion: '2025-01-27.acacia' })

const PRICE_MAP: Record<string, string> = {
  pro: process.env.STRIPE_PRO_PRICE_ID!,
  premium: process.env.STRIPE_PREMIUM_PRICE_ID!,
}

export async function POST(request: NextRequest) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { plan } = await request.json()
  const priceId = PRICE_MAP[plan]
  if (!priceId) return NextResponse.json({ error: 'Invalid plan' }, { status: 400 })

  // Get or create Stripe customer
  const { data: profile } = await supabase
    .from('profiles')
    .select('stripe_customer_id, full_name')
    .eq('id', user.id)
    .single()

  let customerId = profile?.stripe_customer_id
  if (!customerId) {
    const customer = await stripe.customers.create({
      email: user.email,
      name: profile?.full_name || undefined,
      metadata: { supabase_user_id: user.id },
    })
    customerId = customer.id
    await supabase.from('profiles').update({ stripe_customer_id: customerId }).eq('id', user.id)
  }

  const session = await stripe.checkout.sessions.create({
    customer: customerId,
    mode: 'subscription',
    payment_method_types: ['card'],
    line_items: [{ price: priceId, quantity: 1 }],
    success_url: `${process.env.NEXT_PUBLIC_APP_URL}/billing?success=true`,
    cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/billing?canceled=true`,
    metadata: { supabase_user_id: user.id, plan },
    subscription_data: { metadata: { supabase_user_id: user.id, plan } },
  })

  return NextResponse.json({ url: session.url })
}
```

---

### app/api/stripe/webhook/route.ts
```typescript
import { NextRequest, NextResponse } from 'next/server'
import Stripe from 'stripe'
import { createClient } from '@supabase/supabase-js'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, { apiVersion: '2025-01-27.acacia' })

// Use service role to bypass RLS in webhooks
const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!
)

const PLAN_CREDITS: Record<string, number> = {
  pro: 200,
  premium: 999999, // Unlimited
}

export async function POST(request: NextRequest) {
  const body = await request.text()
  const signature = request.headers.get('stripe-signature')!

  let event: Stripe.Event
  try {
    event = stripe.webhooks.constructEvent(body, signature, process.env.STRIPE_WEBHOOK_SECRET!)
  } catch (err) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 400 })
  }

  const userId = (event.data.object as any).metadata?.supabase_user_id

  switch (event.type) {
    case 'customer.subscription.created':
    case 'customer.subscription.updated': {
      const sub = event.data.object as Stripe.Subscription
      const plan = sub.metadata?.plan || 'pro'
      const credits = PLAN_CREDITS[plan] || 200

      await supabase.from('subscriptions').upsert({
        user_id: userId,
        stripe_subscription_id: sub.id,
        stripe_price_id: sub.items.data[0].price.id,
        plan,
        status: sub.status,
        current_period_start: new Date(sub.current_period_start * 1000).toISOString(),
        current_period_end: new Date(sub.current_period_end * 1000).toISOString(),
        cancel_at_period_end: sub.cancel_at_period_end,
        updated_at: new Date().toISOString(),
      }, { onConflict: 'stripe_subscription_id' })

      if (sub.status === 'active') {
        await supabase.from('profiles').update({ plan, credits }).eq('id', userId)
        await supabase.from('credit_transactions').insert({
          user_id: userId,
          amount: credits,
          type: 'purchase',
          description: `${plan} plan activated`,
        })
      }
      break
    }

    case 'customer.subscription.deleted': {
      await supabase.from('profiles').update({ plan: 'free', credits: 10 }).eq('id', userId)
      break
    }

    case 'invoice.payment_failed': {
      await supabase.from('subscriptions')
        .update({ status: 'past_due' })
        .eq('user_id', userId)
      break
    }
  }

  return NextResponse.json({ received: true })
}
```

---

### store/useAppStore.ts
```typescript
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface User {
  id: string
  email: string
  name: string
  plan: 'free' | 'pro' | 'premium'
  credits: number
}

interface AppStore {
  user: User | null
  setUser: (user: User | null) => void
  updateCredits: (credits: number) => void
  decrementCredits: () => void
}

export const useAppStore = create<AppStore>()(
  persist(
    (set) => ({
      user: null,
      setUser: (user) => set({ user }),
      updateCredits: (credits) => set(s => s.user ? { user: { ...s.user, credits } } : s),
      decrementCredits: () => set(s => s.user ? { user: { ...s.user, credits: s.user.credits - 1 } } : s),
    }),
    { name: 'viralai-app-store' }
  )
)
```

---

### store/useGeneratorStore.ts
```typescript
import { create } from 'zustand'

export type GeneratorStatus = 'idle' | 'generating' | 'success' | 'error'

interface GeneratorState {
  status: GeneratorStatus
  platform: string
  language: string
  topic: string
  tone: string
  duration: string
  audience: string
  result: GeneratedContent | null
  error: string | null

  setPlatform: (v: string) => void
  setLanguage: (v: string) => void
  setTopic: (v: string) => void
  setTone: (v: string) => void
  setDuration: (v: string) => void
  setAudience: (v: string) => void
  setResult: (r: GeneratedContent | null) => void
  setStatus: (s: GeneratorStatus) => void
  reset: () => void
}

interface GeneratedContent {
  hook: string
  script: string
  captions: string[]
  hashtags: string[]
  thumbnail_prompt: string
  sound_suggestion: string
  seo_package: { title_options: string[]; description: string; tags: string[] }
}

export const useGeneratorStore = create<GeneratorState>()((set) => ({
  status: 'idle',
  platform: 'instagram_reels',
  language: 'english',
  topic: '',
  tone: 'motivational',
  duration: '30-60 sec',
  audience: '',
  result: null,
  error: null,

  setPlatform: (v) => set({ platform: v }),
  setLanguage: (v) => set({ language: v }),
  setTopic: (v) => set({ topic: v }),
  setTone: (v) => set({ tone: v }),
  setDuration: (v) => set({ duration: v }),
  setAudience: (v) => set({ audience: v }),
  setResult: (r) => set({ result: r }),
  setStatus: (s) => set({ status: s }),
  reset: () => set({ status: 'idle', topic: '', result: null, error: null }),
}))
```

---

### hooks/useGenerate.ts
```typescript
'use client'

import { useMutation, useQueryClient } from '@tanstack/react-query'
import { useGeneratorStore } from '@/store/useGeneratorStore'
import { useAppStore } from '@/store/useAppStore'
import { toast } from 'sonner'

export function useGenerate() {
  const { platform, language, topic, tone, duration, audience, setResult, setStatus } = useGeneratorStore()
  const { decrementCredits } = useAppStore()
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: async () => {
      const response = await fetch('/api/generate', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ platform, language, topic, tone, duration, target_audience: audience }),
      })

      if (!response.ok) {
        const err = await response.json()
        throw new Error(err.error || 'Generation failed')
      }

      return response.json()
    },
    onMutate: () => {
      setStatus('generating')
    },
    onSuccess: (data) => {
      setResult(data.data)
      setStatus('success')
      decrementCredits()
      queryClient.invalidateQueries({ queryKey: ['projects'] })
      queryClient.invalidateQueries({ queryKey: ['credits'] })
      toast.success('✨ Viral content generated! 1 credit used.')
    },
    onError: (error: Error) => {
      setStatus('error')
      if (error.message === 'Insufficient credits') {
        toast.error('No credits left! Please upgrade your plan.', {
          action: { label: 'Upgrade', onClick: () => (window.location.href = '/billing') },
        })
      } else {
        toast.error(error.message || 'Generation failed. Please try again.')
      }
    },
  })
}
```

---

## 🚀 DEPLOYMENT CHECKLIST

### Vercel Setup
```bash
# 1. Clone and install
git clone your-repo
cd viralai-studio
npm install

# 2. Add env vars to Vercel dashboard (or .env.local for dev)

# 3. Supabase setup
# - Create project at supabase.com
# - Run the SQL schema above in SQL Editor
# - Enable Google OAuth in Authentication > Providers

# 4. Stripe setup
# - Create products and prices in Stripe Dashboard
# - Set up webhook: https://your-domain.vercel.app/api/stripe/webhook
# - Events: customer.subscription.*, invoice.payment_*

# 5. Deploy
vercel deploy --prod
```

### Stripe Products to Create
```
Product: ViralAI Pro
  Price: ₹799/month (INR, recurring monthly)
  → Copy Price ID to STRIPE_PRO_PRICE_ID

Product: ViralAI Premium
  Price: ₹1499/month (INR, recurring monthly)
  → Copy Price ID to STRIPE_PREMIUM_PRICE_ID
```

### Supabase Auth Settings
```
Redirect URLs: https://your-domain.com/auth/callback
Google OAuth: Enable in Providers
Email confirmations: Optional for SaaS
```

---

## 📱 MOBILE RESPONSIVENESS

The layout uses:
- CSS Grid with `auto-fill` + `minmax` for cards
- Sidebar collapses to bottom nav on mobile (< 768px)
- All forms stack vertically on small screens
- Touch-friendly button sizes (min 44px tap targets)
- Urdu RTL support via `dir="rtl"` on Arabic/Urdu content blocks

---

## ⚡ RATE LIMITING (middleware.ts addition)

```typescript
import { Ratelimit } from '@upstash/ratelimit'
import { Redis } from '@upstash/redis'

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '1 m'), // 10 req/min per user
})

// In generate API route:
const identifier = `generate:${user.id}`
const { success, remaining } = await ratelimit.limit(identifier)
if (!success) {
  return NextResponse.json(
    { error: 'Rate limit exceeded. Please wait 1 minute.' },
    { status: 429, headers: { 'X-RateLimit-Remaining': String(remaining) } }
  )
}
```
