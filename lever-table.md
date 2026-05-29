# Path A — Lever Table

**Use case:** AI-Powered Competitive Intelligence Platform
**Functional unit (R):** One fully refreshed competitor intelligence report delivered to a user

---

| Lever | Current assumption (honest guess) | Better alternative to explore |
|-------|----------------------------------|-------------------------------|
| **Model / size** | GPT-4-class model used for all pipeline steps including simple extraction tasks | Route simple extraction to GPT-3.5 / Claude Haiku; keep GPT-4o only for final battlecard generation. Pair any downgrade with a 5-10% sample eval. |
| **Call pattern (batch, cache, sync)** | Daily full-refresh per competitor, synchronous, zero caching — estimated 60-70% of calls return near-identical outputs to prior run | Introduce semantic similarity cache (Redis + embedding distance check). Skip LLM call if content hash delta is below threshold. |
| **Infra / region / retention** | Default US-East inference region (avg 0.38 kg CO2e/kWh); all scrapes, embeddings, and reports stored indefinitely with no TTL | Route batch jobs to low-carbon region using Electricity Maps API. TTL: raw scrapes deleted after 7 days, embeddings expired after 60 days, reports archived after 90 days. |

---

## Stretch hypothesis

If we implement the semantic cache, we expect >= 50% fewer LLM calls per report cycle within 2 weeks.
Metric to watch: `llm_calls_per_R` at API gateway. Success = >= 50% reduction vs baseline week.