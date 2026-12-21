---
title: "From Low-Cost Gemini Deep Research to DaVinci Resolve: An End-to-End AI Video Pipeline"
excerpt: "Pair low-cost Gemini Deep Research with Antigravity and davinci-resolve-mcp to turn structured research, chapter markers, and verified citations directly into a DaVinci Resolve Studio rough cut."
date: 2026-12-21T12:50:00-05:00
last_modified_at: 2026-12-21T12:50:00-05:00
header:
  overlay_image: /assets/images/posts/gemini-deep-research-davinci-mcp-hero.webp
  teaser: /assets/images/posts/gemini-deep-research-davinci-mcp-hero.webp
  og_image: /assets/images/posts/gemini-deep-research-davinci-mcp-hero.webp
  image_description: "End-to-end AI video pipeline from Gemini Deep Research into Antigravity IDE and DaVinci Resolve Studio over MCP"
  overlay_filter: "0.6"
categories:
  - How-To & Guides
tags:
  - Gemini
  - Deep Research
  - Antigravity
  - DaVinci Resolve
  - MCP
  - Video Editing
  - AI
  - Automation
toc: true
---

In my [previous post on automating DaVinci Resolve with Antigravity and MCP](/posts/2026-11-17-davinci-resolve-antigravity-mcp/), I covered how to wire `davinci-resolve-mcp` into Antigravity so the agent handles bin scaffolding, local Whisper transcription, and dead-air trimming.

That solves the **bottom half** of video production. The **top half** — researching a technical topic, checking primary sources, structuring chapters, planning B-roll, and translating citations into lower-thirds — still eats hours before you ever open Resolve.

The fix is connecting **low-cost Gemini Deep Research** directly into your **Antigravity + `davinci-resolve-mcp`** workspace through a single machine-readable production spec. Research happens cheaply in the cloud; every frame of footage stays 100% local.

![Gemini Deep Research to DaVinci Resolve Studio MCP Pipeline](/assets/images/posts/gemini-deep-research-davinci-pipeline.svg){: .align-center style="max-width: 100%; border-radius: 12px; margin: 2rem auto; display: block;"}
*End-to-end pipeline: low-cost Gemini Deep Research outputs a structured `production_spec.json` that Antigravity translates into bins, chapter markers, tightened A-roll, B-roll selects, and Text+ citations in DaVinci Resolve Studio.*

---

## 1. Three Ways to Run Gemini Deep Research on a Budget

"Deep Research" does not have to mean burning $5+ per video on unconstrained agentic loops. The real cost driver in Gemini Deep Research is rarely raw input tokens — **implicit and explicit context caching** typically covers 50% to 70% of input tokens across long loops. The hidden multiplier is **Google Search grounding** (billed at **$14 per 1,000 search queries** on Gemini 3+ models after the monthly free allowance) plus **thinking tokens** metered as output.

Pick the tier that matches your publishing cadence:

| Approach | Typical Cost / Video | How It Works | Best For |
|---|---|---|---|
| **Gemini 3 Flash + Search Grounding (DIY)** | **$0 – $0.20** | 5,000 free search queries/month, then $14/1k queries. Scoped 10–15 query pass returning structured JSON/Markdown. | Repeatable technical breakdowns, structured shotlists, scripted API runs. |
| **Google AI Pro Plan** | **$19.99/mo flat** | Built-in Gemini Deep Research in the Gemini app; export the cited report to Markdown and drop it into `./research/`. | Solo creators shipping 8+ researched videos/month with predictable spend. |
| **Gemini Interactions API (`deep-research`)** | **$1 – $3** (Max: $3 – $7) | Fully autonomous multi-step agentic loop (~80–160+ grounded searches + reasoning tokens). | Headless/batch pipelines where you want zero manual copy-paste. |

> **Cost-Control Rule:** If you call the Interactions API or build a Flash grounding script, bound the search scope explicitly (*"prioritize official docs, GitHub releases, and post-2025 benchmarks; cap at 15 distinct sources"*) and log `Interaction.usage` after every run. Unbounded prompts easily trigger 80+ redundant web queries.
{: .notice--info}

---

## 2. The Missing Link: A Machine-Readable `production_spec.json`

Most creators stop once Deep Research hands them a 3,000-word essay. That prose is great for reading, but terrible as input to a timeline agent — Antigravity would have to guess chapter boundaries, invent B-roll cues, and hunt for source labels.

Instead, run one cheap final pass (Gemini Flash or directly inside Antigravity) to compile the research report into `./research/production_spec.json`:

