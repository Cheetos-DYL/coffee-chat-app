# PRD: Coffee Chat Matcher

> Interest-based internal coffee chat matching web app for team-level organizations

---

## 1. SCQA

### Situation
Organization members communicate actively within their own teams, but cross-team interaction is limited. Remote/hybrid work environments, departmental silos, and lack of natural conversation triggers result in poor cross-functional networking.

### Complication
As the organization grows, team isolation deepens. Employees experience decreased belonging and increased isolation, driving down eNPS and increasing attrition. Traditional mandatory networking events (all-hands, team building) suffer from low participation and lack sustainability.

### Question
How can we build a lightweight, interest-based matching system that enables organization members to connect naturally and voluntarily?

### Answer
**Weekly interest-based random coffee chat matching via a simple web app.** Members select topics they're interested in. Each week, the system matches them 1:1 with someone from a different team who selected the same topic. The app provides a light icebreaker prompt and post-chat feedback — the conversation itself is entirely up to the participants.

---

## 2. Core Message (Minto Pyramid Peak)

**Weekly interest-based coffee chat matching transforms cross-team networking into structured, voluntary interaction, improving eNPS by 15+ points.**

### Pillar 1: Low Barrier to Entry

| Evidence | Detail |
|----------|--------|
| Interest-based matching | Just pick topics → matched automatically, no onboarding |
| Weekly fixed rhythm | No sign-up burden, opt-out model (skip a week easily) |
| 15-min coffee chat | Minimal time commitment, fits within work hours |
| Web-based, no install | One link to access, works on mobile + desktop |

### Pillar 2: Structured Feedback Loop

| Evidence | Detail |
|----------|--------|
| Pre-chat icebreaker question | Eliminates conversation start anxiety |
| Post-chat feedback (3 clicks) | Collects satisfaction + match quality data |
| Weekly stats dashboard | Tracks participation rate, network expansion |
| Organic viral loop | Great experiences drive natural adoption |

### Pillar 3: Organizational Insights

| Evidence | Detail |
|----------|--------|
| Cross-team network visualization | Enables correlation analysis with eNPS |
| Topic trend analysis | Tracks evolving organizational interests |
| Network hole detection | Identifies disconnected teams/clusters |
| Quantitative eNPS linkage | Objective impact measurement |

---

## 3. User Personas

### Persona A: New Hire
- **Needs**: Build cross-company relationships, understand org culture
- **Pain**: Doesn't know who to approach, lacks sense of belonging
- **Behavior**: Uses weekly matching to systematically expand network

### Persona B: Experienced IC / Team Lead
- **Needs**: Stay current on org-wide trends, discover cross-functional collaboration opportunities
- **Pain**: Stuck in own team's bubble
- **Behavior**: Selects strategic topics (AI, Leadership, etc.) for targeted matching

### Persona C: Remote Worker
- **Needs**: Overcome isolation from lack of physical office presence
- **Pain**: No human connection beyond work-related video calls
- **Behavior**: Uses online coffee chat to build genuine connections

---

## 4. Features

### MVP (Phase 1)

| Feature | Description | Priority |
|---------|-------------|----------|
| **Topic Selection** | Pick N topics from 5-10 predefined options | P0 |
| **Weekly Matching** | Every Monday, random 1:1 match within shared topic | P0 |
| **Match Notification** | Email/Slack with match result + icebreaker question | P0 |
| **Opt-out Toggle** | Skip any given week with one click | P0 |
| **Quick Feedback** | 3-click post-chat survey (satisfaction 1-5, match relevance 1-5, free-text) | P0 |
| **Profile** | Name, team, selected topics (minimal) | P1 |

### Phase 2

| Feature | Description | Priority |
|---------|-------------|----------|
| **AI Icebreaker Generation** | OpenAI-generated icebreaker based on shared topics | P1 |
| **Stats Dashboard** | Participation rate, network growth, topic popularity | P1 |
| **Topic Suggestions** | User-submitted topic proposals with voting | P1 |
| **Admin Page** | Manual match overrides, outlier monitoring | P1 |
| **Calendar Sync** | Auto-create Google Calendar event | P2 |

### Non-goals (Phase 3+ / deliberate exclusion)
- In-app chat (conversation happens during the actual coffee chat)
- Video conferencing (use existing tools)
- Complex matching algorithm (simple random first, iterate later)

---

## 5. Proposed Tech Stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Frontend** | Next.js (React) | SSR/SSG, easy deployment, full-stack capable |
| **Backend** | Next.js API Routes | No separate server needed for MVP |
| **Database** | PostgreSQL (Supabase) | Relational, Row-Level Security built-in |
| **Auth** | Google OAuth (Supabase Auth) | G-Suite integration for enterprise |
| **Scheduling** | node-cron + Supabase Edge Functions | Weekly batch matching |
| **Notification** | Slack API / SendGrid | Leverage existing org communication channels |
| **Hosting** | Vercel | Next.js-optimized, same ecosystem as Supabase |
| **Analytics** | Supabase Analytics + Custom Dashboard | Phase 2 |

---

## 6. Data Model

```
User
  - id (PK)
  - name
  - email
  - team
  - role
  - is_active (bool)
  - created_at

Topic
  - id (PK)
  - name (e.g., "Book Club", "AI & Tech")
  - description
  - is_active (bool)

UserTopic (topics selected by user per week)
  - user_id (FK)
  - topic_id (FK)
  - week_start (date)

Match
  - id (PK)
  - user_a_id (FK)
  - user_b_id (FK)
  - topic_id (FK)
  - week_start (date)
  - status (pending/completed/skipped)

Feedback
  - id (PK)
  - match_id (FK)
  - user_id (FK)
  - satisfaction_score (1-5)
  - matching_relevance (1-5)
  - comment (text)
  - created_at
```

---

## 7. Success Metrics

| Metric | Target (12 weeks) | Measurement |
|--------|-------------------|-------------|
| **Participation Rate** | >60% of org | Matched users / total active users |
| **Match Completion Rate** | >85% | Actual chats completed / matches made |
| **eNPS Change** | +15 points | Quarterly eNPS survey comparison |
| **Network Expansion** | avg +3 new cross-team connections | Derived from feedback data |
| **Product NPS** | >50 | Post-chat feedback scores |
| **Retention Rate** | >70% | Users active for 4+ consecutive weeks |

---

## 8. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Low initial participation | Medium | High | Pilot team first, leadership sets example |
| Awkward match experience | Medium | Medium | Icebreaker question, easy skip, anonymous feedback |
| Privacy concerns | Low | High | Minimal data collection, respect opt-out |
| Slack/Calendar integration failure | Low | Medium | Email fallback for notifications |
| Organizational disruption stops program | Medium | High | Lightweight architecture = minimal restart cost |

---

## 9. Proposed Timeline

| Week | Milestone |
|------|-----------|
| 1 | PRD finalization + Tech stack validation |
| 2-3 | Auth + Data model + MVP API |
| 4-5 | Matching logic + Notification |
| 6 | Frontend (topic selection + feedback) |
| 7 | Internal alpha (5-person pilot) |
| 8 | Bug fixes + Phase 2 prep |
| 9 | Beta (1 team) |
| 10 | Org-wide rollout |
| 11-12 | Monitoring + Iteration |
