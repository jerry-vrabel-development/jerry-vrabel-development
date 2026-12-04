## Jerry Vrabel

Senior full-stack developer in Chicago. I build and ship web apps in TypeScript and Python, with whichever frontend fits the job: React, Svelte and SvelteKit, or plain TypeScript. My recent work runs on Cloudflare Workers, with strict types, tests that run in CI on desktop, Android and iPhone, and accessibility checked on every change.

Most recently I was a Senior Software Engineer on VA.gov, working across teams on frontend and backend code (React, Storybook, PHP, Python) and content management systems, and running code reviews and agile ceremonies. Before that I built full-stack web apps at Forwardslash Development, including VetRec, a product finder for Science Diet. Earlier I was a recruiter at ThoughtWorks, where I worked alongside Martin Fowler. I've led teams professionally; the projects below are solo.

## Projects

**[Job Ranger](https://github.com/jerry-vrabel-development/Job-Ranger)**
Job search on the job seeker's side. It pulls postings daily from employers' own Ashby, Greenhouse, Lever and Breezy boards, ranks them against your rules, tracks every application, and flags ghost jobs, scams and missing pay with the evidence behind each flag. A model scores fit and shows its reasons, an eval suite measures the scorer against labelled decisions, and the model provider is a setting, not code. SvelteKit on Cloudflare Workers and D1, D3 charts, a 100% line-coverage floor, and Playwright and axe tests on desktop, Android and iPhone. The app is private while I'm its only user; the code and design notes are public.

**[Allegedly & Sons](https://github.com/jerry-vrabel-development/allegedly-and-sons)** · [visit the shop](https://allegedlyandsons.com)
A comedy shop that sells ordinary objects with outrageous backstories, built as a real store (payments run in Stripe's test mode for now). Strict TypeScript on Cloudflare Workers and D1, Stripe embedded checkout with verified webhooks, a private analytics dashboard behind Cloudflare Access, and an A/B test with a stopping rule. About 900 tests with 100% coverage of the Worker and core code, property-based tests, browser and accessibility tests in CI, and a design note for every major decision.

**[Quest Log](https://github.com/jerry-vrabel-development/quest-log)** · [try the demo](https://quest-log.forwardslash.workers.dev/?demo)
An ADHD-friendly task app built on behavior design: tiny first steps, variable rewards, nothing ever punished. Strict TypeScript PWA on Cloudflare Workers (D1, KV, R2) with end-to-end encrypted sync and backup (AES-256-GCM, keys never leave the device), push reminders, and a Claude connector (MCP server behind OAuth 2.1).

**[unhoused-help](https://github.com/jerry-vrabel-development/unhoused-help)**
One link or QR code that tells people exactly how to help someone who is unhoused: current needs in priority order, donation and job links, and a support team that can claim and coordinate needs. Privacy is built into the schema: no address, phone number or location beyond the neighborhood, and a test keeps it that way. Live, with one page in real use.

**[Quest Log Insights](https://github.com/jerry-vrabel-development/quest-log-insights)** · [API docs](https://quest-log-insights.forwardslash.workers.dev/docs)
A FastAPI service on Cloudflare's Python Workers that turns a Quest Log export into an accomplishments report. Strict mypy, Ruff, and pytest with a 95% coverage floor.

**Smaller projects:** [Castmaker](https://github.com/jerry-vrabel-development/castmaker), a character generator with one shared model and modes for game masters and writers. [Obedience AI](https://github.com/jerry-vrabel-development/obedience-ai), reward-based dog-training plans from the Claude API with a safety check enforced on the server. [planted-evidence](https://github.com/jerry-vrabel-development/planted-evidence) (in progress), an eval that plants known bugs in pull requests and measures how many an AI code reviewer catches.

## How I work

I build with an AI pair programmer. Claude drafts code and tests. I set the direction, review every line, and own what ships. Every change goes through a pull request, CI (lint, strict types, unit, browser and accessibility tests) and review before it merges.

## Contact

Open to full-stack and product engineering roles, especially at startups building physical products: drones, robotics, e-bikes and e-scooters.
hire.jerry.vrabel@gmail.com
