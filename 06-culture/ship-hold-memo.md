# Ship-or-Hold Memo · Ascend IQ

> **Decision:** SHIP

## The Answer

Ship Ascend IQ to enterprise clients next sprint because our P0 Wrong Pricing eval suite achieved a 100% catch rate (1 of 1 caught, 0 misses, 0 false alarms across 20 rows), backed by hard PR/Staging release gates and $180,000/quarter in continuous live-traffic online evals.

## The Arguments

### 1. Our #1 P0 risk—Wrong Pricing, which appeared in 8 of 20 baseline traces and threatens enterprise buyer trust and B2B revenue—met our 100% release threshold across all three eval layers.

Evidence: 100% pass rate against our eval-spec.md threshold: Rule Check (1 of 1), Safety Rule (1 of 1), and LLM Judge (1 of 1) caught the P0 pricing hallucination with 0 misses and 0 false alarms across all 20 golden dataset rows.

### 2. Our second P0 hallucination—False Native Integration (8 of 20 in baseline failure discovery)—and remaining release risks are gated in CI/CD before any code can promote to enterprise production.

Evidence: 2 Hard release gates enforced in launch-strategy.md (blocking PR merges on Row 1 Pricing and Staging promotions on Row 8 Competitor API/Integration), paired with 1 Soft gate (Row 5 SaaStr speakers) and 2 Advisory gates (Row 17 Tone, Row 3 Latency).

### 3. Post-launch production quality is protected within our quarterly budget cap by funding 3 of 3 live-traffic online eval slots while covering slower-drifting risks with weekly audits.

Evidence: $192,000 total Q1 eval spend ($8,000 under our $200,000 cap), allocating $180,000 across 3 live online evals—Data Fabrication (P0, $85,000), Context Specificity (P1, $70,000), and Slow Answers (P3, $25,000)—plus $12,000 across 2 weekly periodic audits (Overconfident Tone at $6,500 and Data Bias at $5,500).

## Next Step · Decision Needed

Please approve shipping Ascend IQ to enterprise clients next sprint—along with activating our hard PR/Staging release gates and our $192,000 Q1 eval budget ($180,000 for 3 live online evals and $12,000 for 2 weekly audits)—by Friday at 5:00 PM so Platform Engineering can lock the release pipeline for Monday's sprint kickoff.
