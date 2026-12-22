# AI Creative & Course Studio — Application & Infrastructure Plan

A full-stack blueprint for an AI-powered **Novel Writer, Screenplay Creator, Self-Learning Collaborator, Movie Director, Film Producer, Built-In Studio Editor, Trend-Driven Social Publisher (YouTube / Instagram / Facebook), and Sellable Course Factory**—engineered for **high creative quality at minimal AI credit cost**, supporting **Movies, Series, Anime, Cartoons, Learning Tutorials, and complete Educational/Tech Courses**.

---

## 1. High-Level Architecture

```mermaid
flowchart TD
    subgraph Client["Frontend (Studio Web App — Next.js)"]
        UI["Unified Workspace<br/>(Novel/Script Editor, Story Bible, Budget Grid, Course Builder)"]
        VED["Built-In Media & Timeline Editor<br/>(Scenes, Storyboards, Voice, Captions, Cuts)"]
        TREND_UI["Trend Radar & Content Calendar<br/>(VidIQ-Style Scores, Hooks, SEO, Scheduler)"]
    end

    subgraph API["Backend API & Orchestration (FastAPI)"]
        GW["REST + SSE Gateway<br/>(Auth, Credits, Rate Limits)"]
        ROUTER["Smart Model Router<br/>(Tier 0–3 LLM & Image Selection)"]
        ORCH["Async Workflow Orchestrator<br/>(Redis Queue + Workers)"]
        OAUTH["OAuth & Token Vault<br/>(Encrypted Social Tokens + Auto-Refresh)"]
    end

    subgraph Agents["Role-Based AI Agents"]
        NOV["Novelist & Screenplay"]
        DIR["Director & Storyboard"]
        PRD["Producer & Budget"]
        CHR["Character Forge<br/>(Image-First / Auto-Gen)"]
        CON["Continuity & Gap Filler"]
        LRN["Learner & Style Engine"]
        CRS["Course Architect<br/>(Curriculum, Quizzes, Slides, Labs)"]
        TRD["Trend & SEO Analyst<br/>(Keywords, Hooks, Thumbnails)"]
    end

    subgraph Social["Direct Platform Integrations"]
        YT["YouTube API v3<br/>(Data, Analytics, Upload)"]
        IG["Instagram Graph API<br/>(Reels, Posts, Insights)"]
        FB["Facebook Graph API<br/>(Pages, Videos, Reels, Insights)"]
    end

    subgraph Data["Storage & Memory Layer"]
        PG[("PostgreSQL + pgvector<br/>(Entities, Scenes, Courses, Trends, Embeddings)")]
        OBJ[("Object Storage (S3 / GCS / R2)<br/>(Images, Video, Audio, Course Packs)")]
        REDIS[("Redis<br/>(Queues, Trend Cache, Token Budgets)")]
    end

    subgraph Providers["AI & Media Processing (Swappable)"]
        LLM["Tiered LLMs via LiteLLM<br/>(Tier 1 Cheap → Tier 3 Flagship)"]
        IMG["Image / Vision APIs<br/>(Draft → Upscale / Ref Lock)"]
        FFMPEG["Render Worker (FFmpeg)<br/>(Timeline Assembly, Subtitles, Export)"]
    end

    UI <--> GW
    VED <--> GW
    TREND_UI <--> GW
    GW --> ORCH
    GW --> OAUTH
    OAUTH <--> Social
    ORCH --> Agents
    Agents <--> Data
    Agents --> ROUTER
    ROUTER --> Providers
    ORCH --> FFMPEG
    FFMPEG <--> OBJ
```

---

## 2. Supported Content Formats (Unified Format Profiles)

Every project selects a **Format Profile** that configures structure, visual style, pacing, AI prompts, editor tracks, and export targets automatically:

| Format | Default Structure | Visual / Character Style | Key Specialized Outputs |
| :--- | :--- | :--- | :--- |
| **Movie** | 3-Act / Save the Cat / Hero's Journey | Live-action cinematic references | Feature screenplay, shot list, ATL/BTL budget, shooting schedule |
| **Series** | Season → Episode → Act → Scene | Persistent cast & location bible across episodes | Season arc map, episodic scripts, cliffhanger & continuity tracker |
| **Anime** | Season/Cour → Episode → Beat / Sakuga Keyframes | Anime/Manga style lock, expressive sheets | Anime script, panel/keyframe prompts, multi-language dub/sub scripts |
| **Cartoon** | Episode (11-min / 22-min) → Gag/Story Beats | Stylized 2D/3D turnaround sheets | Voice-acting direction, visual gags, kid-safe/brand-safe checks |
| **Learning Tutorial** | Hook → Concept → Demo → Recap → CTA | Clean diagrams, screen-mock prompts, slide cards | YouTube/Reels/Shorts script, chapter timestamps, code/step notes |
| **Complete Tech / Ed Course** | Course → Module → Lesson → Video / Lab / Quiz | Consistent slide deck theme + instructor avatar | Full sellable course package (scripts, slides, code repos, quizzes, PDF workbook, landing page & sales copy) |

