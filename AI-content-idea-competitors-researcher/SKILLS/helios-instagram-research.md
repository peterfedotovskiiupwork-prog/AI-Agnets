# Helios Instagram Content Research Skill

**name:** helios-instagram-research
**description:** On-demand short-form video trend research + Helios video playbook generator. Scans Instagram, YouTube Shorts, and TikTok for content patterns active in the last 20–30 days, then outputs a specific filmable idea list for the Helios team (Peter, Max, Marvin). Saves a dated .md file to the OUTPUT folder each run.
**version:** 1.0.0
**author:** Helios
**tags:** [instagram, content, research, video, social-media, helios, playbook]

---

## Overview

This skill powers Helios's social media content pipeline. When triggered, it researches what short-form video content is actually performing right now across Instagram Reels, YouTube Shorts, and TikTok — then translates those findings into a specific, filmable 15–20 video idea list for a three-person team: Peter (founder/dev), Max (sales/co-founder), Marvin (business manager).

The output is saved as a dated `.md` file inside an `OUTPUT/` folder in this project directory. The folder is created once on the first run and reused every subsequent time.

---

## When to Use

- You want a fresh batch of video ideas for Helios
- You're planning next week's or next month's content
- You want to know what hooks and formats are working right now in your niches
- You've run out of ideas or the last batch feels stale

## When NOT to Use

- You already have a playbook from the last 2–3 weeks that hasn't been fully filmed
- You want long-form YouTube strategy (this is short-form only)
- You're researching competitors for a client (use web-research instead)

---

## Team Context

| Person | Role | On-camera style |
|--------|------|----------------|
| Peter | Founder, developer, films/edits all content | Technical explanations, behind-the-scenes builds, process walkthroughs |
| Max | Co-founder, sales | Client calls, cold outreach, negotiation, relationship-building content |
| Marvin | Business manager | Strategy, economics, marketing, client presentation content |
| All three | Appears together for culture/team content | Banter, reactions, day-in-the-life, debates |

**Brand voice:** Real, unscripted, alive — mix of casual/joking and serious/informative. No corporate tone. Founder-led, startup vlog energy.

**Studio:** Helios — B2B web design studio (Figma + Webflow + AI workflows) serving local businesses in a ~30km radius.

---

## Instructions

### Step 1 — Set Up OUTPUT Folder

Before writing any output, check if an `OUTPUT/` folder exists inside this project directory. If it does not exist, create it. Do not create it again on subsequent runs. All research files go there.

Name the output file using today's date in `YYYY-MM-DD` format:
```
OUTPUT/YYYY-MM-DD-helios-playbook.md
```

---

### Step 2 — Research Phase (last 20–30 days only)

Search across **Instagram Reels**, **YouTube Shorts**, and **TikTok** for short-form content published in the last 20–30 days. Do not include content outside this window. Flag anything with an unverifiable date as `[unverified date]` and exclude it from recommendations.

**Niches to scan — go broad, not just web design:**
- Startup founders / co-founder dynamics
- Agency owners / freelancers
- Sales professionals (cold outreach, objection handling, client calls)
- SaaS builders / indie hackers
- AI tool creators and AI workflow demonstrators
- Developers and designers (any stack, any niche)
- Business vloggers / day-in-the-life creators
- Productivity and workflow creators
- Small team / studio content

**Cross-niche rule:** Actively look outside the Webflow/web design bubble. A hook format that works for a sales creator or a SaaS founder transfers directly to Helios content. Pull patterns from wherever they're performing.

**For each platform, research:**
- What hooks worked in the first 3 seconds
- What formats drove the most engagement: talking head, screen recording, B-roll montage, voiceover, reaction, POV, split-screen
- What topics generated comments and shares (controversy, relatability, value, humor)
- Editing pacing and style that stood out (cuts per second, text overlays, transitions)
- Whether humor or straight value outperformed in each niche
- Solo founder vs. group content — which performed better and why

**Standout accounts:** If you find a creator whose content is genuinely exceptional and directly relevant to what Helios should be doing, call them out by handle with a one-line note on why they're worth watching. Do not fabricate accounts — only name ones you can confirm exist and are active.

**Do not fabricate:** Do not invent view counts, creator names, or video examples. Write `[uncertain]` next to any claim you cannot verify from a real source.

---

### Step 3 — Build the Helios Playbook

