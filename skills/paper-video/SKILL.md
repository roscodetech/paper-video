---
name: paper-video
description: Use when the user wants to turn a scientific paper into an annotated scrolling video — from a PubMed URL, PMID, PMCID, DOI/PDF URL, or local PDF. Renders a title card, smoothly pans/zooms to each key passage with a yellow highlight that animates in like a marker, and adds an optional voiceover. Triggers on phrases like "make a video of this paper", "video walkthrough of this study", "summarize this PubMed paper as a video", "narrate this paper", "highlight the key findings in a video".
---

# Paper Video

Turns a scientific paper into a 1080p MP4 that opens with a title card, then pans across each key passage with a yellow highlight that draws left-to-right like a marker, optionally narrated by a natural-sounding voice (edge-tts).

## When to Use

- "Make a video summary of this paper"
- "Turn this PubMed study into a narrated video"
- "Walk through the key findings of this paper as a video"
- "Build a paper explainer video with a voiceover"
- User pastes a PubMed/PMC URL, PMID, PMCID, or a path to a PDF and asks for a video

**Not for:** producing a full educational animation, generating diagrams, or doing peer review. Highlights are quote-anchored — they only land if the quoted text actually exists in the PDF.

## Script Location

The Python script `paper_video.py` lives in this skill's own directory (next to this `SKILL.md`). When invoking it, pass its absolute path. Below it is referred to as `<SCRIPT>`.

## Prerequisites (one-time)

```bash
pip install -r "<skill-dir>/requirements.txt"
```

`ffmpeg` and `ffprobe` must be on PATH.

## Workflow

Two CLI steps — `fetch` (download + extract), then `render` (build the video). Between them, Claude (you) writes a small `points.json` listing the key passages to highlight.

### Step 1 — Fetch

```bash
python <SCRIPT> fetch <input> --out <work_dir>
```

`<input>` can be:
- A PubMed URL (`https://pubmed.ncbi.nlm.nih.gov/12345678/`)
- A bare PMID (`12345678`)
- A PMC URL or PMCID (`PMC1234567`)
- A direct PDF URL (`https://.../paper.pdf`)
- A local PDF path

Produces in `<work_dir>/`:
- `paper.pdf` — the source PDF
- `meta.json` — title, authors, journal, year, DOI/PMID/PMCID (you can edit before render if the auto-extracted title is messy)
- `pages.json` — per-page text (use this to pick key passages)

If a PMID is given but no free PMC PDF exists, the script fails fast. Ask the user for a local PDF in that case.

### Step 2 — Decide the key points

If the user **provided key points**, normalize them to a `points.json` like below.

If they did **not**, read `pages.json` and pick **3–7 key passages** that represent the paper's most important findings (effect size, primary outcome, surprising results, headline conclusion). Then write:

```json
[
  {
    "text": "verbatim quote from the PDF, ideally one sentence or a short phrase",
    "narration": "natural spoken sentence explaining this passage in the speaker's voice"
  }
]
```

Save it to `<work_dir>/points.json`.

**Quote rules (critical):**
- `text` MUST appear verbatim in the PDF. The locator does an exact substring search first, tries a ligature-substituted form (`fi` → `ﬁ`), then falls back to a normalized word-sequence match.
- Prefer the most distinctive 8–20 words of the sentence. Avoid quoting cross-line text that includes hyphenation.
- If a passage isn't searchable verbatim, pick a different sentence from the same paragraph.
- Anything the locator can't find is logged as a warning and skipped — the video still renders without that highlight.

**Narration rules:**
- Sound like a human podcast host, not a robot reading a quote. Paraphrase or contextualize.
- 1–3 sentences per point. The clip auto-extends to fit the voiceover.
- Don't say "quote" or "the paper says" repeatedly — just present the finding.

### Step 3 — Render

```bash
python <SCRIPT> render \
  --work <work_dir> \
  --out <work_dir>/paper_video.mp4 \
  --voice edge
```

Options:
- `--voice edge` (default) — narrated with edge-tts. `--voice none` for a silent video.
- `--voice-name en-US-AriaNeural` (default). Other good choices: `en-US-GuyNeural`, `en-GB-RyanNeural`, `en-AU-NatashaNeural`. Full list: `edge-tts --list-voices`.
- `--keep` — don't delete the intermediate frames directory (useful for debugging).

Output is MP4 at 1920×1080, 30fps, H.264 + AAC.

### Step 4 — Report

Tell the user the path. On Windows, `start "" <path>` opens it in the default player.

## End-to-End Example

```bash
# 1. Fetch a PMC paper
python <SCRIPT> fetch PMC10039004 --out ./work_pmc10039004

# 2. (you read work_pmc10039004/pages.json and write points.json)

# 3. Render
python <SCRIPT> render \
  --work ./work_pmc10039004 \
  --out ./work_pmc10039004/summary.mp4 \
  --voice edge
```

## Visual Design

- Background letterbox: `#121620`
- Highlight: semi-transparent yellow fill (`#FFEB3B @ 43%`) with opaque amber outline (`#FFC107`)
- Each point clip: pan to passage (~1.4–2s, no highlight) → highlight draws L→R (~0.6–1.4s) → hold with full highlight
- Multi-line quotes are highlighted in reading order (top-to-bottom, left-to-right)

## Failure Modes

- **"No free PDF available for PMID …"** — PMID is not open-access on PMC. Ask the user for a local PDF or a PMCID.
- **"Could not locate quote: …"** — your `text` doesn't substring-match the PDF. Re-check wording (en-dashes, ligatures, hyphenation). The clip is skipped but the video still completes.
- **edge-tts blocks/errors** — usually rate-limit or transient network. Re-run, or pass `--voice none`.
- **SSL cert errors** — fixed automatically via `truststore` on Windows. If your Python lacks truststore, run `pip install truststore`.