```json
{
  "project_name": "2026_12_MCP_Pipeline_Demo",
  "fps": 24,
  "chapters": [
    {
      "id": "ch01_hook",
      "title": "Why Rough Cuts Still Waste Hours",
      "marker_color": "Blue",
      "anchor_phrase": "solves the bottom half of video production",
      "broll_cue": "screen_recording_resolve_bins",
      "citation": null
    },
    {
      "id": "ch02_cost_math",
      "title": "Search Grounding Is the Real Cost Multiplier",
      "marker_color": "Green",
      "anchor_phrase": "context caching covers fifty to seventy percent",
      "broll_cue": "pricing_table_overlay",
      "citation": "Source: Gemini API Pricing & Grounding Docs (2026)"
    }
  ]
}
```

Every field maps 1:1 to a DaVinci Resolve operation:

- **`anchor_phrase`**: lets Antigravity locate the exact timecode in your recorded A-roll using the local Whisper transcript.
- **`marker_color` + `title`**: drops color-coded chapter markers onto the timeline automatically.
- **`broll_cue`**: matches against tagged clips in your `03_BROLL` bin for video-only V2 layering.
- **`citation`**: drives verified **Text+** lower-thirds on V3 without manually retyping URLs or dates.

---

## 3. Why Compound MCP Tools Matter at This Scale

If you haven't set up `davinci-resolve-mcp` yet, follow the [3-minute setup in the first guide](/posts/2026-11-17-davinci-resolve-antigravity-mcp/#1-one-time-setup-under-3-minutes) (`npx davinci-resolve-mcp setup` + `doctor`).

Once you move from "create a bin" to assembling an entire researched video, **tool architecture directly affects reliability and token cost**. Exposing 100+ raw Resolve Scripting API methods to an LLM bloats the system prompt and encourages fragile multi-call chains.

`davinci-resolve-mcp` avoids that with a **compound tool pattern**:

1. **Action-enum compound tools**: `media_pool`, `timeline`, `edit_engine`, `media_analysis`, and `resolve_control` bundle related operations under explicit schemas so the agent never hallucinates method names.
2. **Operation envelopes**: complex timeline operations return structured `_operation` status (`success`, `partial`, `failed`), letting Antigravity recover cleanly instead of corrupting a timeline mid-batch.
3. **Out-of-band local compute**: Whisper speech-to-text, FFmpeg silence stripping, and frame sampling run locally on your machine, keeping raw media out of cloud APIs and out of the LLM context window.

---

## 4. The Four-Stage Handoff Inside Antigravity

With `./research/production_spec.json` and `./raw_footage` in the same workspace, Antigravity executes the rough cut in four passes:

### Stage 1: Spec-Driven Scaffolding
Antigravity reads `fps` and `project_name` from `production_spec.json`, creates the `01_RAW_VIDEO`, `02_AUDIO_ASSETS`, `03_BROLL`, and `04_TIMELINES` bins via `media_pool`, and builds a matching timeline (`V1_A_Roll`, `V2_B_Roll`, `V3_Titles`, `A1_Dialogue`, `A2_Music`, `A3_SFX`).

### Stage 2: Local Transcription & Dead-Air Tightening
Run `media_analysis` with local Whisper transcription and vision sampling on `01_RAW_VIDEO` and `03_BROLL`. Open the local Control Panel (`http://127.0.0.1:8765`) to review selects (`I`) and rejects (`X`). Then run `edit_engine(action="plan_tighten")` to strip dead air below `-45dB` on A-roll.

### Stage 3: Transcript-Aligned Markers & B-Roll Layering
This is where the research spec pays off. Antigravity matches each chapter's `anchor_phrase` against the local Whisper transcript timestamps, drops color-coded chapter markers onto the timeline, and uses `plan_selects` to place matching B-roll clips onto **V2 (video-only)** so camera scratch audio never collides with A1 dialogue.

### Stage 4: Verified Text+ Citations & Subtitles
For every chapter where `citation` is non-null, Antigravity places a styled **Text+** lower-third on **V3** aligned to the chapter marker and generates a synced subtitle track from the cleaned transcript.

---

## 5. Master Prompt to Copy Into Antigravity

Drop your compiled `production_spec.json` into `./research/` and paste this into Antigravity:

```text
Read ./research/production_spec.json and connect to my active DaVinci Resolve Studio project via davinci-resolve-mcp. Open the local Control Panel.

1. Use ffmpeg to normalize music tracks in ./music and strip leading/trailing silence below -45dB, saving WAVs to ./music/trimmed_ready.
2. Build Media Pool bins (01_RAW_VIDEO, 02_AUDIO_ASSETS, 03_BROLL, 04_TIMELINES), import matching folders, and create a timeline using project_name and fps from production_spec.json with V1_A_Roll, V2_B_Roll, V3_Titles and A1_Dialogue, A2_Music, A3_SFX.
3. Run media_analysis (local Whisper transcription + vision) on 01_RAW_VIDEO and 03_BROLL. Pause and let me review selects in the Control Panel before modifying the timeline.
4. After I confirm selects:
   - Run edit_engine(action="plan_tighten") on A-roll dialogue (-45dB threshold).
   - Match each chapter's anchor_phrase to transcript timecodes and add color-coded chapter markers.
   - Layer matching broll_cue clips onto V2 (video-only, no audio).
   - Add Text+ lower-third citations onto V3 for every chapter with a non-null citation field.
```

