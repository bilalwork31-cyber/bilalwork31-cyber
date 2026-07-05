# Bilal Sharif

Backend engineer. I build and operate the systems products depend on — APIs, real-time infrastructure, AI pipelines, and financial logic that has to stay correct under concurrent load.

Lahore, Pakistan (UTC+5), working remotely with US/EU teams.

[bilalsharif.work](https://bilalsharif.work) · [bilalwork31@gmail.com](mailto:bilalwork31@gmail.com) · [LinkedIn](https://www.linkedin.com/in/bilal-sharif)

## Selected work

**TradeX** — multi-tenant trading platform: wallets, ledgers, order matching, liquidity logic, live market data, bot operations. The defining constraint was financial correctness under concurrency — no double-spends, no silent ledger drift. *Django REST Framework, PostgreSQL, Redis, Celery.*

**ChatsX** — WebSocket-first customer inbox: Meta channel integration, LLM-assisted reply drafting, RAG over conversation history, live operator dashboards. The hardest problem was routing streamed LLM output to the correct concurrent session across async layers without collision. *Django Channels, Redis, React, OpenAI.*

**DroidFlow** — automation engine with stateful, resumable task flows: Playwright browser automation, API orchestration, background jobs, and operator tooling to observe and re-trigger anything. Crash recovery meant genuine state resumption, not blind retries. *FastAPI, Python, task queues.*

**Erixa** — WhatsApp commerce for Shopify merchants: order processing, payment-screenshot validation with Claude Vision and OCR, per-merchant logic isolation. The bar was AI validation reliable enough to sit next to a payment decision. *FastAPI, WhatsApp Business API.*

Also shipped: **LadybugWorth**, Slack-monitoring agents that extract decisions and surface risk signals from daily activity; and document pipelines combining OCR, structured extraction, and vector search tuned for retrieval quality rather than raw similarity.

## How I work

I like owning things end to end — the data model, the deploy, and whatever breaks at 2am. Shipping is the easy part; most of what I know comes from operating systems after they ship, which is why I care about clear logs, boring failure modes, and writing decisions down while they're still cheap to reverse. If the next engineer has to ask me what I meant, I didn't finish the job.

## Tools

Python (Django, DRF, FastAPI), Node.js and TypeScript, React/Next.js, PostgreSQL, Redis, MongoDB, Celery, Docker, Nginx, Linux, AWS. Comfortable with reverse engineering and protocol-level debugging when the documentation runs out.

---

Open to remote full-time roles and long-term engagements — [email](mailto:bilalwork31@gmail.com) is the fastest way to reach me.
