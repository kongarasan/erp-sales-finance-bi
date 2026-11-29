# What the data says

Findings from the invoice dataset as of **2026-11-26** (the latest invoice date in the data, which the model uses as "today"). The dataset is synthetic but deterministic (seed 42), so every figure below reproduces exactly from `generate_data.py`.

Figures are after the cleaning the README asks for: 15 exact duplicate rows removed, 120 payments dated before their invoice voided, customer names trimmed.

---

### 1 · The overdue problem is a bad-debt tail, not slow payment

**Observation.** Of €4.17M overdue, **56% sits in the 90+ bucket** (€2.34M across 423 invoices), while 61–90 days is almost empty (€35k, 9 invoices). The ageing profile is bimodal: invoices are either collected inside ~60 days or they stop moving altogether.

**Implication.** A hollow 61–90 bucket means these are not customers paying slowly. They are disputes, credit notes never issued, or accounts that will not pay. Treating them as a dunning problem will not recover them.

**Recommendation.** Split the 90+ bucket out of the dunning workflow into a collections and write-off review. Everything 0–60 is normal trading; the €2.34M is where the finance conversation belongs.

---

### 2 · 2026 looks flat and isn't

**Observation.** Full-year net revenue reads 2023 €62.5M → 2024 €71.6M (+14.7%) → 2025 €77.0M (+7.6%) → 2026 €77.3M (+0.4%). But 2026 holds only 11 months. Compared like for like against the same window of 2025, **2026 is +11.0%**.

**Implication.** Anyone reading the yearly bar chart concludes growth has stopped. It hasn't.

**Recommendation.** Lead the Sales Overview page with `Revenue YTD YoY %`, not the raw yearly total, and label the current year as partial.

---

### 3 · DSO overstates how slowly customers actually pay

**Observation.** DSO is **52.0 days**, but the mean time to pay a settled invoice is **41.5 days** (median 39). The 10-day gap is the stuck 90+ receivables sitting in the numerator.

**Implication.** DSO is being read as a collections-efficiency measure when it is really collections efficiency plus bad debt. Pushing the operational teams harder will barely move it.

**Recommendation.** Report DSO alongside median days-to-pay. If DSO falls while days-to-pay stays flat, the improvement came from write-offs, not from collections.

---

### 4 · Late payment is the rule, but only barely late

**Observation.** **62.3% of paid invoices land after terms** — yet the average overrun is only 4 to 6 days. Key Accounts are the *best* payers (+4.1 days over terms), SMB the worst (+6.5).

**Implication.** The agreed terms do not describe actual behaviour. A payment-terms field that is wrong two times out of three cannot carry a cash forecast.

**Recommendation.** Either shift terms to match observed behaviour, or start dunning at terms + 7 rather than at terms, so the reminder queue holds genuine exceptions instead of nearly everyone.

---

### 5 · Credit risk and revenue concentration do not overlap

**Observation.** 99 customers are chronic late payers (averaging more than 15 days over terms across 10 or more invoices), together **8.2% of net revenue**. **None of them is in the top 20 by revenue.**

**Implication.** The worst case — a major account that also does not pay — does not exist here. The two risks can be managed separately.

**Recommendation.** Tighten terms or require prepayment for those 99 without an escalation path to sales leadership, since no key relationship is exposed.

---

### 6 · Concentration is moderate, not acute

**Observation.** Top 10 customers = 30.1% of net revenue, top 20 = 39.7%, top 50 = 55.6%. It takes **175 of 800 customers (22%) to reach 80%** — a flatter curve than the classic 80/20.

**Implication.** Losing the largest customer costs roughly 4% of revenue, not 15%. Concentration is worth monitoring, not worth a mitigation programme.

**Recommendation.** Keep the Pareto view as a watch metric. Set a review trigger if the top-10 share crosses 35%.

---

### 7 · Receivables risk is not segment-driven

**Observation.** Each segment's share of open AR tracks its share of revenue almost exactly: Key Account 51.2% / 53.7%, Mid-Market 29.5% / 28.5%, SMB 19.3% / 17.8%.

**Implication.** A hypothesis worth ruling out: no segment carries disproportionate receivables risk. The exposure in finding 1 is customer-specific, not structural.

**Recommendation.** Do not build segment-level credit policy. Target individual accounts.

---

### 8 · Two data-quality issues change what you can measure

**Observation.** **1,270 paid invoices (2.1%) have no usable payment date** — 1,150 missing at source plus 120 dated before their own invoice. Separately, `invoice_number` is **not unique**: 10 numbers are shared by two different invoices.

**Implication.** Every days-to-pay and collection figure above is computed on 97.9% of paid invoices and is therefore slightly optimistic — invoices with no recorded payment date are unlikely to be a random sample. And any join or deduplication on `invoice_number` silently merges unrelated invoices.

**Recommendation.** Key everything on the surrogate invoice key, never on `invoice_number`. Track the missing-payment-date rate as a monitored data-quality metric rather than cleaning it away silently — the trend in that rate is itself a signal about the source system.

---

### Revenue by department, for context

| Department | Net revenue | Share |
| --- | --- | --- |
| Vertrieb Maschinen | €104.6M | 36.3% |
| Projektgeschäft | €43.3M | 15.0% |
| Service & Wartung | €29.8M | 10.3% |
| Vertrieb Ersatzteile | €24.3M | 8.4% |
| Key-Account-Management | €24.2M | 8.4% |
