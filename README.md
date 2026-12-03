<div align="center">

<p align="center">
  <img src="./assets/banner_2.svg" width="700" />
</p>

### Bilal Sharif

<a href="https://bilalsharif.work"><img src="https://img.shields.io/badge/bilalsharif.work-2E3440?style=for-the-badge&logo=firefoxbrowser&logoColor=88C0D0" alt="Website" /></a>
<a href="mailto:bilalwork31@gmail.com"><img src="https://img.shields.io/badge/Email-2E3440?style=for-the-badge&logo=maildotru&logoColor=BF616A" alt="Email" /></a>
<a href="https://www.linkedin.com/in/bilal-sharif"><img src="https://img.shields.io/badge/LinkedIn-2E3440?style=for-the-badge&logo=linkedin&logoColor=5E81AC" alt="LinkedIn" /></a>

<img src="https://img.shields.io/badge/Lahore-4C566A?style=flat-square&logo=googlemaps&logoColor=A3BE8C" alt="Lahore" />
<img src="https://img.shields.io/badge/UTC%2B5-4C566A?style=flat-square&logo=clockify&logoColor=EBCB8B" alt="UTC+5" />
<img src="https://img.shields.io/badge/Remote-4C566A?style=flat-square&logo=protondrive&logoColor=88C0D0" alt="Remote" />
<img src="https://img.shields.io/badge/Available_for_work-A3BE8C?style=flat-square&logoColor=2E3440" alt="Available for work" />

</div>

***

I build the systems products depend on: APIs, realtime infrastructure, AI pipelines, and financial logic that has to stay correct under concurrent load. I profile before I optimize, and I design for the failure cases before the happy path.

## Proof

| | Result | Link |
|---|---|---|
| **Laravel Rust**, merged by Taylor Otwell | Typed validation 6.6x faster. 10 KB JSON POST: 709 to 1,553 req/s | [PR #743](https://github.com/laravel/rust-framework/pull/743) |
| **Cauli**, my Rust task queue for Python | 31,712 tasks/s vs Celery's 4,462. 0 tasks lost on `kill -9` | [repo](https://github.com/bilalwork31-cyber/Cauli) |
| **fancydocx**, Word to HTML | OOXML parser written from scratch, zero dependencies | [PyPI](https://pypi.org/project/fancydocx/) |

## Open source

#### [Cauli](https://github.com/bilalwork31-cyber/Cauli): Rust powered distributed task queue for Python

<img src="https://img.shields.io/badge/Rust-CE422B?style=flat-square&logo=rust&logoColor=white" /> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/Apache_2.0-5E81AC?style=flat-square" /> <img src="https://img.shields.io/badge/status-alpha-EBCB8B?style=flat-square" />

| Measurement | Cauli | Others |
|---|---|---|
| No-op dispatch, tasks/s | 31,712 async | Dramatiq 11,407, Celery 4,462 |
| Memory, 10,000 tasks in flight | 152 MiB | Celery gevent 326 MiB |
| `kill -9` mid run, tasks lost | 0 | Celery 8, Dramatiq 24, arq 43 |

#### [fancydocx](https://pypi.org/project/fancydocx/): Word to pixel faithful HTML

<img src="https://img.shields.io/pypi/v/fancydocx?style=flat-square&color=3776AB&label=pypi" /> <img src="https://img.shields.io/pypi/dm/fancydocx?style=flat-square&color=88C0D0&label=downloads" /> <img src="https://img.shields.io/badge/dependencies-zero-A3BE8C?style=flat-square" />

Tables, floating shapes, themes, embedded font recovery, and correct typography metrics. A verification harness scores visual fidelity against Word's own rendering. `pip install fancydocx`

#### [QCA](https://github.com/bilalwork31-cyber/Qwen2.5-Coder-7B-finetuned-): a coding agent trained on a free GPU

Distills frontier model agent trajectories into Qwen2.5-Coder-7B with QLoRA on Kaggle's free 2×T4, exports GGUF, and drives a live agent loop that reads files, runs tests and edits source.

## Stack

Rust · Python · TypeScript · Django · FastAPI · PostgreSQL · Redis · Celery · Docker · AWS · React · Next.js

***

<div align="center">

<sub>Open to remote full time roles and long term engagements&ensp;·&ensp;<a href="mailto:bilalwork31@gmail.com">bilalwork31@gmail.com</a></sub>

</div>
