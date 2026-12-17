# 🤖 Social Media AI Team

### A 16-agent AI social media agency that runs as one Claude skill

Built by **[Rahul Singh Rajput](https://github.com/Rahul09com)** · [Rahul09.com](https://rahul09.com)

![Agents](https://img.shields.io/badge/AI_Agents-16-6C2BD9?style=for-the-badge)
![Stages](https://img.shields.io/badge/Pipeline-6_Stages-E0337A?style=for-the-badge)
![Platforms](https://img.shields.io/badge/Research_Platforms-10-FF8C59?style=for-the-badge)
![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

---

## 📌 What it does

You are the **CEO**. Claude becomes the **Agency Director** and runs 15 specialist AI agents for you: research, strategy, scripts, captions, designs, videos, SEO, quality control, publishing, community replies, lead generation and analytics.

Each agent hands its output to the next one, and a **Quality Controller** checks every item before anything reaches you for approval. Nothing is published without your **"approve"**.

It works in **Hindi, Hinglish or English**, whichever language you write in.

---

## 🔄 The 6-stage pipeline

```mermaid
flowchart LR
    CEO([👤 CEO]) --> D[🎯 Agency Director]
    D --> S1[1 · Research<br/>Research Manager<br/>Competitor Analyst<br/>Trend Hunter]
    S1 --> S2[2 · Strategy<br/>Content Strategist<br/>Social Media Manager]
    S2 --> S3[3 · Writing<br/>Script Writer<br/>Copywriter]
    S3 --> S4[4 · Creative<br/>Graphic Designer<br/>Video Editor]
    S4 --> S5[5 · SEO & QC<br/>SEO Specialist<br/>Quality Controller]
    S5 --> S6[6 · Approve & Publish<br/>Publishing Manager]
    S6 --> CEO
    S6 --> O[♻️ Ongoing<br/>Community Manager<br/>Lead Generation<br/>Analytics Manager]
    O -. learnings .-> S2
```

Agents inside a stage work in parallel; a stage starts only when the stage before it is done.

---

## 👥 The team

| # | Agent | Stage | Output |
|---|---|---|---|
| 1 | Agency Director | All | Task plan + CEO report |
| 2 | Research Manager | 1 · Research | Research Brief |
| 3 | Competitor Analyst | 1 · Research | Competitor table |
| 4 | Trend Hunter | 1 · Research | Trend list with source + expiry |
| 5 | Content Strategist | 2 · Strategy | Content Calendar |
| 6 | Social Media Manager | 2 · Strategy | Platform Playbook |
| 7 | Script Writer | 3 · Writing | Reel / Short / video scripts |
| 8 | Copywriter | 3 · Writing | Captions, headlines, CTAs |
| 9 | Graphic Designer | 4 · Creative | Posts, carousels, thumbnails |
| 10 | Video Editor | 4 · Creative | Videos or edit plans |
| 11 | SEO Specialist | 5 · SEO & QC | Keywords, hashtags, alt text |
| 12 | Quality Controller | 5 · SEO & QC | PASS / FIX / REJECT per item |
| 13 | Publishing Manager | 6 · Publish | Approval queue + publish log |
| 14 | Community Manager | Ongoing | Reply drafts |
| 15 | Lead Generation Agent | Ongoing | Lead sheet |
| 16 | Analytics Manager | Ongoing | Weekly / monthly report |

---

## ⌨️ Commands

| Command | What runs |
|---|---|
| `TEAM START` / "poori team chalao" | Full pipeline, stages 1 → 6 (default: 7 days) |
| `RESEARCH START` | Stage 1 → Research Brief |
| `PLAN START` / "calendar banao" | Stages 1–2 → Content Calendar |
| `CONTENT START` | Stages 3–5 for calendar items |
| `CREATIVE START` | Stage 4 for written items |
| `PUBLISH START` | Stage 6, approved items only |
| `COMMUNITY START` | Comment/DM replies + lead capture |
| `REPORT START` | Weekly / monthly analytics report |
| `STOP` / `PAUSE` / `RESUME` | Stop or resume the run |

---

## 🌐 Platforms covered

Instagram · YouTube · Facebook · LinkedIn · X · Threads · Pinterest · Reddit / Quora · Google Search & Trends · TikTok *(skipped for India-only audiences)*

---

## ✅ Built-in quality and safety

Every content item passes an 8-point **Quality Controller** checklist:

1. **Facts:** every number or claim has a source
2. **Copyright:** no copied captions, unlicensed music or copyrighted characters
3. **Brand:** voice, colours, fonts, logo
4. **Language:** grammar, spelling, humanizer pass (no AI clichés)
5. **Platform specs:** 1080×1920 Reels, 1080×1350 feed, 1280×720 thumbnails
6. **SEO:** keyword in hook, 3–5 relevant hashtags, alt text
7. **Policy & law:** ad disclosures, regulated niches (finance, health, crypto, gaming)
8. **CTA & links:** one clear CTA, working links

**Approval first:** manual approval by default. Auto-publish only under a written standing rule from the CEO, and never for complaints, DMs, paid ads or regulated niches.

**Real data only:** analytics use real numbers; the team never invents metrics.

---

## 🧰 Tools it can use

| Area | Tools |
|---|---|
| Research | Web search, Firecrawl, vidIQ, Apify, Semrush |
| Design & Video | Canva, Adobe Express, Figma, Orshot, Magnific, ElevenLabs, Remotion |
| Publishing | Buffer, Metricool, Typefully, Instagram, vidIQ |
| Analytics | Windsor.ai, Metricool, vidIQ, Instagram Insights |
| Records | Google Sheets |

The skill uses only the tools that are connected; when one is missing, it delivers a production-ready brief instead and says so.

---

## 🚀 How to use

1. Download `SKILL.md` from this repo.
2. Add it as a skill in Claude, in a folder named `social-media-ai-team`.
3. Type **`TEAM START`** and give your brand details: name, niche, platforms, audience and voice.

---

## 📬 Contact

[![Website](https://img.shields.io/badge/Website-rahul09.com-6C2BD9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://rahul09.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-rahulsingh--digital-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rahulsingh-digital)
[![Email](https://img.shields.io/badge/Email-techsamad1032@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:techsamad1032@gmail.com)
