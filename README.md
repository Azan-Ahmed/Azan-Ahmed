# Tafsirul Ahmed Azan

CSE student at RUET (Rajshahi University of Engineering & Technology), Bangladesh.
I build AI infrastructure, local-first tools, and small apps with a Bangladesh flavour — mostly zero-dependency, so they run with plain `node` or a single static file.

## AI infrastructure

| Project | What it does |
|---|---|
| [**Unified LLM Gateway**](https://github.com/Azan-Ahmed/unified-llm-gateway) | OpenAI-compatible gateway: virtual API keys with spend/rate limits, model routing with fallback, semantic cache, per-request cost analytics. · [Live demo](https://unified-llm-gateway-yenr.onrender.com) |
| [**RAG Citation Workspace**](https://github.com/Azan-Ahmed/rag-citation-workspace) | Local-first RAG over your own documents: hybrid BM25 + vector retrieval, cited answers, and a verifier that checks every quote against its source. · [Live demo](https://rag-citation-workspace.onrender.com) |
| [**LLM Eval Playground**](https://github.com/Azan-Ahmed/llm-eval-playground) | Prompt/model evaluation: datasets, parallel multi-model runs, graders (including JSON-schema), diff view, run-vs-run regression comparison. · [Live demo](https://llm-eval-playground.onrender.com) |

## Bangladesh-flavoured

| Project | What it does |
|---|---|
| [**Rajshahi Transit Tracker**](https://github.com/Azan-Ahmed/rajshahi-transit-tracker) | Departures board for the Rajshahi area with crowdsourced delay reports (outlier-rejected), an offline PWA map, and Web Push alerts. · [Live demo](https://rajshahi-transit-tracker.onrender.com) |
| [**ContractMind Lite**](https://github.com/Azan-Ahmed/contractmind-lite) | Bangla-first contract risk checker. · [Live demo](https://contractmind-lite.netlify.app/) |
| [**Banglish Scam Shield**](https://github.com/Azan-Ahmed/banglish-scam-shield) | Paste a suspicious SMS/WhatsApp message (Bangla, English, or Banglish); transparent rules flag scam patterns and explain the risk in Bangla + English. · [Live demo](https://azan-ahmed.github.io/banglish-scam-shield/) |
| [**Rickshaw Fare Negotiator**](https://github.com/Azan-Ahmed/rickshaw-fare-negotiator) | Bargaining game on real Dhaka routes — haggle the mama down without making him walk away. · [Live demo](https://azan-ahmed.github.io/rickshaw-fare-negotiator/) |
| [**Dhaka Traffic Chaos**](https://github.com/Azan-Ahmed/dhaka-traffic-chaos) | Canvas driving game: dodge rickshaws that cut in, CNGs that stop randomly, and lane-blocking buses. · [Live demo](https://azan-ahmed.github.io/dhaka-traffic-chaos/) |

## Tools

| Project | What it does |
|---|---|
| [**8086 Visual Lab**](https://github.com/Azan-Ahmed/8086-visual-lab) | Step-through 8086 assembly bench: edit code, step/run, and watch registers, flags, and DOS console output live. · [Live demo](https://azan-ahmed.github.io/8086-visual-lab/) |

The four server apps above ship with 101 passing tests between them and were verified against a real local LLM, Redis, and PostgreSQL where relevant — each repo documents what was proven and what wasn't.

**Tech:** Node.js · JavaScript · Python · 8086 assembly
