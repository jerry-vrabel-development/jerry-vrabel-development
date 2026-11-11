## Jerry Vrabel

Full-stack developer in Chicago. I build and ship web apps in TypeScript and Python on Cloudflare Workers, with strict types, tests that run in CI on desktop, Android and iPhone, and accessibility checked on every change.

Before this I was a recruiter at ThoughtWorks, where I worked alongside Martin Fowler. I took computer science coursework and moved from hiring developers to being one.

## Projects

**[Allegedly & Sons](https://github.com/jerry-vrabel-development/allegedly-and-sons)** · [visit the shop](https://allegedlyandsons.com)
A comedy shop that sells ordinary objects with outrageous backstories, built as a real store. Strict TypeScript on Cloudflare Workers and D1, Stripe Checkout with signed webhooks, a private analytics dashboard behind Cloudflare Access, and an A/B test with a stopping rule. More than 900 tests at 100% coverage, with browser and accessibility tests in CI on desktop, Android and iPhone, and a design note for every major decision.

**[Quest Log](https://github.com/jerry-vrabel-development/quest-log)** · [try the demo](https://quest-log.forwardslash.workers.dev/?demo)
An ADHD-friendly task app built on behavior design: tiny first steps, variable rewards, nothing ever punished. Strict TypeScript PWA on Cloudflare Workers (D1, KV, R2) with end-to-end encrypted sync, push reminders, and a Claude connector (MCP server behind OAuth 2.1). Vitest and Playwright tests run in CI on desktop, Android and iPhone.

**[Quest Log Insights](https://github.com/jerry-vrabel-development/quest-log-insights)** · [API docs](https://quest-log-insights.forwardslash.workers.dev/docs)
A FastAPI service on Cloudflare's Python Workers that turns a Quest Log export into an accomplishments report. Strict mypy, Ruff, and pytest with a 95% coverage floor.

**[Castmaker](https://github.com/jerry-vrabel-development/castmaker)**
A character generator with one shared character model and modes for game masters and writers. Strict TypeScript and Vite, with unit, snapshot and accessibility tests.

**[Obedience AI](https://github.com/jerry-vrabel-development/obedience-ai)**
Reward-based dog-training plans built with the Claude API, with a safety check enforced on the server.

## How I work

I build with an AI pair programmer. Claude drafts code and tests. I set the direction, review every line, and own what ships. Every change goes through a pull request, CI (lint, strict types, unit, browser and accessibility tests) and review before it merges.

## Contact

Open to full-stack and platform roles at mission-driven companies.
hire.jerry.vrabel@gmail.com
