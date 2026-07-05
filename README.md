[<div align="center">

<img src="assets/hero.svg" width="100%" alt="bilal@prod terminal — Bilal Sharif, backend engineer. Real-time systems, AI pipelines, financial logic. Lahore · UTC+5 · remote. Status: available for work.">

<sub><a href="https://bilalsharif.work">bilalsharif.work</a>&ensp;·&ensp;<a href="mailto:bilalwork31@gmail.com">bilalwork31@gmail.com</a>&ensp;·&ensp;<a href="https://www.linkedin.com/in/bilal-sharif">LinkedIn</a></sub>

</div>

<br/>

I build and operate the systems products depend on — APIs, real-time infrastructure, AI pipelines, and financial logic that has to stay correct under concurrent load. If it's complex, async, or hard to debug, it's mine.

<br/>

<img src="assets/h-work.svg" height="38" alt="❯ ls ~/production — selected work">

<table>
<tr>
<td width="50%" valign="top">

#### TradeX — trading core

<sub>DJANGO REST&ensp;·&ensp;POSTGRESQL&ensp;·&ensp;REDIS&ensp;·&ensp;CELERY</sub>

Multi-tenant trading platform: wallets, ledgers, order matching, liquidity logic, live market data, bot operations — every tenant behind hard permission boundaries.

> Financial correctness under concurrency: no double-spends, no silent ledger drift.

</td>
<td width="50%" valign="top">

#### ChatsX — inbox infrastructure

<sub>DJANGO CHANNELS&ensp;·&ensp;REDIS&ensp;·&ensp;REACT&ensp;·&ensp;OPENAI</sub>

WebSocket-first customer inbox: Meta channel integration, LLM-assisted reply drafting, RAG over conversation history, live operator dashboards.

> Streaming LLM output into the right concurrent session, across async layers, without collision.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### DroidFlow — automation engine

<sub>FASTAPI&ensp;·&ensp;PLAYWRIGHT&ensp;·&ensp;TASK QUEUES</sub>

Stateful, resumable task flows: browser automation, API orchestration, background jobs, and operator tooling to observe and re-trigger anything.

> Crash recovery as genuine state resumption — not blind retries.

</td>
<td width="50%" valign="top">

#### Erixa — WhatsApp commerce

<sub>FASTAPI&ensp;·&ensp;CLAUDE VISION&ensp;·&ensp;OCR&ensp;·&ensp;WHATSAPP API</sub>

Shopify-connected order processing over WhatsApp: payment-screenshot validation, document parsing, per-merchant logic isolation.

> AI validation reliable enough to sit next to a payment decision.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Voice agents — logistics calls

<sub>RETELL AI&ensp;·&ensp;REAL-TIME TESTING&ensp;·&ensp;DATA EXTRACTION</sub>

AI voice agents handling truck-driver calls end to end: agent configuration management, real-time call testing, structured data extraction from live conversations.

> Structured data out of unstructured, real-time speech.

</td>
<td width="50%" valign="top">

#### Product search RAG

<sub>LANGCHAIN&ensp;·&ensp;PINECONE&ensp;·&ensp;GROQ</sub>

Retrieval-augmented search over product catalogs: vector similarity, context-aware query processing, multi-modal search, conversational answers.

> Keeping multi-turn queries grounded in the right slice of the catalog.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### AI Gallery Genie — photo intelligence

<sub>FLUTTER&ensp;·&ensp;ML KIT&ensp;·&ensp;FACENET&ensp;·&ensp;STABLE DIFFUSION</sub>

Privacy-focused gallery: on-device object detection and face recognition, U-Net segmentation for masking, Stable Diffusion-backed photo editing.

> Recognition and masking stay local; only the edit step calls out.

</td>
<td width="50%" valign="top">

#### Also shipped

<sub>AGENTS&ensp;·&ensp;PIPELINES</sub>

**LadybugWorth** — Slack-monitoring agents that extract decisions and surface risk signals from daily activity.

**Document pipelines** — OCR, structured extraction, and vector search tuned for retrieval quality rather than raw similarity.

</td>
</tr>
</table>

<br/>

<img src="assets/h-oss.svg" height="38" alt="❯ ls ~/open-source — open source and research">

#### fancydocx — Word to pixel-faithful HTML

<sub>PYTHON&ensp;·&ensp;ZERO DEPENDENCIES&ensp;·&ensp;OOXML&ensp;·&ensp;PYPI</sub>

Open-source library that converts design-heavy `.docx` files into self-contained HTML through a from-scratch Office Open XML parser — tables, floating shapes, themes, embedded-font recovery, metric-correct typography. Published to PyPI (`pip install fancydocx`) with a parallel batch CLI and a verification harness that scores visual fidelity against Word's own rendering.

#### QCA — a coding agent trained on a free GPU

<sub>QWEN2.5-CODER-7B&ensp;·&ensp;QLORA&ensp;·&ensp;GGUF&ensp;·&ensp;KAGGLE 2×T4</sub>

End-to-end pipeline that distills Claude Opus reasoning and agent trajectories into Qwen2.5-Coder-7B: data construction, QLoRA training inside Kaggle's free tier, evaluation, quantized export, and an OpenAI-compatible endpoint that plugs into OpenCode. The deployed 7B model drives a live agent loop — exploring a repository, reading files, running tests, and editing source.

<br/>

<img src="assets/h-how.svg" height="38" alt="❯ man bilal — how I work">

I like owning things end to end — the data model, the deploy, and whatever breaks at 2am. Shipping is the easy part; most of what I know comes from operating systems after they ship, which is why I care about clear logs, boring failure modes, and writing decisions down while they're still cheap to reverse. If the next engineer has to ask me what I meant, I didn't finish the job.

<br/>

<img src="assets/h-stack.svg" height="38" alt="❯ echo $STACK — tools">

**Backend** — Python (Django, DRF, FastAPI), Node.js, TypeScript

**Data & infra** — PostgreSQL, Redis, MongoDB, Celery, Docker, Nginx, Linux, AWS

**Frontend** — React, Next.js

**When the documentation runs out** — reverse engineering, protocol recovery, production debugging

<br/>

<div align="center">

<img src="assets/footer.svg" width="100%" alt="Terminal sign-off — ping bilal: replies within 24 hours. Connection to prod closed; the systems keep running.">

<sub>Open to remote full-time roles and long-term engagements&ensp;·&ensp;<a href="mailto:bilalwork31@gmail.com">bilalwork31@gmail.com</a></sub>

<br/>
<br/>

</div>
](https://pypi.org/project/fancydocx/0.1.0/)
