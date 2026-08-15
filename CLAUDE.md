# Panoptes

A single self-contained `index.html`. Zero third-party calls. Zero cookies. Zero analytics. Self-hosted fonts in `fonts/` (IBM Plex Mono 300/400/500, EB Garamond 400/400-italic/500).

## What this is

A privacy/surveillance art piece. Visitors scroll through eight acts and see exactly what their browser silently reveals. The discomfort comes from accuracy, not theatrics.

## Core constraint

**Never lie. Never bluff.** Every fact shown is real, from a real browser API. No fake server calls, no invented data, no simulated camera access. The piece's credibility is total honesty — break that once and it's broken everywhere.

This binds inferences too. Where a signal is a heuristic, state the measurement, not the conclusion: the page reports the pixel gap a docked panel leaves rather than asserting "you opened developer tools", because a sidebar produces the same gap. Anything that can false-positive gets worded as what was actually observed.

## Voice

- **Page body:** second person ("you"). One deliberate third-person slip in Act 02's GPU dim line. Nowhere else.
- **Observer's notebook:** always third person. It's a watcher's private log.
- **Dossier:** third person throughout. It's a form about a subject.

## Aesthetic

Black background (`#0a0a0a`), IBM Plex Mono for body. Two accents on the black ground, and they don't mix:

- **Red** (`#c1372f`) is semantic — it's the redaction-stamp color. Used for `.fact` highlights (surveilled data), alerts (`.nb-alert`, copy-alert), the recording light (`.hud-rec`, `.brand b`), and emphasis inside act titles / the closing turn. Never reassign this; it's how the piece signals "this was flagged."
- **Gold** (`--gold: #c8965a`) is atmospheric — it carries no meaning of its own. Used on the EB Garamond display type (hero line, act titles, the closing turn's base text) and the cursor ring. Purely a mood choice, kept deliberately understated.

Quiet surveillance, not horror.

## Structure

Eight acts, one `<section>` each, scroll-reveal on intersection:

```
00 Arrival         — hero; on return: "Welcome back", open count, furthest section last time
01 On Arrival      — arrival time, live clock, languages, referrer, colour scheme
02 The Device      — browser, OS, screen, viewport, CPU, memory, battery, connection, storage quota, GPU
03 The Place       — timezone, city, locale, currency
04 What You're Doing — live counters: time, cursor px, clicks, keys, scroll depth
05 What Is Plugged In — camera/mic count, speech voices, touch points, standing permissions
06 When You Think I'm Not Looking — tab aways, absences, right-clicks, selections, copy capture, fact clicks, docked-panel gap
07 The Fingerprint — canvas hash, UA hash, composite DJB2 id
08 The Point       — the turn; skip-to-end callout; dossier button
```

Exactly three localStorage keys, all described in the footer note: `_obs_visit`
(timestamp), `_obs_count` (times opened), `_obs_reached` (`key|label` of furthest
section, cleared at session start so "last time" stays literal). If you add a key,
update the footer — visitors do open devtools, and this page now says so.

## Persistent UI

- Top-left: `PANOPTES · LIVE` brand + blinking dot
- Top-right: live HUD (session, cursor distance, events, idle, looked-away count)
- Bottom-left: observer's notebook — third-person log, fades in as things happen
- Bottom-right: copy-alert toast — fires when visitor copies text, quotes it back
- Tab title changes to `"come back."` on blur
- Idle vignette: warm gold radial pulse after 3s of no movement (`rgba(200, 150, 90, 0.10)`)
- Custom cursor: small dot with `mix-blend-difference` + gold lagging ring
- Faint red dot trail on canvas behind content

## Dossier

Opens in a new tab as printable HTML. Cream paper (`#f4ede0`), Courier, rotated red CONFIDENTIAL stamp, deterministic case number from fingerprint. Contains all collected facts, two redaction bars (IP, street location — deliberately not read), full notebook transcript, signature block. Auto-triggers print dialog.

## Code conventions

- Single IIFE with `'use strict'` — no globals leak
- `TIMING` object at top for all magic numbers
- `$` helper = `document.getElementById`
- `els` object caches all repeatedly-queried DOM elements
- `escapeHtml` on all user-controlled text in dossier HTML
- `collectDossierData()` → plain object; `renderDossierHtml(d)` → pure function; `openDossier()` → glue

## What not to add

Heartbeat audio, fake "contacted N partners" counters, jump scares, hostage cursors, trapped back buttons, fake webcam streams. All break the no-lies contract. When in doubt, remove rather than add.

## Deployment

CSP `default-src 'self'` to enforce zero third-party at protocol level.
