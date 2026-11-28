# 4T-LINK-AI

AI edition of [4T-LINK](https://github.com/DevAbdelfatah/4T-LINK). Same idea - read a URL the way an attacker would build it - with a server-side model that explains the findings in plain language, plus optional threat-intelligence lookups.

> **Scope:** this is an analysis aid, not a verdict. A low risk score does not mean a link is safe, and the tool never visits the URL you give it.

## What it adds over the web edition

- Model-assisted explanation of why a URL looks risky, generated server-side
- Optional enrichment from VirusTotal and Google Safe Browsing when those API keys are configured
- React + TypeScript interface, Express backend, Vite build

## Requirements

- Node.js 18 or newer
- A Gemini API key (`GEMINI_API_KEY`), read on the server only

## Run locally

```bash
git clone https://github.com/DevAbdelfatah/4T-LINK-AI.git
cd 4T-LINK-AI
npm install
cp .env.example .env    # then set GEMINI_API_KEY
npm run dev
```

Optional keys, both server-side: `VIRUSTOTAL_API_KEY`, `GOOGLE_SAFE_BROWSING_API_KEY`.

## Status

In development. For the edition that runs today with no backend, no keys and no build step, use [4T-LINK](https://github.com/DevAbdelfatah/4T-LINK) - [live demo](https://devabdelfatah.github.io/4T-LINK/).

This project started as a Google AI Studio applet and was then developed into the 4T-LINK AI edition.

## License

MIT - see [LICENSE](LICENSE).
