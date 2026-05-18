# paper-video

A [Claude Code](https://claude.com/claude-code) plugin that turns a scientific paper into an annotated scrolling video.

Given a PubMed URL, PMID, PMCID, or local PDF, this skill produces a 1080p MP4 that:

- Opens with a title card (paper title, authors, journal/year)
- Smoothly pans and zooms across each key passage
- Animates a yellow highlight left-to-right over the passage, like someone with a marker
- Holds on the highlighted passage while a natural voice narrates the finding (via [edge-tts](https://github.com/rany2/edge-tts))
- Closes with a citation card

You tell Claude *"make a video summary of this paper"* and paste a link — Claude reads the paper, picks the key passages, writes natural narration, and renders the MP4. No video editing knowledge required.

---

## Install

```bash
/plugin marketplace add roscodetech/paper-video
/plugin install paper-video
```

Then install the Python dependencies and make sure `ffmpeg` is on PATH:

```bash
pip install pymupdf pillow requests edge-tts truststore
```

`ffmpeg` and `ffprobe` are required at runtime. On Windows: `winget install ffmpeg`. On macOS: `brew install ffmpeg`. On Linux: your distro's package.

---

## Use

Just talk to Claude in a Claude Code session:

> *"Make a video summary of this paper: https://pubmed.ncbi.nlm.nih.gov/33301246/"*

> *"Turn PMC10039004 into a narrated video walkthrough"*

> *"I have a PDF at `~/papers/study.pdf` — build me a highlight reel video"*

You can also supply your own key points (verbatim quotes from the paper):

> *"Make a video of this paper, highlighting these passages: [quote 1] / [quote 2] / [quote 3]"*

The skill saves intermediate work in a `work_*/` directory and writes the final MP4 wherever you ask.

---

## What's in the box

```
.claude-plugin/
  plugin.json         # Plugin manifest
  marketplace.json    # Marketplace listing
skills/
  paper-video/
    SKILL.md          # The skill instructions Claude follows
    paper_video.py    # The fetch + render CLI
    requirements.txt  # Python dependencies
README.md
LICENSE
```

The Python script has two subcommands:

```bash
# 1) Download + extract a paper
python paper_video.py fetch <PubMed URL | PMID | PMCID | PDF URL | local PDF> --out ./work

# 2) Render after Claude has written ./work/points.json
python paper_video.py render --work ./work --out ./paper.mp4 --voice edge
```

In normal use you never invoke these directly — Claude does, through the skill.

---

## How it works

1. **Fetch.** PubMed metadata comes from NCBI E-utilities. PMC PDFs come from the official OA API (the `oa.fcgi` endpoint) by way of the NCBI FTP archive. Per-page text is extracted with PyMuPDF.

2. **Pick key points.** If you don't supply them, Claude reads the per-page text and picks 3–7 verbatim quotes to highlight, then writes natural-sounding narration for each.

3. **Locate quotes.** PyMuPDF's `search_for` finds the quote on the right page. A fallback locator handles PDF ligatures (`fi` → `ﬁ`, etc.) and small whitespace differences. Quotes that can't be located are logged and skipped.

4. **Render.** Each highlight clip is generated as three stages:
   - **Pan** (~1.5–2 s): camera moves from the full page view to a closeup of the passage, no highlight visible
   - **Animate** (~0.6–1.4 s): camera holds, highlight draws left-to-right across the passage
   - **Hold** (rest of the clip): camera holds with the full highlight, voiceover plays

   Frames are generated in PIL and piped as raw RGB to ffmpeg's libx264 encoder for the pan + animate stages; the hold stage is a single PNG looped by ffmpeg. The final concatenation uses ffmpeg's `concat` filter (re-encoded) so video and audio durations stay locked.

5. **Voiceover.** Optional and on by default. Uses `edge-tts` (free, no API key) with `en-US-AriaNeural` as the default voice; any other Edge voice can be passed via `--voice-name`.

---

## Defaults

| Setting | Default |
|---|---|
| Resolution | 1920 × 1080 |
| Frame rate | 30 fps |
| Codec | H.264 (libx264, veryfast, CRF 20) + AAC 192k |
| Voice | `en-US-AriaNeural` (edge-tts) |
| Highlight color | `#FFEB3B @ 43%` fill, `#FFC107` outline |
| Background | `#121620` |

---

## Limitations

- Highlights only land if the quoted text exists verbatim in the PDF (after ligature normalization). Tables, figures, and equations rendered as images can't be located.
- The PubMed → PMC fallback only works for open-access papers. For paywalled studies, hand the skill a local PDF.
- This is for individual papers — not for surveying a corpus. Use a separate tool for that.

---

## License

MIT. See [LICENSE](LICENSE).

---

Built by [ROSCODE TECH](https://roscodetech.com).
