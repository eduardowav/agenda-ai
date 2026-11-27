# agenda-ai

A **scheduling agent** for a small service business (salon, clinic, events): it talks to the customer, checks open slots, books and cancels **with human approval**, and is exposed as an **MCP server**.

> Built in public during a 12-week AI engineering study plan (Dec 2026 – Feb 2027). This repo grows every week.

## Why

Small businesses lose bookings to slow replies and double-booked slots. An agent can handle the conversation, but booking has side effects, so every action must be safe to retry (idempotent) and anything that changes the calendar needs a human to approve it.

## Stack (planned)

- **API:** Python, FastAPI
- **Data:** Supabase (Postgres)
- **LLM:** Gemini with tool use, behind a provider-agnostic layer (`llm.py`)
- **Integration:** Model Context Protocol (MCP) server

## Roadmap

- [ ] **v1 · Week 5:** tool use and workflows: idempotent booking
- [ ] **v2 · Week 6:** agent loop with human approval before any change
- [ ] **v3 · Week 7:** expose the scheduling tools as an MCP server
- [ ] **v4 · Week 11:** capstone: README, demo and lessons learned

## Status

🚧 Starts in **week 5 (Dec 28, 2026)**.