---

## 3. Core Application Modules

### A. Creative & Production Personas
| Persona / Module | Core Responsibilities |
| :--- | :--- |
| **Novelist** | Concept → Logline → World Bible → Chapters → Tone-matched prose & rewrites |
| **Screenplay & Dialogue** | Beat sheets, Fountain formatting, subtext-rich character-voiced dialogue |
| **Director** | Shot lists, camera angles/lenses, blocking, lighting, mood boards, storyboard prompts, runtime estimates |
| **Producer** | Script breakdown, line-item budget (ATL/BTL, INR/USD), stripboard schedule, AI credit forecasting |
| **Character Forge** | **If images given**: Vision extracts traits → locks visual profile + builds Character Bible.<br/>**If no images given**: Text concept → cheap draft portrait → approve → high-res turnaround sheet |
| **Continuity & Gap Filler** | Tracks timeline, props, injuries, locations, and plot threads. Finds gaps and writes **bridge, flashback, B-story, or non-continuity/alt-timeline scenes** |
| **Learner (Style Engine)** | Learns from user edit diffs, uploaded reference scripts/novels, and top-performing social posts (RAG + style rules—zero costly fine-tuning) |

### B. Built-In Studio Editor (Dual-Mode)
1. **Text & Script Editor**
   - Split-pane **Novel Prose + Fountain Screenplay** editor (TipTap / CodeMirror)
   - Inline AI tools: *Rewrite selection*, *Punch up dialogue*, *Fix pacing*, *Insert missing bridge scene*, *Generate shot list for beat*
   - Commenting, version snapshots, and tracked diffs (which also feed the **Learner**)
2. **Visual Timeline & Assembly Editor**
   - Browser-based multi-track timeline: **Visuals/Storyboards**, **Audio/Voiceover**, **Music/SFX**, **Subtitles/Captions**, **Slides/Code Overlays**
   - Drag-and-drop scene ordering synced with the script (edit order → updates script sequence metadata)
   - Auto-captions, aspect-ratio switcher (`16:9` YouTube/Course, `9:16` Shorts/Reels, `1:1` Feed), thumbnail designer, and server-side **FFmpeg render worker** for MP4 export.
   - *Credit-saving design*: Runs **browser-side preview** (HTML5/Canvas/WebCodecs) for free; only triggers the FFmpeg render worker on final export.

### C. Direct Social Integrations (YouTube, Instagram, Facebook)
- **User Account Linking (OAuth 2.0)**
  - **YouTube**: YouTube Data API v3 + YouTube Analytics API (channel stats, retention, CTR, video upload, thumbnail, tags, chapters, scheduled publish).
  - **Instagram**: Instagram Graph API via Meta OAuth (Business/Creator accounts — Reels/carousels publishing, captions, hashtag sets, reach/saves/shares insights).
  - **Facebook**: Facebook Graph API via Meta OAuth (Pages — videos, Reels, posts, scheduling, engagement & audience insights).
- **Security & Token Management**
  - Tokens encrypted at rest (envelope encryption / KMS) in a dedicated `social_accounts` table.
  - Background refresh worker keeps tokens valid; users can connect/disconnect accounts anytime with 1 click.
  - Strictly scoped OAuth permissions (only read analytics + publish on user confirmation).

### D. VidIQ-Style Trend Analysis & Content Planner
A dedicated **Trend Radar** that turns real data into ready-to-shoot content plans:
1. **Data Sources (Low-Cost Aggregation)**
   - User's own connected YouTube/IG/FB analytics (top performers, watch-time drops, audience peak hours).
   - Public trend signals (YouTube Data API search/trending endpoints, keyword autocomplete expansion, Google Trends / RSS / curated niche feeds).
   - Cached in Postgres/Redis with TTL (6–24 hrs) so repeated queries cost **zero extra API/AI credits**.
2. **Trend Scoring Engine (Deterministic Tier 0 — Free)**
   - Computes **Opportunity Score** = Search Demand × Growth Velocity ÷ Competition Density.
   - Analyzes title length, power words, hook strength, tag overlap, and posting-time performance.
