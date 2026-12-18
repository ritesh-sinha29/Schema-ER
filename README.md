# Schema-ER

Convert a database schema into an ER diagram.

This repository contains two implementations of the same idea, so you can
compare the output and setup of each provider:

- `Schema-ER Gemini/` — Gemini-based version
- `Schema-Er OpenAi/` — OpenAI-based version

## Getting Started

Pick the version you want to run, then install dependencies and start the
dev server from inside that folder:

```bash
cd "Schema-ER Gemini"   # or: cd "Schema-Er OpenAi"
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see
the result. Each version is a [Next.js](https://nextjs.org) app, so check the
folder's own config/example files for any API key it expects before running.
