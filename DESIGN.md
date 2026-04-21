# Link Management Platform - Complete Design Specification

## 1. PRODUCT DESIGN

### Product Positioning
A centralized platform for employees to capture, organize, and act on work-related links (HR forms, team resources, onboarding tasks) with built-in deadline tracking and reminders. Transforms scattered links into actionable tasks.

### Target Users & Use Cases
- **Primary**: Employees in mid-large orgs (50-5000+)
- **Use Cases**:
  - Save HR onboarding links with deadlines
  - Track team wiki/docs updates
  - Manage certification/training link deadlines
  - Quick search across all saved work links

### Key Differentiators
| Feature | Bookmarks | This Platform |
|---------|-----------|---------------|
| Deadlines/Reminders | ❌ | ✅ Email/In-app |
| Task Status | ❌ | ✅ Pending/Completed |
| Work-focused UX | Generic | Org-tailored dashboard |
| Search + Filtering | Basic | Full-text + deadline |

### Roadmap
```
MVP (4 weeks): Core CRUD + Reminders
V1 (8 weeks): Teams + Sharing
V2 (12 weeks): Browser Extension + AI Tagging
```

## 2. SYSTEM ARCHITECTURE

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Frontend      │◄──►│    Next.js API   │◄──►│  PostgreSQL     │
│  (Next.js App)  │    │   (Serverless)   │    │   (Supabase)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                              │
                       ┌──────────────────┐
                       │   Background     │
                       │    Jobs (QStash) │──► Emails (Resend)
                       └──────────────────┘
```

- **Frontend**: Next.js App Router (pages + API routes)
- **Backend**: Next.js API routes (serverless-first)
- **DB**: Supabase PostgreSQL (managed, auth included)
- **Queue**: Upstash QStash (serverless cron/queues)
- **Scaling**: Vercel (frontend/API), Supabase (DB)

## 3. TECH STACK (Justified)

| Component | Choice | Justification |
|-----------|--------|---------------|
| Frontend | Next.js 14 | Full-stack, App Router, SSR/SSG, great DX |
| Backend | Next.js API | No separate backend needed, serverless scaling |
| DB | PostgreSQL (Supabase) | Relational (links/tags), full-text search, Row-Level Security |
| Auth | NextAuth.js + Supabase | Email/OAuth, JWTs, multi-tenant ready |
| Email | Resend | Reliable transactional emails, dev-friendly |
| Queue | Upstash QStash | Serverless cron/jobs, no infra management |
| Hosting | Vercel | Zero-config deploy, scales to millions |

## 4. DATABASE DESIGN

### Entities
```sql
-- Users (via Supabase Auth)
-- Links
CREATE TABLE links (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  url TEXT NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  deadline TIMESTAMPTZ,
  status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'completed')),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tags (many-to-many)
CREATE TABLE link_tags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  link_id UUID REFERENCES links(id) ON DELETE CASCADE,
  tag TEXT NOT NULL
);

-- Indexes
CREATE INDEX idx_links_user_id ON links(user_id);
CREATE INDEX idx_links_deadline ON links(deadline) WHERE status = 'pending';
CREATE INDEX idx_links_fts ON links USING GIN(to_tsvector('english', title || ' ' || description));
```

**Multi-tenant**: Row Level Security policies on `user_id`.

## 5. API DESIGN

### Auth Middleware
All endpoints require `auth()` from NextAuth/Supabase.

### Endpoints
```
Auth:
POST /api/auth/signin        # Email/OAuth
POST /api/auth/signout

Links:
GET   /api/links             ?status=pending&deadline_before=2024-01-01&search=query
POST  /api/links             {url, title, description, deadline, tags[]}
GET   /api/links/[id]
PUT   /api/links/[id]        {status, ...}
DELETE /api/links/[id]

Tags:
GET   /api/tags              # Auto-complete suggestions
```

**Example Response**:
```json
// GET /api/links?status=pending
{
  "links": [
    {
      "id": "uuid",
      "url": "https://...",
      "title": "Complete W9 Form",
      "deadline": "2024-01-15T17:00:00Z",
      "status": "pending",
      "tags": ["hr", "onboarding"]
    }
  ]
}
```

## 6. FRONTEND UX/UI FLOW

### Onboarding Flow
1. Sign up → Dashboard
2. Empty state: "Save your first work link!"

### Dashboard Layout
```
┌─────────────────────────────┐
│ Header: Search + Add Link   │
├─────────────┬───────────────┤
│ Upcoming    │ All Links     │
│ Deadlines   │ (List/Grid)   │
│ (Timeline)  │               │
└─────────────┴───────────────┘
│ Footer: Stats (X pending)     │
└───────────────────────────────┘
```

### Key Interactions
- **Add Link**: URL → Auto-fetch title + OpenGraph
- **Deadlines**: Red badges, timeline view
- **Search**: Instant full-text across title/desc/tags
- **Drag-drop**: Reorder or categorize

## 7. FEATURE BREAKDOWN

### MVP (Must-Have)
```
✅ User Auth (Email)
✅ CRUD Links
✅ Deadlines + Status
✅ Search/Filter
✅ Basic Reminders (email)
✅ Dashboard
```

### V2 Enhancements
```
🔄 Team Folders/Shared Links
🔄 Browser Extension
🔄 Mobile App (PWA)
🔄 Slack/Email Capture
🔄 AI Auto-categorize
```

## 8. BACKGROUND JOBS & REMINDERS

**QStash Cron Jobs**:
```js
// Daily: Send reminders for deadlines < 24h
// Hourly: Retry failed emails
```

**Flow**:
```
DB Query (pending links deadline < now + 24h)
→ QStash Queue
→ API Route (/api/reminders/send)
→ Resend Email
```

**Retry**: Exponential backoff (3 attempts).

## 9. SECURITY & SCALABILITY

### Security
- **R Auth**: JWT validation on all APIs
- **Row Level Security**: Supabase policies
- **Rate Limiting**: Vercel/Upstash built-in
- **Data**: HTTPS, OWASP Top 10 covered

### Scaling Path
```
Users    │ Infra
1K       │ Vercel Hobby + Supabase Free
10K      │ Vercel Pro + Supabase Pro
100K+    │ Custom queues + Read Replicas
1M       │ Horizontal scaling + CDN
```

## 10. CODE STRUCTURE

```
link-management/
├── app/
│   ├── api/links/[id]/route.ts
│   ├── api/links/route.ts
│   ├── dashboard/
│   ├── auth/
│   └── layout.tsx
├── lib/
│   ├── db.ts (Supabase client)
│   ├── auth.ts
│   └── utils.ts
├── components/
│   ├── LinkCard.tsx
│   ├── DeadlineTimeline.tsx
│   └── ui/ (shadcn)
├── public/
└── package.json
```

**Naming**: snake_case (DB), camelCase (JS), descriptive.

## 11. OPTIONAL EXTENSIONS

### Browser Extension
- Capture page → Send to API
- Manifest V3, React-based popup

### Integrations
- **Slack**: `/save-link` slash command
- **Email**: Forward links → Parse → Save

### AI Features
- OpenAI: Auto-title/desc/summarize/tags from URL

---

**🚀 Next Steps to Build MVP:**
1. Create Next.js project
2. Setup Supabase
3. Implement Auth + CRUD APIs
4. Build Dashboard UI
5. Add Reminders (QStash + Resend)

**Ready to proceed with implementation? Confirm and I'll create the initial project structure and files.**

