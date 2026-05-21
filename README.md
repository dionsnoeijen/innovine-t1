# AI-assisted Development — T1 for Innovine

Slides from the training delivered on 20 May 2026 at Innovine, Groningen.

**Live: <https://dionsnoeijen.github.io/innovine-t1/>**

Reveal.js single-file deck. No build step, everything via CDN. Press
`?` once it's open to see the keyboard shortcuts (`→`, `←`, `Esc`
for overview, `S` for speaker view).

## What's in here

- `index.html` — Reveal.js scaffold
- `slides.md` — slide content in Markdown
- `prompts/` — the 10 prompts used during the demos
  ([see below](#prompts))

## Prompts

The reusable prompts shown during the demos:

| # | File | What it produces |
|---|---|---|
| 1 | [`01-startprompt.md`](prompts/01-startprompt.md) | Python + Next.js Quote Tool, greenfield |
| 2 | [`02-adr.md`](prompts/02-adr.md) | Architecture Decision Records for what was just built |
| 3 | [`03-aanpassing.md`](prompts/03-aanpassing.md) | Add a Tiered discount with red/green + Playwright e2e |
| 4 | [`04-dotnet-startprompt.md`](prompts/04-dotnet-startprompt.md) | The .NET version of the same Quote Tool, in-house conventions |
| 5 | [`05-legacy-architecture.md`](prompts/05-legacy-architecture.md) | Surface map of an existing solution → `ARCHITECTURE.md` |
| 6 | [`06-legacy-claude-md.md`](prompts/06-legacy-claude-md.md) | Stack & conventions → `CLAUDE.md` |
| 7 | [`07-legacy-glossary.md`](prompts/07-legacy-glossary.md) | Domain glossary → `GLOSSARY.md` |
| 8 | [`08-legacy-status.md`](prompts/08-legacy-status.md) | Health & known issues → `STATUS.md` |
| 9 | [`09-legacy-onboarding.md`](prompts/09-legacy-onboarding.md) | Onboarding path for a new developer → `ONBOARDING.md` |
| 10 | [`10-legacy-parameter-cache.md`](prompts/10-legacy-parameter-cache.md) | Example: fix a cache-eviction bug, red → green |

Drop them on your own codebase — that's the whole point.

## Running locally

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

(Reveal.js fetches `slides.md` over HTTP — `file://` doesn't work
because of CORS.)

## Questions

`dion@polysynergy.com` — always welcome to spar.
