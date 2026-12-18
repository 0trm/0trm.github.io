# gallop

> By Tomás Ravalli (0trm) · Web page: https://0trm.dev/#gallop · Site index: https://0trm.dev/llms.txt

gallop is a set of skills that make a coding agent think like a product data scientist. Each finished question files a record with the effect it found, so the next test is sized from past results rather than a wish. It is Markdown only, runs no code, and has no eval yet. Every question passes routing before any query runs, and many stop there; the rest go to describing what happened, testing what caused it, or predicting what comes next. Its operating layer, [the analytics loop](https://0trm.dev/gallop/loop/), began at a startup where one person ran all analytics with agents: each request is triaged, a second agent re-derives every number, and each report adds a finding the next triage reads.

- Also: [code](https://github.com/0trm/gallop)
- See the full version: [gallop](https://0trm.dev/gallop/) (site)
