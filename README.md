<div align="center">

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Bilal Sharif — Backend · Real-time · AI Systems" width="100%">
</picture>

<sub><a href="https://bilalsharif.work">bilalsharif.work</a>&ensp;·&ensp;<a href="mailto:bilalwork31@gmail.com">bilalwork31@gmail.com</a>&ensp;·&ensp;<a href="https://www.linkedin.com/in/bilal-sharif">LinkedIn</a>&ensp;·&ensp;Lahore, UTC+5 · Remote</sub>

<br/>
<br/>

</div>

I build and operate the systems products depend on — APIs, real-time infrastructure, AI pipelines, and financial logic that has to stay correct under concurrent load.

<br/>

## Selected work

#### TradeX — multi-tenant trading core

<sub>DJANGO REST&ensp;·&ensp;POSTGRESQL&ensp;·&ensp;REDIS&ensp;·&ensp;CELERY</sub>

Wallets, ledgers, order matching, liquidity logic, live market data, bot operations — every tenant behind hard permission boundaries. The defining constraint was financial correctness under concurrency: no double-spends, no silent ledger drift.

#### ChatsX — inbox infrastructure

<sub>DJANGO CHANNELS&ensp;·&ensp;REDIS&ensp;·&ensp;REACT&ensp;·&ensp;OPENAI</sub>

WebSocket-first customer inbox: Meta channel integration, LLM-assisted reply drafting, RAG over conversation history, live operator dashboards. The hardest problem was routing streamed LLM output to the correct concurrent session across async layers.

#### DroidFlow — automation engine

<sub>FASTAPI&ensp;·&ensp;PLAYWRIGHT&ensp;·&ensp;PYTHON&ensp;·&ensp;TASK QUEUES</sub>

Stateful, resumable task flows: browser automation, API orchestration, background jobs, and operator tooling to observe and re-trigger anything. Crash recovery meant genuine state resumption, not blind retries.

#### Erixa — WhatsApp commerce

<sub>FASTAPI&ensp;·&ensp;CLAUDE VISION&ensp;·&ensp;OCR&ensp;·&ensp;WHATSAPP API</sub>

Shopify-connected order processing over WhatsApp: payment-screenshot validation, document parsing, per-merchant logic isolation. The bar was AI validation reliable enough to sit next to a payment decision.

#### Voice agent system — AI calls for logistics

<sub>RETELL AI&ensp;·&ensp;REAL-TIME TESTING&ensp;·&ensp;DATA EXTRACTION</sub>

AI voice agents that handle truck-driver calls end to end: agent configuration management, real-time call testing, and structured data extraction from live conversations, built on the Retell AI voice API.

#### Product search RAG — context-aware retrieval

<sub>PYTHON&ensp;·&ensp;LANGCHAIN&ensp;·&ensp;PINECONE&ensp;·&ensp;GROQ</sub>

Retrieval-augmented search over product catalogs: vector similarity through Pinecone, context-aware query processing, multi-modal search, conversational answers. The work that mattered was context management — keeping multi-turn queries grounded in the right slice of the catalog.

#### AI Gallery Genie — on-device photo intelligence

<sub>FLUTTER&ensp;·&ensp;ML KIT&ensp;·&ensp;FACENET&ensp;·&ensp;STABLE DIFFUSION</sub>

Privacy-focused Flutter photo gallery: object detection and face recognition on-device (Google ML Kit, FaceNet), U-Net segmentation for masking, and Stable Diffusion-backed photo editing. Recognition and masking stay local; only the edit step calls out.

<br/>

<sub>ALSO SHIPPED</sub>

**LadybugWorth** — Slack-monitoring agents that extract decisions and surface risk signals from daily activity. &ensp;**Document pipelines** — OCR, structured extraction, and vector search tuned for retrieval quality rather than raw similarity.

<br/>

## Open source & research

#### fancydocx — Word to pixel-faithful HTML

<sub>PYTHON&ensp;·&ensp;ZERO DEPENDENCIES&ensp;·&ensp;OOXML&ensp;·&ensp;PYPI</sub>

Open-source library that converts design-heavy `.docx` files into self-contained HTML through a from-scratch Office Open XML parser — tables, floating shapes, themes, embedded-font recovery, metric-correct typography. Published to PyPI (`pip install fancydocx`) with a parallel batch CLI and a verification harness that scores visual fidelity against Word's own rendering.

#### QCA — a coding agent trained on a free GPU

<sub>QWEN2.5-CODER-7B&ensp;·&ensp;QLORA&ensp;·&ensp;GGUF&ensp;·&ensp;KAGGLE 2×T4</sub>

End-to-end pipeline that distills Claude Opus reasoning and agent trajectories into Qwen2.5-Coder-7B: data construction, QLoRA training inside Kaggle's free tier, evaluation, quantized export, and an OpenAI-compatible endpoint that plugs into OpenCode. The deployed 7B model drives a live agent loop — exploring a repository, reading files, running tests, and editing source.

<br/>

## How I work

I like owning things end to end — the data model, the deploy, and whatever breaks at 2am. Shipping is the easy part; most of what I know comes from operating systems after they ship, which is why I care about clear logs, boring failure modes, and writing decisions down while they're still cheap to reverse. If the next engineer has to ask me what I meant, I didn't finish the job.

<br/>

## Tools

**Backend** — Python (Django, DRF, FastAPI), Node.js, TypeScript

**Data & infra** — PostgreSQL, Redis, MongoDB, Celery, Docker, Nginx, Linux, AWS

**Frontend** — React, Next.js

**When the documentation runs out** — reverse engineering, protocol recovery, production debugging

<br/>

---

<div align="center">
<br/>
<sub>Open to remote full-time roles and long-term engagements&ensp;·&ensp;<a href="mailto:bilalwork31@gmail.com">bilalwork31@gmail.com</a></sub>
<br/>
<br/>
</div>
