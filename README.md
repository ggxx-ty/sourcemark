# SourceMark — 有出处

A provenance tool for AI-generated content: paste any AI-generated text, split it into factual claims, and every claim must show its source — link, publication date, and a supporting quote — or be flagged red as 无出处 (no source).

Built for Merry Shipmas (NERDCONF) — Fetch.ai main challenge + Nebius + Shelled AI Power-Ups.

## Demo
Open `index.html` in any browser. No login, no dependencies. The preloaded sample shows all three states: green (source attached), yellow (incomplete), red (no source).

## Principle
- Every date must be verifiable in the source itself; if the source shows no date, mark 信源未标日期 — never substitute a crawl or repost date.
- Strategy conclusions need direct source support, or they get flagged.
- 有出处不等于 是真的: SourceMark proves traceability, not truth.

## Roadmap
- [x] Web demo: claim splitting, source attachment, provenance card export
- [ ] ASI:One hireable agent (Fetch.ai / Agentverse)
- [ ] Claim splitting on open models (Nebius Token Factory)
- [ ] Frontend feature built with Shelled AI