Generate **15–20 specific, filmable video ideas** for the Helios team. Every idea must pass this filter: could this video only be made by Helios, or could any team anywhere make it? If it's generic, cut it.

**Each idea must include:**
- **Concept:** One-line description of what the video is
- **Who films it:** Peter solo / Max solo / Marvin solo / All three
- **Platform:** Instagram Reels (primary), YouTube Shorts, TikTok, or multi-platform
- **Hook line:** The exact first sentence or on-screen text to open the video
- **Tone:** Joking / Serious / Mix

**Distribution target:**
- At least 4 ideas per person solo
- At least 3 ideas featuring all three together
- At least 10 of the 15–20 ideas should be Instagram-primary

**Filmable-tomorrow rule:** Every idea must be specific enough that Peter could film it tomorrow with no additional planning. No concepts like "show your process" or "share a tip." Real scenarios, real moments, real conversations the team actually has.

---

## Output Format

Save the following structure to `OUTPUT/YYYY-MM-DD-helios-playbook.md`:

```markdown
# Helios Content Playbook — [DATE]
Research window: last 20–30 days | Generated: [DATE]

---

## SECTION 1 — WHAT IS WORKING RIGHT NOW

### Instagram Reels
[4–6 patterns, each with: Format | Hook style | Why it worked | Example if available]

### YouTube Shorts
[4–6 patterns]

### TikTok
[4–6 patterns]

### Standout Accounts to Watch
[Only if genuinely relevant — handle + one-line reason]

---

## SECTION 2 — HELIOS VIDEO PLAYBOOK

### Peter Solo
[Ideas]

### Max Solo
[Ideas]

### Marvin Solo
[Ideas]

### All Three Together
[Ideas]

---

*Research flags: any [unverified date] or [uncertain] items noted inline*
```

---

## Constraints

- Only content from the last 20–30 days counts as trend data
- Do not recommend generic ideas that could apply to any team anywhere
- Do not fabricate creators, view counts, or examples
- Do not include evergreen advice unless tied to a specific recent observed pattern
- Keep the playbook grounded in what is actually filmable with a phone and basic editing — Helios is not a production studio

---

## Common Mistakes to Avoid

- Limiting research to only Webflow or web design content (go broader)
- Recommending ideas that require props, sets, or actors Helios doesn't have
- Including content older than 30 days in the trend analysis
- Writing hook lines that sound scripted or corporate — keep them raw
- Assigning ideas to the wrong person (check the team context table above)

---

## Related Skills

- `web-research` — for general online research not specific to this pipeline
- `content-research-writer` — for writing full scripts or captions after the playbook is set

---

## References

### Context Files (always load before running research)

| File | What it contains |
|------|-----------------|
| `CONTEXT/CONTEXT-project.md` | Full task prompt, constraints, output format, and research window — the core instruction set for every research run |
| `CONTEXT/CONTEXT-me.md` | Peter's role and responsibilities as founder and sole video producer |
| `CONTEXT/CONTEXT-team.md` | Full team breakdown — Max (sales), Peter (dev/media), Marvin (business) — roles, responsibilities, and what each person actually does |
| `CONTEXT/CONTEXT-brand.md` | Helios brand description — who they serve, how they work, what makes them different |
| `CONTEXT/CONTEXT-goals.md` | Year-one goals — making the company real, first $1000 from outside the network, building local Instagram presence |

### Project Structure

```
AI-content-idea-competitors-researcher/
├── CONTEXT/                        # Load these before every research run
│   ├── CONTEXT-project.md          # Main task prompt and constraints
│   ├── CONTEXT-me.md               # Peter's context
│   ├── CONTEXT-team.md             # Full team context
│   ├── CONTEXT-brand.md            # Brand identity
│   └── CONTEXT-goals.md            # Business goals
├── SKILLS/
│   ├── helios-instagram-research.md  # This file
│   └── web-research.md               # General research methodology
├── BRAND-ASSETS/
│   └── brand-logo.jpg
└── OUTPUT/                         # Created on first run, all playbooks saved here
    └── YYYY-MM-DD-helios-playbook.md
```

### External Sources to Prioritize During Research

- Instagram Reels tab (sorted by recent/trending in each niche)
- YouTube Shorts feed filtered by upload date
- TikTok search by topic with "This week" filter
- Reddit: r/Entrepreneur, r/agency, r/founderscafe — for what people are reacting to
- Creator newsletters and Twitter/X threads that surface viral short-form examples
