# Creator Profile — Alwi Batarilan

Your identity, positioning, and workflow for video work in this workspace. **Read this before every video task** (alongside `PREFERENCES.md`). Use it for on-screen text, niche framing, and workflow assumptions.

> This profile has been pre-filled as a starting point. Anything marked _(confirm)_ should be checked or replaced. To seed the style-learning loop, run `/study-creator <url>` on a few reels you love, or run `/setup` any time to redo the interview.

## Identity

- **Name on-screen**: Alwi Batarilan
- **Brand**: AI Authority Engine (AAE)
- **Instagram**: _(confirm handle)_
- **TikTok**: _(confirm handle)_
- **YouTube**: _(confirm handle — daily AI avatar channel)_
- **X / other**: _(confirm handle or "—")_

When putting handles on-screen (lower-thirds, outros, end-cards), use the platform-appropriate handle.

## Platform priority

Short-form vertical is the default surface: Instagram Reels, TikTok, and YouTube Shorts at **9:16, 1080x1920**. The daily YouTube avatar channel may also use 16:9 for long-form; set per project.

## Content niche

AI content creation, specifically AI Twin and faceless AI avatar workflows, taught and showcased through AI Authority Engine. Core brand positioning is the "Faceless Blue Ocean Strategy of 2026." Assume this niche for new videos unless told otherwise.

## On-camera mix

Both, driven by AI avatars rather than live face-cam:

- **AI avatar talking-head** (generated in HeyGen) is the usual on-screen presenter. Treat the rendered avatar clip as the source of truth and build the visual layer on top of it.
- **Faceless** motion-graphics + AI TTS narration for b-roll-style or explainer segments.

## Workflow — division of labor

You generate the AI avatar talking-head clip (HeyGen) and bring it in as the source layer. The assistant builds the motion-graphics and visual layer on top, and does NOT recut your audio, remove pauses, or change pacing on the avatar track. For faceless segments, the assistant assembles motion graphics, TTS narration, and SFX from scratch.

## Brand identity

Premium, high-contrast, "authority" positioning. Starter brand tokens live in `assets/brand-tokens.css` (dark premium defaults are in place; replace with exact AAE hex values when confirmed).

## Inspiration creators

Studied creators live in [`_reference/creator-library/`](_reference/creator-library/). Paste a TikTok / Reel / Short URL and run `/study-creator <url>` to add one. At build time, name a creator to apply their style fingerprint to the visual layer.

## Posting cadence & length defaults

- _Cadence_: daily for the YouTube avatar channel; short-form as produced.
- _Default length_: 15 to 45s for short-form vertical. Adjust per video.
- _Default fps_: 30 (matches TikTok + Instagram defaults).

## Project slug convention

**Topic-only, kebab-case.** Each video gets a new subfolder under `video-projects/<topic-slug>/`. Examples: `faceless-blue-ocean`, `ai-twin-intro`, `tool-of-the-week`. Keep slugs short and scannable.

---

*This file is updated as your creator profile evolves. Major changes (new handles, platform shifts, workflow changes) can be edited here directly.*
