# Veritas Research Agent

**An AI agent that researches your documents, answers with citations, stays inside strict limits, and proves its own quality.**

Built in public over seven days by **Mohammad Shafee**. Most agent demos stop at "it replied". Veritas is built around the parts that make an agent trustworthy in real work: grounding, permissions, stopping rules and evaluation.

## What it does

Give it a set of documents and a question. Veritas plans the research, retrieves the relevant passages, drafts an answer where every claim points back to a source passage, then a critic pass checks the draft against the sources before anything is returned. If the answer is not in the documents, it says so instead of inventing one.

## Architecture

```
question
   |
   v
[Planner]  breaks the question into research steps
   |
   v
[Researcher]  retrieves passages via tools, inside step and budget limits
   |
   v
[Writer]  drafts an answer with citations to retrieved passages
   |
   v
[Critic]  verifies each claim against its citation, rejects unsupported claims
   |
   v
answer + citations + run log (steps, latency, estimated cost)
```

## Design rules

- **Grounded or silent**: no citation, no claim. "Not in the documents" is a valid answer.
- **Tool permissions**: the agent can only call tools in an explicit registry, each with its own limits.
- **Hard stop conditions**: maximum steps, maximum tool calls and a time budget; the loop cannot run away.
- **Structured outputs**: every agent step returns validated structured data, not free-form text that downstream code has to guess at.
- **Works offline**: a demo mode runs with no API key at all (extractive answers). An optional LLM provider can be enabled with an environment key; keys are never committed.
- **Evaluated, not vibes**: a golden-question set scores citation correctness and faithfulness, and the results are published in this repo.

## Build plan (7 days)

- [x] Day 1: problem, architecture, safety and evaluation plan (this README)
- [ ] Day 2: document ingestion, chunking and local retrieval with citations
- [ ] Day 3: planner/researcher/writer/critic loop, tool registry, limits
- [ ] Day 4: optional LLM adapter, structured-output validation, offline fallback
- [ ] Day 5: evaluation harness with golden questions and a results report
- [ ] Day 6: CLI and API service, run logging, demo script
- [ ] Day 7: final README with real evaluation results, licence, verification

## Stack

Python, FastAPI, pytest. The core agent loop has no heavy framework dependency, by design.

## Author

Mohammad Shafee — Gen AI Engineer and Data Scientist, Hyderabad, India.
GitHub: [@shafee05](https://github.com/shafee05)
