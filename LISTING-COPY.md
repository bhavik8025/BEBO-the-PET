# BEBO the PET — Listing & Submission Copy

Everything pre-written for Phase 2. Each block is copy-paste ready.
Figures current as of 2026-11-27 (285 lifetime downloads, v2.1.0).

---

## 1. Bing Webmaster Tools — 10 min, do this first

**Why:** ChatGPT Search crawls Bing. You have zero Bing presence, so you are
invisible to it today. Google Search Console is already verified; Bing lets you
import that verification in two clicks.

1. Go to https://www.bing.com/webmasters
2. Sign in (Microsoft account)
3. Choose **Import from Google Search Console** — fastest path, reuses existing
   verification. If it fails, use "Add site manually" with the URL below and the
   HTML-file method (the Google verification file is already on the site).
4. Site URL: `https://bhavik8025.github.io/BEBO-the-PET/`
5. Once verified: **Sitemaps → Submit sitemap** → `https://bhavik8025.github.io/BEBO-the-PET/sitemap.xml`
6. Optional but worth it: **URL Inspection** → submit the homepage and
   `/groq-llama-to-gpt-oss-migration.html` for immediate indexing.

---

## 2. AlternativeTo — 10 min, highest-value evergreen listing

**Why:** AI answer engines lean on AlternativeTo for "free alternative to X"
queries. This is the single best category-discovery backlink available.

Submit at: https://alternativeto.net/manage/new-app/

**Name:** `BEBO the PET`

**Tagline (short description):**
```
A free, open-source AI assistant that lives on your Windows desktop. Select text in any app, press Ctrl+Shift+E, and get it summarized, rewritten or corrected in under a second — without opening a browser tab.
```

**Full description:**
```
BEBO the PET is a free, open-source AI desktop assistant for Windows 10 and 11. It runs as a small animated robot that sits on top of your other windows. Select text anywhere — Word, Outlook, a PDF, your IDE — press Ctrl+Shift+E, and a panel opens with that text already loaded.

Six one-click actions: Summarize, Humanize, Simplify, Draft Email, Fix Grammar, and a free-form Ask AI. Each one is a separately tuned prompt rather than a generic chat box, so you never retype instructions.

It runs on OpenAI's open-weight GPT-OSS 120B through the Groq API, using your own free Groq API key. Measured median response time is around 0.7 seconds. There is no subscription, no account, and no paid tier — you bring a free key, so the cost never scales.

Your text is never stored or logged. It goes from your machine to the API and the result comes back. The only telemetry is an optional, opt-out daily ping carrying a version number and a random ID.

BEBO is deliberately not a chatbot: no conversation history, no multi-turn memory. It is built for the short, repetitive writing tasks you do dozens of times a day. For long reasoning or research, a full assistant is still the better tool.

MIT licensed. Source at github.com/bhavik8025/BEBO-the-PET
```

**Fields:**
- Official website: `https://bhavik8025.github.io/BEBO-the-PET/`
- Download: `https://github.com/bhavik8025/BEBO-the-PET/releases/latest`
- Repository: `https://github.com/bhavik8025/BEBO-the-PET`
- Platform: Windows
- License: Open Source / MIT · Free
- Tags: `ai-assistant` `writing-assistant` `desktop-app` `open-source`
  `productivity` `grammar-checker` `text-summarizer` `electron` `privacy`
- Alternative to: ChatGPT, Grammarly, QuillBot, Notion AI

---

## 3. Softpedia — 15 min

Submit at: https://www.softpedia.com/get/submit/

**Category:** Office tools → Text editors / Other
**Short (≤ 100 chars):**
```
Free AI desktop assistant for Windows — summarize, rewrite and fix text from any app with a hotkey
```
**Long:**
```
BEBO the PET puts an AI writing assistant permanently on your Windows desktop as a small animated robot. Instead of switching to a browser, you select text in any application, press Ctrl+Shift+E, and BEBO opens with your selection already loaded.

Six one-click actions cover the tasks most people repeat daily: Summarize condenses articles and email threads; Humanize rewrites stiff or AI-sounding text; Simplify turns legal and technical language into plain English; Draft Email expands rough notes into a finished message; Fix Grammar corrects errors without changing your voice; and Ask AI handles anything else.

The app is powered by GPT-OSS 120B served through Groq, with an automatic fallback model if the primary is busy. Median response time measured around 0.7 seconds. Responses stream in as they generate.

BEBO requires a free Groq API key, which takes about 30 seconds to create and needs no credit card. There is no subscription and no paid version. Processed text is never stored or logged.

Other features: dark and light themes, fully remappable global shortcuts, multi-monitor support, dictation via Windows voice typing, streaming output, and an idle animation system you can set to Lively, Normal, Calm or Off.

Requires Windows 10 or 11 (64-bit) and an internet connection. MIT licensed, fully open source.
```
**Note to editor:** mention it is not code-signed (SmartScreen warning is expected,
source is public) — Softpedia tests binaries and flags this anyway, so being upfront helps.

