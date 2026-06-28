<div align="center">

<img src="screenshots/logo.png" alt="Content Studio logo" width="90" />

# Content Studio

### Draft scroll-stopping LinkedIn & X posts in seconds — 100% local, $0 per post.

[![Runs 100% local](https://img.shields.io/badge/runs-100%25%20local-7c6cff?style=for-the-badge)](#)
[![API cost $0](https://img.shields.io/badge/API%20cost-%240-34d399?style=for-the-badge)](#)
[![Built with Python](https://img.shields.io/badge/built%20with-Python%203.12-3776ab?style=for-the-badge&logo=python&logoColor=white)](#)

### [▶️ Get it on Gumroad](https://kuznicki6.gumroad.com/l/kqusjo)

</div>

<p align="center">
  <img src="screenshots/hero.png" alt="Content Studio — generate LinkedIn and X posts from a single prompt" width="100%" />
</p>

---

## What it does

Content Studio is a clean desktop web app that turns one prompt into ready-to-post **LinkedIn** posts and **X / Twitter** tweets or threads. Every draft is written by an LLM running **locally on your own machine via Ollama** — so there are no API keys, no per-post fees, and nothing you write ever leaves your computer.

You watch each variant **stream in live** as the model writes it, copy the one you like with a single click, and post. That's the whole loop.

## Who it's for

Founders, freelancers, recruiters, and creators who post regularly and are tired of either staring at a blank page or paying a monthly SaaS fee (and shipping their ideas to someone else's cloud) just to draft social copy. If you already run Ollama, your cost per post is exactly zero.

## Features

- **Three platforms** — LinkedIn (hook → body → CTA + 3–5 hashtags), a single X tweet with hard 280-character enforcement, or a full X **thread** where every tweet stays ≤ 280.
- **Purpose-built modes** — *Hiring post*, *Service / promo*, and *Free-form*, each with its own tuned context.
- **Live streaming** — generate 1–5 variants per request and watch each one appear in real time.
- **Tone, topic & CTA controls** — steer voice and add an optional call-to-action or link.
- **One-click copy + per-card regenerate** — keep the winners, re-roll the rest.
- **Live character counter** on every X post (turns red when over the limit).
- **Model picker** — switch between any model installed in your Ollama; auto-selects a strong writer and shows live connection status.
- **Fully editable prompts** — system prompts, platform rules, tones, and defaults all live in `config.json` and re-read on every request.

## Screenshots

| The composer | LinkedIn output |
|---|---|
| ![Composer](screenshots/composer.png) | ![LinkedIn output](screenshots/linkedin-output.png) |

| Live thread generation |
|---|
| ![X thread](screenshots/thread.png) |

*Generating two LinkedIn variants from a single prompt — each post streams in live from a local Ollama model, with per-post character counts, one-click copy, and per-card regenerate.*

## How it works

A small FastAPI server takes your inputs and streams each variant straight from Ollama's chat endpoint back to the browser over Server-Sent Events, so the text appears as the model writes it. Single X posts that come back over 280 characters are automatically tightened by the model, with a clean word-boundary truncation as a final guard. No database, no bundler, no secrets — one `pip install` and you're running.

## Tech stack

`Python 3.12` · `FastAPI` · `uvicorn` · `httpx` · `Server-Sent Events` · local `Ollama` LLMs · vanilla HTML/CSS/JS frontend (no framework, no build step)

---

<div align="center">

## ▶️ [Get Content Studio on Gumroad](https://kuznicki6.gumroad.com/l/kqusjo)

*This is a showcase repository — it contains the product overview and screenshots only. The full source is available with your purchase.*

<br/>

**Built by Hugo Kuznicki**

[🌐 Website](https://kuznickicapital-ship-it.github.io/personal-site/) · [📰 Newsletter](https://hugos-newsletter-e0c067.beehiiv.com/) · [𝕏 @Kuznickihugo](https://x.com/Kuznickihugo)

If my tools save you time, you can [💜 sponsor my work on GitHub](https://github.com/sponsors/kuznickicapital-ship-it).

</div>
