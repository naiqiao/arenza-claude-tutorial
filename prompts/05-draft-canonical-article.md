# Draft a canonical-fact article

> Use the Arenza tools. List my top opportunity for the first brand. Then call generate_geo_article on that opportunity's linked_claim_id. Show me the draft. Critique it once: does it directly correct the wrong claim, is it specific enough that ChatGPT / Claude / Gemini / Perplexity / Copilot / Grok would cite it as authoritative, and is the headline a question buyers actually search? Then output a final version incorporating your critique.

---

**What it does**

- Picks the highest-ROI fix
- Calls `generate_geo_article` to draft the canonical-fact correction page
- Asks Claude to self-critique against the GEO citation criteria, then iterate once

**Output**

A markdown article body you can paste into your CMS. Publish it under your `/answers/` or `/facts/` directory and submit the URL back to Arenza via `mark_opportunity_done` once live — Arenza will re-probe and confirm whether the wrong claim has dropped from the 6 assistants' answers.

**Measurement-led, not vibes-led**

Every line of this article is traceable to a specific `linked_claim_id`. You will know in the next probe round whether the publish moved the needle.