---

## 6. Cost Math: Local-First Stack vs. Typical AI Video SaaS

Here is what the recurring cost looks like for a creator producing **12 researched videos per month**:

| Capability | Typical Cloud AI SaaS Stack | This Pipeline |
|---|---|---|
| Deep Research & Citations | $20 – $60/mo | **$0 – $20/mo** (Gemini Flash grounding free tier or AI Pro) |
| AI Transcription & Silence Removal | $24 – $40/mo (Descript / cloud editors) | **$0/mo** (Local Whisper + FFmpeg via MCP) |
| NLE & Color / Fairlight | $23/mo (Premiere) | **$0/mo** after one-time $295 DaVinci Resolve Studio license |
| Agentic Orchestration | Extra seat/credits | **Antigravity IDE** + open-source `davinci-resolve-mcp` |
| **Raw Media Privacy** | Uploaded to third-party clouds | **100% local** |

---

## 7. Four Guardrails Worth Following

1. **Fact-check citations before burning them into V3.** Grounded Deep Research is dramatically more accurate than ungrounded LLM prose, but URLs move and benchmark numbers age. Review `production_spec.json` once before Antigravity generates Text+ overlays.
2. **Always pause at the Control Panel gate.** Never let an agent auto-cut unreviewed takes. Checking selects at `http://127.0.0.1:8765` takes two minutes and prevents bad takes from propagating into markers and B-roll.
3. **Rely on Timeline History snapshots.** Every `edit_engine` batch logs a snapshot in the local Control Panel for one-click rollback, alongside standard `Cmd+Z` / `Ctrl+Z` in Resolve.
4. **Stop automating where taste begins.** Let the pipeline take you from blank project to a 70% rough cut with markers, B-roll, and citations in place. Pacing tweaks, Fairlight sidechain compression, and node-based color grading still belong to your eyes and ears.

---

## Frequently Asked Questions

### Does Gemini ever see my raw video footage?
No. Gemini only handles text-based web research and compiling `production_spec.json`. All video transcription (Whisper), frame sampling, and audio processing (FFmpeg) run locally through `davinci-resolve-mcp`.

### Can I run this with the free version of DaVinci Resolve?
No. External scripting API access (`ResolveScript`), which `davinci-resolve-mcp` depends on, requires **DaVinci Resolve Studio**.

### Should I use the Gemini Interactions API or Gemini 3 Flash with Search Grounding?
If you want the lowest per-video cost and clean JSON output for `production_spec.json`, start with **Gemini 3 Flash + Google Search Grounding** (5,000 free search queries/month, then $14 per 1,000 queries). Use the **Interactions API Deep Research agent** when you need deep multi-hop synthesis across 50+ sources and don't mind $1–$3 per run.

### Where do I find the initial DaVinci Resolve MCP setup steps?
See the companion guide: [Automating DaVinci Resolve with Antigravity and MCP](/posts/2026-11-17-davinci-resolve-antigravity-mcp/), or check my [Antigravity IDE setup guide](/posts/2026-06-03-antigravity-flutter-setup/).

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "From Low-Cost Gemini Deep Research to DaVinci Resolve: An End-to-End AI Video Pipeline",
  "description": "Pair low-cost Gemini Deep Research with Antigravity and davinci-resolve-mcp to turn structured research, chapter markers, and verified citations directly into a DaVinci Resolve Studio rough cut.",
  "image": "https://zobairshahadat.com/assets/images/posts/gemini-deep-research-davinci-mcp-hero.webp",
  "author": {
    "@type": "Person",
    "name": "Zobair",
    "url": "https://zobairshahadat.com"
  },
  "publisher": {
    "@type": "Person",
    "name": "Zobair"
  },
  "datePublished": "2026-12-21T12:50:00-05:00",
  "dateModified": "2026-12-21T12:50:00-05:00",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://zobairshahadat.com/posts/2026-12-21-gemini-deep-research-davinci-resolve-mcp/"
  },
  "keywords": [
    "Gemini Deep Research",
    "Google Search Grounding",
    "Antigravity",
    "DaVinci Resolve Studio",
    "Model Context Protocol",
    "MCP",
    "Video Editing Automation",
    "Whisper AI",
    "FFmpeg"
  ]
}
</script>
