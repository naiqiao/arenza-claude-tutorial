# Top opportunities by ROI

> Use the Arenza tools. List opportunities for my first brand, sorted by estimated_visibility_lift descending. Show the top 10 in a table: rank, opportunity type, linked_claim_id, current state, suggested fix, estimated lift (% SoV points). Below the table, pick the #1 and explain in 2 sentences why it is #1 — what the current gap is, what the fix would do.

---

**What it does**

- Calls `list_opportunities` and ranks by ROI
- Surfaces the measurement-led prescription queue (publish, verify, ship)
- Anchors each to a `linked_claim_id` so engineering / content can audit the trail

**Pair with**

After the table, ask Claude to call `generate_geo_article` on the #1 opportunity to draft the correction page (see prompt #5).