3. **AI Trend-to-Content Planner (Tier 1 Cheap LLM)**
   - Generates **10+ ranked video/series/course ideas** tailored to the user's connected channel niche & trend score.
   - For each idea: **3 Viral Title Options**, **Opening 5-Second Hook**, **Thumbnail Concept + Visual Prompt**, **SEO Description/Tags**, and **Best Format (`Short/Reel`, `Long Tutorial`, `Series Ep`, `Course Module`)**.
   - 1-click **"Send to Studio"** creates a project/episode/lesson pre-loaded with outline, SEO metadata, and content calendar slot.

### E. Sellable Educational & Tech Course Factory
Designed to produce complete, market-ready courses users can sell on **Udemy, Teachable, Gumroad, Kajabi, YouTube Memberships, or their own site**:
- **Curriculum Architect**: Validates market demand using the Trend Radar → designs Modules → Lessons → Learning Objectives → Prerequisites → Estimated Duration.
- **Lesson Content Suite** (generated per lesson with user review checkpoints):
  - Teleprompter-ready **video script** + B-roll/visual cues
  - **Slide Deck** structure & export (PPTX / PDF / Markdown)
  - **Tech Course Extras**: Code examples, architecture diagrams (Mermaid/SVG), hands-on lab instructions, GitHub starter-repo scaffold
  - **Assessments**: Quizzes (MCQ with explanations), coding/practical assignments, capstone project rubric
  - **Student Materials**: Summary cheat sheets, downloadable PDF workbook
- **Launch & Monetization Kit**:
  - Course landing page copy, pricing tier suggestions, promo trailer script, short-form teaser Reels/Shorts (auto-scheduled to YouTube/IG/FB)
  - **Exports**: Structured ZIP bundle (`MP4` videos, `SRT/VTT` captions, `PDF` slides/workbook, `CSV/JSON` quizzes, `README/Markdown`, optional `SCORM` package).

---

## 4. Character Creation Pipeline (With or Without Images)

```mermaid
flowchart LR
    START["User Adds Character"] --> HAS_IMG{"Reference Image<br/>Provided?"}
    HAS_IMG -->|Yes| VIS["Vision Analysis<br/>(Once per Image)"]
    VIS --> TRAITS["Extract Structured Traits<br/>(Face, Age, Wardrobe, Style)"]
    TRAITS --> REF_LOCK["Save Image + Visual Descriptor Lock"]
    HAS_IMG -->|No| TEXT_DESC["Expand Idea / Story Role"]
    TEXT_DESC --> DRAFT_IMG["Low-Cost Draft Portrait"]
    DRAFT_IMG --> APPROVE{"User Approves?"}
    APPROVE -->|Regenerate| TEXT_DESC
    APPROVE -->|Yes| HQ_IMG["Final Portrait + Turnaround Pack"]
    REF_LOCK --> BIBLE["Generate Character Bible<br/>(Arc, Voice Signature, Relationships)"]
    HQ_IMG --> BIBLE
    BIBLE --> DB[("Postgres + pgvector")]
```

---

## 5. Non-Continuity & Missing Story Filler Engine

1. **Per-Scene Fact Extraction (Tier 1 cheap model, runs once per save)** → extracts `timeline_pos`, `characters_present`, `location`, `props_used`, `state_changes`, `open_threads`, `resolved_threads`.
2. **Deterministic Continuity Checks (Tier 0 — zero LLM credits)** → detects location overlaps, dead/injured character contradictions, missing props, large timeline gaps, and dangling plot threads.
3. **On-Demand Missing Scene Generator** → classifies gap as `bridge`, `flashback`, `b_story`, or `non_continuity / alt_timeline`. Sends **only** neighboring scene summaries + Character Voice Cards + Ledger facts (<2K tokens instead of 100K+).

---

## 6. Low-Credit, High-Quality Optimization Strategy

