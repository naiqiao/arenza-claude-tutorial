# Wrong-claim audit (this week)

> Use the Arenza tools. List opportunities for my first brand, filter to type=wrong_claim with detected_at within the last 7 days. For each one, show: which LLM said it (ChatGPT / Claude / Gemini / Perplexity / Copilot / Grok), the verbatim wrong quote, the canonical correct fact, and the suggested fix URL to publish. Group the output by LLM.

---

**What it does**

- Calls `list_opportunities` with the wrong-claim filter
- Returns a per-LLM grouped audit ready to paste into a Linear ticket or a comms doc
- Each finding is anchored to a `linked_claim_id` so you can verify in the Arenza dashboard

**Why this prompt is the agency favorite**

A wrong claim caught early — before it propagates across millions of conversations — is the highest-ROI fix in GEO. This is the prompt agency operators run every Monday morning.
