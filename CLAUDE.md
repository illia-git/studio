# studio — content production rules

Scripts, storyboards, carousels, captions and ad creatives for **anelitics** and **DumbCMP**,
rendered with Eli's reel kit and handed to Postiz as **drafts**. Shared rules: `../CLAUDE.md`.

## Layout
| Path | What |
|---|---|
| `content/reels/{slug}/` | one folder per reel: `script.md`, storyboard, scene config; renders land here (gitignored) |
| `content/carousels/{slug}.md` | slide-by-slide copy + visual notes |
| `content/captions/{slug}.md` | per-channel captions, hashtags, first comment, UTM links |
| `content/ads/{slug}.md` | ad creatives (Meta, LinkedIn, Google Search copy) |
| `renders/` | final masters copied here for upload (gitignored, never committed) |
| `docs/` | channel playbooks, learnings log, content calendar |

`{slug}` = the source artifact's slug (e.g. `gpc-opt-out`), so a reel traces back to its spec or post.

## Reel kit (user-level skills, `~/.claude/skills/` + `~/.claude/kit/`)
- Styles: `stick-figure`, `zach-d-films` / `zach-3d-films`, `graph`, `minimalistic-graphics`,
  `dan-koe`, `kurzgesagt`, `low-poly`, `minecraft`, `map-route`, `breakdown`. Invoke the matching
  skill with the reel folder; it writes the scene code (three.js + GSAP, rendered in Playwright
  Chromium, muxed with ffmpeg).
- Full pipeline for voiced reels:
  `bash ~/.claude/skills/stick-figure/engine/make.sh content/reels/{slug} [kokoro|elevenlabs|take.mp3]`.
  `kokoro` is free and local. `elevenlabs` needs `ELEVENLABS_API_KEY` set by Eli with `setx`;
  never write it in a file. `AUDIO_ONLY=1` remixes sound without re-rendering.
- If voice tools are missing: Eli runs `~/.claude/kit/setup.ps1` (Windows) once.
- Format: 9:16, 1080×1920 minimum (Meta now recommends 1440×2560), 30–45 s, hook in the first
  2 s, 1–3 word captions inside safe zones (keep 250 px top and bottom clear).

## Channel specs
| Channel | Format | Limits |
|---|---|---|
| Instagram Reels | 9:16 video | caption ≤ 2,200 chars, ≤ 5 hashtags, first line is the hook |
| Instagram carousel | 4:5, 1080×1350 min (1440×1800 recommended), 8–10 slides | slide 1 = promise, last = CTA |
| LinkedIn post | text + image / doc / video | ≤ 3,000 chars, hook before "see more" (~150 chars) |
| LinkedIn document | PDF carousel, 4:5 or 1:1 | ≤ 100 MB, ≤ 300 pages; aim for 8–12 |
| Meta / LinkedIn ads | creatives from `content/ads/` | copy rules in the `paid-media` skill |
| Google Search ads | text only (RSA) | 15 headlines ≤ 30, 4 descriptions ≤ 90 |

## Voices
- anelitics: practitioner to practitioner, concrete (show the tag, the request, the fine). US spelling.
- DumbCMP: founder voice, "dumb = simple", but don't overuse "dumb" in copy (Eli). Easy first, then taste. Never "compliant".
  One idea per line. Jargon gets a plain translation.
- Legal and numeric claims carry their source in the caption (Eli, 2026-12-25).
- Run humanizer on captions and long copy. No "game-changer", no emoji walls.

## Postiz (hosted MCP, `postiz` in `.mcp.json`, key `POSTIZ_API_KEY` set by Eli)
- Claude creates **drafts only**: `integrationSchedulePostTool` with `type: "draft"`. The guard
  asks Eli for `schedule` / `now`, and settings ask for every post-changing tool at first.
- Read `integrationSchema` for the channel's rules before drafting. Details in the
  `postiz-publishing` skill (this repo only).
- Eli reviews drafts in Postiz and sets the schedule. Ad spend is always Eli's call.

## Rules
- **No personal data** in footage, screenshots or captions: no real client dashboards, emails,
  IPs, faces without a release. Use synthetic data and blur everything else.
- Every compliance claim goes to privacy-legal (Tier C) before a draft exists. Never claim
  "GDPR-compliant" or "100% legal".
- Assets: own work, CC0, or licensed with the licence noted next to the asset in the script.
  Music: royalty-free with the licence URL in `content/captions/{slug}.md`. No copyrighted
  characters, logos or game art; styles are inspired, never recreated.
- Links to anelitics/DumbCMP carry UTMs: `utm_source={channel}&utm_medium=social&utm_campaign={slug}`
  (proposal; Eli confirms).
- Renders never go into git. Commit scripts, storyboards and copy only.

## Definition of done
Script + captions committed · claims reviewed by privacy-legal · render checked (hook ≤ 2 s,
captions readable on a phone, no PII) · Postiz draft created · `HANDOFF.md` updated.