**Also submit to MajorGeeks:** https://www.majorgeeks.com/content/page/submit_software.html — same copy works.

---

## 4. Product Hunt — save for the Feed BEBO launch

**Do not launch yet.** "Another AI desktop assistant" will sink in a crowded
category. Launch when Feed BEBO (the drag-a-file-onto-the-pet converter) ships —
that is the genuinely novel hook nobody else in this category has.

Prepared copy for that day:

**Tagline (≤ 60 chars):**
```
Drop a file on your desktop pet and it converts it
```
**Description:**
```
BEBO is a free, open-source AI assistant that lives on your Windows desktop as a small animated robot. Select text anywhere and hit Ctrl+Shift+E to summarize, rewrite or fix it in under a second — no browser tab, no subscription, no account.

New in this release: feed BEBO a file by dropping it on the pet, and it converts it for you.

It runs on GPT-OSS 120B via Groq using your own free API key, so it costs nothing and your text is never stored. MIT licensed.
```
**First comment (maker's note) — post this immediately after launching:**
```
I built BEBO because I kept losing minutes to the same loop: leave the document, find the ChatGPT tab, paste, wait, copy, come back. The AI was never the slow part — the navigation was.

So BEBO sits on top of everything instead. Select text in any app, hit Ctrl+Shift+E, pick an action. Median response is about 0.7s.

It is deliberately not a chatbot — no history, no multi-turn memory. For deep reasoning, ChatGPT is still better and the site says so. BEBO is for the ten-second tasks you do forty times a day.

Two honest notes: it is Windows-only right now, and it is not code-signed, so SmartScreen will warn on first run (certificates cost more than this free project makes, which is nothing). Source is fully public.

Happy to answer anything.
```

---

## 5. awesome-electron — 20 min, dev audience

Repo: https://github.com/sindresorhus/awesome-electron
Fork → edit `readme.md` → add under **Apps** (keep alphabetical) → PR.

**Line to add:**
```
- [BEBO the PET](https://github.com/bhavik8025/BEBO-the-PET) - AI desktop assistant that grabs selected text from any Windows app via a global hotkey.
```
Read CONTRIBUTING.md first — these lists reject PRs on formatting alone.

Also worth trying: `awesome-ai-tools`, `awesome-productivity`, `awesome-windows`.

---

## 6. Fix the dev.to June article — 10 min, do today

https://dev.to/bhavik_thakkar_63c824f01b/i-built-a-free-ai-desktop-pet-for-windows-powered-by-llama-33-70b-2j8i

It ranks top-3 for your brand, states the wrong model, and sends zero referral
traffic. Three edits:

1. **Title:** `...powered by Llama 3.3 70B` → `...powered by GPT-OSS 120B`
2. **Add at the very top:**
```
> **Update (November 2026):** BEBO now runs on GPT-OSS 120B. Groq retired all Llama models on 16 August 2026 — I wrote up that migration here: https://bhavik8025.github.io/BEBO-the-PET/groq-llama-to-gpt-oss-migration.html
>
> Latest version: https://github.com/bhavik8025/BEBO-the-PET/releases/latest
```
3. **Find and replace** every remaining `Llama 3.3 70B` → `GPT-OSS 120B`, and
   change any `releases/tag/v1.0.0` link to `releases/latest` (the old one is dead —
   those installers were removed when the model died).

---

## Recommended order

| # | Task | Time | Why this order |
|---|---|---|---|
| 1 | Fix dev.to article | 10 min | Wrong info is live and ranking right now |
| 2 | Bing Webmaster | 10 min | Unlocks ChatGPT Search; nothing else does |
| 3 | AlternativeTo | 10 min | Best evergreen discovery backlink |
| 4 | Softpedia + MajorGeeks | 30 min | Real download traffic from Windows users |
| 5 | awesome-electron PR | 20 min | Dev audience, stars |
| 6 | Product Hunt | — | Hold until Feed BEBO ships |
