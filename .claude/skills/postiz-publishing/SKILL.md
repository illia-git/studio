---
name: postiz-publishing
description: How to turn finished studio content into Postiz Cloud drafts through the Postiz MCP (channel lookup, schema check, media upload, draft creation, verification). Drafts only; scheduling and publishing are Eli's call. Use when content is ready to stage in Postiz.
---

# Postiz publishing (drafts only)

Tool names from docs.postiz.com/mcp/tools (checked 2026-12-17). Server name in `.mcp.json`:
`postiz`, so tools are `mcp__postiz__<name>`.

## Hard rules
1. Create posts **only** with `integrationSchedulePostTool` and `type: "draft"`. Never `schedule`
   or `now`. The illia-hq guard asks Eli for anything else; don't try to route around it.
2. Never call `integrationConnectTool` (adding accounts is Eli's job), never spend AI credits
   (`generateImageTool`, `generateVideoTool`, `clippingTool`) unless the brief says so.
3. Never put personal data, unreleased client names or secrets in a post. The API key lives in
   `POSTIZ_API_KEY`; never print, log or write it.
4. Content must already be approved in git (script, captions, privacy-legal review for claims).

## Workflow
1. **Find the channel**: `integrationList` → pick the integration id for the target account
   (Instagram, LinkedIn page or profile). For agency setups, `groupList` first.
2. **Read the rules**: `integrationSchema` for that provider → character limits, media rules,
   required settings (e.g. Instagram post type `post|story|reel`, LinkedIn page vs profile).
   Re-check the copy against them; trim rather than let Postiz truncate.
3. **Media**: local renders can't be attached by path. Upload the master to a temporary public
   URL Eli controls, then `uploadFromUrlTool`; poll `mediaStatusTool` until ready. Confirm the
   asset in `mediaListTool`. Check: 9:16 reels ≥ 1080×1920, carousels 4:5 ≥ 1080×1350.
4. **Draft**: `integrationSchedulePostTool` with `type: "draft"`, the integration id, the copy
   from `content/captions/{slug}.md`, media ids, and provider settings from step 2. One draft
   per channel; keep the slug in the internal note/title so it traces back to git.
5. **Verify**: `postsListTool` for the intended week → the draft exists, status draft, right
   channel, media attached. Fix with `postSettingsTool` / `postAttachmentsTool` (these ask).
6. **Hand over**: append to `content/captions/{slug}.md` a `## Postiz` section: channel, draft id,
   proposed date/time (Europe/Warsaw) and why that slot. Eli schedules in the Postiz UI.

## Channel notes
| Channel | Copy | Media | Notes |
|---|---|---|---|
| Instagram Reel | hook line, ≤ 2,200 chars, ≤ 5 hashtags | 9:16 MP4, H.264, ≤ 90 s | cover frame = hook frame |
| Instagram carousel | first line = promise | 4:5 images, 8–10 | alt text per slide |
| LinkedIn post | ≤ 3,000 chars, hook in first ~150 | image, video or PDF | links in body cost reach: put the link in the first comment if Eli prefers |
| LinkedIn document | short intro + CTA | PDF ≤ 100 MB, ≤ 300 pages | title shows on the card |

## Proposed slots (Europe/Warsaw, adjust from analytics)
LinkedIn Tue–Thu 08:00–09:30; Instagram Tue–Fri 12:00 or 19:00. After two weeks, read
`integrationAnalyticsTool` / `postAnalyticsTool` and record what worked in `docs/learnings.md`.

## Failure handling
- Tool error or missing integration → stop, report the exact error, don't retry with `now`.
- Schema says a field is required that the brief doesn't cover → ask Eli in the return.