| Technique | How It Works | Expected Savings |
| :--- | :--- | :--- |
| **4-Tier Model Routing** | **Tier 0** (code/SQL): continuity checks, VidIQ-style scores, budget math, Fountain syntax.<br/>**Tier 1** (cheap/fast): trend ideation, outlines, summaries, quizzes, fact extraction.<br/>**Tier 2** (mid-tier): novel/script drafts, course lessons, shot lists.<br/>**Tier 3** (flagship): final climax/dialogue polish on demand only. | 60–80% cost cut |
| **Hierarchical Memory** | Never feed whole books/courses. Send only cached Bible + parent summary + adjacent scene summaries + relevant characters/facts. | 80–95% fewer input tokens |
| **Prompt Caching** | Cache System Persona, Style Guide, World Bible, and Course Theme across repeated generations. | 50–90% off cached tokens |
| **Patch / Diff Edits** | Editor rewrites only highlighted text/beats instead of regenerating whole chapters or lessons. | 70–90% fewer output tokens |
| **Two-Stage Media Gen** | Text concept → cheap draft portrait/storyboard → user approves → HQ render. Browser preview avoids wasted FFmpeg renders. | 60–85% media credit savings |
| **Shared Trend Cache** | Cache keyword scores & API trend pulls per niche/region (Redis/Postgres, 6–24h TTL). | 80–95% fewer API calls |
| **Live Credit Estimator** | Shows exact estimated credits *before* every heavy job + **Eco / Balanced / Director's Cut** toggle. | Predictable spend |

---

## 7. Core Data Model (PostgreSQL + pgvector)

```
users                   (id, email, tier, credit_balance, settings)
social_accounts         (id, user_id, platform[youtube|instagram|facebook], account_handle,
                         external_id, encrypted_access_token, encrypted_refresh_token, expires_at, scopes)
social_metrics          (id, social_account_id, content_id, date, views, likes, comments, shares, watch_sec, ctr)
trend_topics            (id, region, niche, keyword, search_volume_est, velocity_score, competition_score,
                         opportunity_score, source_json, cached_until)
content_calendar        (id, user_id, project_id, story_node_id, platform, title_variants_json, hook,
                         seo_tags_json, scheduled_at, publish_status, external_post_id)

projects                (id, user_id, title, format[movie|series|anime|cartoon|tutorial|course],
                         genre_or_niche, logline, style_profile_json, budget_cap_credits)
story_nodes             (id, project_id, parent_id, level[season|module|act|chapter|episode|lesson|scene],
                         order_idx, canon_status[canon|bridge|non_continuity|alt], title, summary,
                         content, fountain_text, metadata_json, embedding)
timeline_tracks         (id, project_id, story_node_id, track_type[visual|audio|music|subtitle|overlay],
                         clips_json, duration_sec, aspect_ratio)
render_jobs             (id, project_id, story_node_id, format[mp4|scorm|zip|pdf], status, output_url)

characters              (id, project_id, name, role, bio, arc, voice_rules_json, visual_descriptor_json,
                         source_type[uploaded|generated], embedding)
character_assets        (id, character_id, asset_type[input|draft|portrait|turnaround], storage_url, seed, prompt_hash)
continuity_facts        (id, project_id, scene_node_id, timeline_pos, entities_json, state_changes_json,
                         open_threads_json, resolved_threads_json)
continuity_gaps         (id, project_id, gap_type, severity, description, suggested_scene_brief, status)
shots                   (id, scene_node_id, shot_number, camera, lens, blocking, lighting, duration_sec, storyboard_url)
budget_items            (id, project_id, scene_node_id, category, label, qty, unit_cost, total_cost, is_auto_estimated)

course_assets           (id, project_id, lesson_node_id, asset_type[slides|code_lab|quiz|assignment|workbook|sales_page],
                         content_json, storage_url)
style_rules             (id, user_id, project_id, source[explicit|edit_diff|reference|social_perf], rule_text, weight)
jobs                    (id, user_id, project_id, job_type, status, est_credits, actual_credits, error)
usage_ledger            (id, user_id, project_id, job_id, provider, model, input_tokens, output_tokens,
                         cached_tokens, image_units, render_seconds, cost_usd, credits_charged, created_at)
```

---

## 8. Infrastructure & Tech Stack Blueprint

| Layer | Recommended Choice | Why |
| :--- | :--- | :--- |
| **Frontend** | Next.js (React + TypeScript) + Tailwind CSS + TipTap/CodeMirror + HTML5/Canvas timeline preview | Fast UI, streaming AI responses, built-in dual text & media editor |
| **Backend API** | Python **FastAPI** | Best AI/LLM ecosystem, Pydantic structured outputs, Fountain/PDF/FDX/PPTX/XLSX exports |
| **Async Workers** | Redis + Celery / ARQ | Separate queues for `fast-llm`, `heavy-llm`, `image-gen`, `social-sync`, and `ffmpeg-render` |
| **Video Rendering** | Dedicated **FFmpeg** worker container | Cost-effective MP4/SRT/aspect-ratio rendering only when user clicks Export |
| **Database** | **PostgreSQL 16 + `pgvector`** | Single DB for relational records, JSONB, full-text search, trends, and vector embeddings |
| **Object Storage** | Cloudflare R2 / GCS / AWS S3 | Zero-egress (R2) or low-cost storage for images, videos, slides, and sellable course ZIPs |
| **Cache & Quotas** | Redis | Job queues, trend caching, rate limits, atomic credit reservation |
| **LLM Gateway** | **LiteLLM** | Config-driven swapping across Gemini, OpenAI, Anthropic, and open-weights models |
| **Secrets / OAuth Vault** | Cloud KMS / Envelope Encryption | Protects YouTube, Instagram, and Facebook OAuth tokens at rest |
| **Observability** | OpenTelemetry + Sentry + `usage_ledger` | Exact per-user, per-feature cost tracking & social sync health monitoring |

