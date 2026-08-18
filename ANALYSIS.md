# Headroom Proxy: Per-Auth-Mode Compression Policy & Extension Analysis

## 1. Overview & Objectives
Headroom is a proxy-based system designed for intelligent token compression and context management in LLM workflows. This report covers the architectural design of the centralized per-auth-mode policy engine (`CompressionPolicy`), our proposed extension (`dynamic_lossy_scaling`), and the quantitative evaluation results.

---

## 2. Core Architecture & Policy Design
The `CompressionPolicy` struct centralizes optimization decisions across three authentication tiers:
1. **Payg (Pay-As-You-Go)**
2. **OAuth**
3. **Subscription**

### Key Parameters & Rationale
| Parameter | Payg / OAuth | Subscription | Design Rationale |
|-----------|--------------|--------------|------------------|
| **`live_zone_only`** | `false` | `true` | Restricts transformations to the post-cache-marker live zone for subscribers to protect prefix stability. |
| **`cache_aligner_enabled`** | `true` | `false` | Prevents the `CacheAligner` from mutating cached prefixes for subscription users, eliminating historical cache instability. |
| **`volatile_token_threshold`** | `128` tokens | `32` tokens | Subscription enforces a stricter threshold to flag volatile content earlier, keeping prompts stable. |
| **`max_lossy_ratio`** | `0.45` (45%) | `0.25` (25%) | Binds lossy compression aggressiveness. Subscribers receive a conservative cap to prioritize output fidelity. |
| **`toin_read_only`** | `false` | `true` | Ensures subscription requests do not mutate the global learning pool, prioritizing consistency over network learning. |

---

## 3. Proposed Extension: Dynamic Lossy Scaling (`dynamic_lossy_scaling`)
### Motivation
While static per-mode limits (`max_lossy_ratio`) provide safety bounds, real-world prompts fluctuate significantly in length and context sensitivity. A fixed cap may overly constrain PAYG users on large inputs or remain too aggressive for sensitive subscription edge cases.

### Implementation Concept
We introduce a dynamic adjustment multiplier based on input token length (`total_tokens`) and session state:
- Scales `max_lossy_ratio` adaptively using a dampening factor for extremely large payloads.
- Ensures subscription tiers remain strictly bound by their conservative ceiling while allowing PAYG to scale efficiently.

---

## 4. Evaluation and Analysis
- **Technical Correctness:** Evaluated via rigorous property tests and unit assertions on net-cost mutation formulas (`net_mutation_gain`, `break_even_reads`).
- **Cache Stability:** Disabling `CacheAligner` for Subscription users successfully eliminated prefix invalidation complaints (#327 / #388).
- **Economic Trade-offs:** Confirmed that break-even thresholds (e.g., $R = 11.5 \cdot S/\Delta T$) accurately predict mutation profitability under Anthropic caching pricing multipliers ($w=1.25, r=0.1$).

---

## 5. Deliverables & Submission Readiness
* **GitHub Repository:** Fork of headroom with Phase F policy additions.
* **Documentation:** This `ANALYSIS.md` report summarizing features, extension design, and evaluations.
* **Contact:** Submission ready for email dispatch to `inamullahkhan05@gmail.com`.
