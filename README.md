# Johannes Neutze

**Engineering Manager at DoorDash / Wolt, Munich.**

I led an 11-person cross-functional team across two orgs on Merchant CRM, an internal workflow platform, owning engineering and product. Before that, my team owned the order workflows that 150k+ merchants in 25+ countries run their business on. I came up through Android engineering. My CV and [LinkedIn](https://www.linkedin.com/in/johannes-neutze) cover the career. Here is what I can share publicly: two benchmarks and my home setup.

## Public benchmarks

**[`ocr-bakeoff`](https://github.com/neutze/ocr-bakeoff): which OCR engine reads your own documents best.** Tests up to eleven vision models and five classic engines on the same pages, scoring what an archive cannot lose (letterhead, footer) instead of whole-page similarity. It runs locally and makes look-alike test documents with invented text, so no real document has to be opened.
*What it found:* one classic engine reads, a second checks it, and a vision model reads the pages where the two agree less than 80%. That read more of the real scans than the vision model on every page, in far less time, and replaced the setup I ran before. *What I'd change:* pin the model runtime. An automatic update changed it in the middle of the run, and I found it two days later in the run records.

**[`pdfa-bench`](https://github.com/neutze/pdfa-bench): can you add a text layer to a PDF and mark it PDF/A without breaking the file?** Measures eleven methods in one command against frozen masters and veraPDF, on a constructed corpus with no real documents.
*What it found:* the usual recipe, letting Ghostscript rewrite the file, broke 13 of 19 test files. The four methods that only add the text on top of the page broke none.

## What I run at home

Two machines I own: a Mac runs the local models on llama.cpp, and a small home server runs the apps that call them and the CI that builds everything. The documents the apps read are my own records, so the pipeline that reads them runs only on the local models, with no cloud model APIs. I write the software with a coding agent that works on the code: the written spec changes first, and a change lands only through the repository's Docker CI gate. It is personal-scale: one household, no availability target.

**One repo owns the model servers.** Model files, ports, GPU layers and how much context the hardware can afford are declared once, in a single `servers.toml`. The apps call `GET /props` on the running server for the context window it actually has. Copying the config into each app is faster to write, but goes stale whenever a server changes. The cost: those server keys are now a published interface, so renaming one breaks a consumer at run time with nothing failing in the producer.

**I took back my first pipeline design.** The first document classifier ran two models independently and a third as judge, because I trusted agreement between two runs more than one model's self-assessment. Then a simpler design was built and tested: fixed rules first, then one small model held to a schema and closed lists, then checks in code. In the first dry runs the small model was sure of some wrong values that the checks let through, so the checks were tightened between runs. After that I asked whether two models and a judge were more than the job needed, and dropped them. I gave up the agreement signal I had argued for. One model now runs per document instead of three; only what clears the checks is written, and the rest waits for me.

**A CI I can leave alone.** Every repository's gate runs in a Docker image made for it, and green pull requests merge through a queue with two slots, docs and code. One rule came from a failure: a gate counts green only on its own last success line, after a merge landed on cut-off output.

The rest is private for now: a document pipeline, a Paperless classifier, download and photo sorters, plus the CI and observability behind them. Happy to walk through any of it.

## Elsewhere

- [LinkedIn](https://www.linkedin.com/in/johannes-neutze)
- [github@neutze.de](mailto:github@neutze.de)