### Scaling Path
- **MVP**: Single managed Postgres+pgvector, serverless containers (Cloud Run / Railway / Fly.io), Upstash Redis, R2/GCS bucket, Vercel/Cloud Run frontend. Minimal idle cost.
- **Growth**: Dedicated GPU/CPU FFmpeg render pool, Postgres read replica + HNSW indexes, CDN for media/course downloads, provider fallback circuit breakers.

---

## 9. Phased Implementation Roadmap

### Phase 1 — Core Studio & Editor (MVP)
- Repo setup (`apps/web`, `services/api`, `services/worker`, `infra/docker-compose.yml`)
- Auth, Projects with **Format Profiles** (`movie`, `series`, `anime`, `cartoon`, `tutorial`, `course`)
- Smart Model Router (Tier 0–3), `usage_ledger`, credit estimator & Eco/Balanced/Director's Cut modes
- Hierarchical Story/Course Tree + **Built-In Text/Script Editor** (Prose + Fountain + patch-based AI edits)

### Phase 2 — Character Forge & Visual Timeline Editor
- Image upload → Vision analysis → Character Bible + visual lock; No-image → draft → approve → turnaround sheet
- **Visual Timeline Editor** (browser preview, scene ordering, audio/caption tracks, `16:9`/`9:16` presets) + FFmpeg export worker

### Phase 3 — Social Integrations & VidIQ-Style Trend Planner
- OAuth 2.0 integrations: **YouTube**, **Instagram**, and **Facebook** (encrypted token vault + auto-refresh)
- **Trend Radar**: Cached keyword/trend scoring (Tier 0 deterministic), hook/title/thumbnail analyzer, SEO tags
- **Content Calendar**: Trend → 1-click project/script → scheduled publish & post-publish analytics feedback loop

### Phase 4 — Continuity Engine, Director, Producer & Learner
- Per-scene fact extraction + Tier 0 continuity checker + **Missing Story / Non-Continuity Scene Filler**
- **Director**: Shot lists, camera/lighting notes, storyboards
- **Producer**: Budget sheet (ATL/BTL, INR/USD), stripboard schedule, XLSX/PDF exports
- **Learner**: Automatic edit-diff + social-performance learning loop

### Phase 5 — Complete Sellable Course Factory
- Curriculum Architect (validated by Trend Radar)
- Lesson generator: scripts + **Slide Decks (PPTX/PDF)** + **Code Labs/Diagrams** + **Quizzes/Assignments** + **PDF Workbook**
- Landing page/sales copy, promo Shorts/Reels generator, and **Udemy/Teachable/Gumroad/SCORM ZIP export**

---

## 10. Suggested Repository Layout for `AI_Movie`

```text
AI_Movie/
├── apps/
│   └── web/                 # Next.js UI (Editor, Timeline, Characters, Trends, Calendar, Course Builder)
├── services/
│   ├── api/                 # FastAPI (REST + SSE + OAuth callbacks)
│   │   ├── app/
│   │   │   ├── agents/      # novelist, screenplay, director, producer, character, continuity, learner, course, trend
│   │   │   ├── core/        # config, auth, token_vault, router (tiers), credits, cache
│   │   │   ├── social/      # youtube, instagram, facebook OAuth + analytics + publish clients
│   │   │   ├── db/          # SQLAlchemy models, Alembic migrations, pgvector
│   │   │   ├── exports/     # fountain, fdx, pdf, epub, pptx, xlsx, scorm_zip
│   │   │   └── main.py
│   ├── worker/              # Async workers (LLM jobs, vision, trend sync, continuity scan, edit-diff learner)
│   └── renderer/            # FFmpeg worker (video assembly, subtitles, 16:9 / 9:16 exports)
├── infra/
│   ├── docker-compose.yml   # Local dev (postgres+pgvector, redis, api, worker, renderer, web)
│   └── terraform/           # Production IaC (optional)
└── README.md
```
