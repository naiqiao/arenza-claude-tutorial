# Brand-vs-competitor head-to-head

Paste this into Claude (Desktop or Code) after wiring the Arenza MCP server.

---

> Use the Arenza tools. List my brands, then for the first brand: pull its overview and the overview of its top competitor. Show me a side-by-side table with these columns: brand, share-of-voice (SoV) %, mention rate per LLM (ChatGPT / Claude / Gemini / Perplexity / Copilot / Grok), wrong-claim count last 30 days. Below the table, narrate in 3 sentences where I am losing — be blunt, no hedging.

---

**What it does**

- Calls `list_brands` → picks the first
- Calls `get_brand_overview` for your brand and one competitor
- Renders a 2-row table comparing the two across all 6 LLMs
- Asks Claude to narrate the gap in plain language

**Variations**

- Replace "first brand" with `brand_id: <uuid>` for a specific brand
- Replace "top competitor" with a named one: `Anker` / `Bose` / etc.
- Add `for the JP market only` to scope by region
