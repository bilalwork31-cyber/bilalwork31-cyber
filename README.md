<div align="center">

### Bilal Sharif

Backend and systems engineer — distributed infrastructure, Rust, Python.

Lahore · UTC+5 · Remote

<sub><a href="https://bilalsharif.work">bilalsharif.work</a>&ensp;·&ensp;<a href="mailto:bilalwork31@gmail.com">bilalwork31@gmail.com</a>&ensp;·&ensp;<a href="https://www.linkedin.com/in/bilal-sharif">LinkedIn</a></sub>

</div>

---

I write the layer other people's systems run on: queues, schedulers, parsers, pipelines. The parts that have to stay correct when everything above them isn't.

Most of what I know came from operating systems after they shipped — so I care about clear logs, boring failure modes, and code that doesn't need me in the room to be understood.

<br/>

## cauli

**A distributed task queue for Python. Written in Rust.**

<sub>RUST&ensp;·&ensp;PYTHON&ensp;·&ensp;REDIS&ensp;·&ensp;APACHE-2.0</sub>

Celery's programming model without Celery's runtime cost. A Rust core handles scheduling, dispatch, and retries; Python keeps the decorator API you already write against. Single static worker binary, real backpressure, predictable memory under sustained load.

- Familiar API — `@task`, `.delay()`, `.apply_async()`
- Redis broker, with pluggable transport
- Native scheduling, retries, and dead-lettering
- One binary. No fork-per-task tax.

`pip install cauli` · [repository](https://github.com/bilalsharif/cauli) · [documentation](https://github.com/bilalsharif/cauli#readme)

<br/>

## fancydocx

**Word documents to pixel-faithful HTML.**

<sub>PYTHON&ensp;·&ensp;ZERO DEPENDENCIES&ensp;·&ensp;OOXML&ensp;·&ensp;PYPI</sub>

An Office Open XML parser written from scratch: tables, floating shapes, themes, embedded font recovery, correct typographic metrics. Ships with a batch CLI and a verification harness that scores output against Word's own rendering.

`pip install fancydocx` · [PyPI](https://pypi.org/project/fancydocx/)

<br/>

## QCA

**A coding agent trained on a free GPU.**

<sub>QWEN2.5-CODER-7B&ensp;·&ensp;QLORA&ensp;·&ensp;GGUF&ensp;·&ensp;KAGGLE 2×T4</sub>

End-to-end pipeline distilling frontier-model reasoning and agent trajectories into a 7B model: dataset construction, QLoRA training inside Kaggle's free tier, evaluation, quantized export, and an OpenAI-compatible endpoint. The result drives a live agent loop — exploring a repository, reading files, running tests, editing source.

<br/>

## Stack

**Systems** — Rust, Python, TypeScript, Node.js
**Backend** — Django, DRF, FastAPI
**Data and infra** — PostgreSQL, Redis, MongoDB, Celery, Docker, Nginx, Linux, AWS
**When documentation runs out** — reverse engineering, protocol recovery, production debugging

<br/>

---

<div align="center">

<sub>If it isn't clean, it isn't finished.</sub>

<br/>
<br/>

<sub>Open to remote roles and long-term engagements&ensp;·&ensp;<a href="mailto:bilalwork31@gmail.com">bilalwork31@gmail.com</a></sub>

</div>
