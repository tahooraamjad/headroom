
# Headroom Proxy: Per-Auth-Mode Compression Policy & Proposed Extension Analysis

## 1. Overview

Headroom is a proxy-based system designed to reduce LLM context size, token usage, and associated costs through intelligent compression, caching, and context-management techniques.

This analysis reviews the existing per-auth-mode compression policy architecture and proposes a potential extension called **Dynamic Lossy Scaling**.

The goal of the proposed extension is to make lossy compression more adaptive to input size and context conditions rather than relying only on fixed per-auth-mode limits.

---

## 2. Existing Compression Policy Architecture

The repository contains a centralized `CompressionPolicy` that provides compression-related behavior for three authentication modes:

1. PAYG (Pay-As-You-Go)
2. OAuth
3. Subscription

The policy is implemented in:

`headroom/transforms/compression_policy.py`

The current policy contains five important controls:

| Parameter | PAYG / OAuth | Subscription | Purpose |
|---|---:|---:|---|
| `live_zone_only` | `False` | `True` | Restricts Subscription transformations to the live zone to protect cached prefixes. |
| `cache_aligner_enabled` | `True` | `False` | Prevents Subscription requests from modifying cached prefixes through CacheAligner. |
| `volatile_token_threshold` | `128` | `32` | Provides different sensitivity to volatile content across authentication modes. |
| `max_lossy_ratio` | `0.45` | `0.25` | Provides different upper bounds for lossy compression aggressiveness. |
| `toin_read_only` | `False` | `True` | Prevents Subscription requests from writing new TOIN observations. |

PAYG and OAuth currently use the same policy configuration, while Subscription uses a more conservative configuration focused on cache stability and consistency.

---

## 3. Existing Cost-Aware Policy Logic

The `CompressionPolicy` also contains cost-aware methods including:

- `net_mutation_gain()`
- `should_mutate_deep()`
- `break_even_reads()`

These methods estimate whether modifying cached content is economically beneficial.

The implementation accounts for Anthropic prompt-cache pricing using:

- Cache write multiplier: `1.25`
- Cache read multiplier: `0.1`
- One-hour cache write multiplier: `2.0`

The break-even calculation is based on the relationship between:

- tokens removed (`delta_t`)
- cached suffix size (`suffix_tokens`)
- expected future reads
- probability that the cache remains alive

This provides a useful foundation for making compression decisions based not only on token reduction but also on expected caching cost.

---

## 4. Existing Adaptive Compression Mechanism

The repository also contains an adaptive sizing mechanism in:

`headroom/transforms/adaptive_sizer.py`

The `compute_optimal_k()` function determines how many items should be retained instead of relying exclusively on a fixed number.

The current mechanism uses several stages:

### Tier 1 — Fast Path

Small inputs are handled directly, while near-duplicate content is detected using SimHash.

### Tier 2 — Information Saturation

The implementation builds a cumulative unique-bigram coverage curve and applies a Kneedle-style approach to identify a point where additional items provide less new information.

### Diversity Awareness

A diversity ratio is calculated using the number of unique SimHash groups relative to the total number of items.

### Tier 3 — Validation

The selected value of `k` is validated using zlib compression ratios. If the selected subset appears significantly less diverse than the full input, the retained amount can be increased.

This existing mechanism demonstrates that Headroom already supports adaptive decisions based on the information content of an input.

---

## 5. Proposed Extension: Dynamic Lossy Scaling

### Motivation

The current `max_lossy_ratio` values are static per authentication mode:

- PAYG / OAuth: `0.45`
- Subscription: `0.25`

A fixed upper bound is simple and predictable, but prompts can vary significantly in size and information density.

For example, applying the same effective compression aggressiveness to a small prompt and a very large prompt may not always provide the best trade-off between token savings and information retention.

Therefore, a possible extension is **Dynamic Lossy Scaling**.

### Proposed Concept

Instead of treating `max_lossy_ratio` as the only compression limit, the system could calculate an effective lossy ratio based on runtime input characteristics.

Possible inputs to the scaling function include:

- total input tokens
- estimated information density
- session/context length
- cache state
- authentication mode
- estimated compression benefit

A conceptual formulation is:

`effective_ratio = base_ratio × scaling_factor`

where:

- `base_ratio` comes from `CompressionPolicy.max_lossy_ratio`
- `scaling_factor` is calculated from runtime input characteristics
- the resulting value is always bounded by the policy limits

For example, a large PAYG context could receive a higher effective compression allowance than a small context, while Subscription would remain constrained by its conservative policy ceiling.

---

## 6. Safety Constraints for the Proposed Extension

The proposed mechanism should not override the existing authentication policy.

The following constraints should remain mandatory:

1. The effective lossy ratio must never exceed `max_lossy_ratio`.
2. Subscription must remain more conservative than PAYG unless explicitly configured otherwise.
3. `live_zone_only` behavior must remain unchanged.
4. Cache-alignment restrictions must remain unchanged.
5. TOIN read-only behavior for Subscription must remain unchanged.
6. The scaling function should be deterministic for the same input conditions.
7. Extremely large inputs should use bounded scaling rather than unlimited compression.

This preserves the existing policy architecture while allowing more adaptive compression behavior.

---

## 7. Evaluation Strategy

The proposed extension should be evaluated using three dimensions.

### 7.1 Compression Efficiency

Measure:

- original token count
- compressed token count
- percentage of tokens removed
- compression latency

The goal is to determine whether dynamic scaling provides additional savings compared with the current static policy.

### 7.2 Information Retention

Evaluate whether dynamically compressed content preserves important information.

Potential measurements include:

- task/output correctness
- retained relevant content
- compression fidelity
- regression tests on sensitive content

### 7.3 Cache Economics

Use the existing cost-aware policy functions to compare:

- expected cache writes
- expected cache reads
- token savings
- estimated net mutation gain

This is particularly important because aggressive compression is not automatically beneficial when cached prefixes are involved.

---

## 8. Repository Validation

The repository was executed and tested in Google Colab.

After installing the missing test dependencies (`respx`, `litellm`, and `pytest-asyncio`), the previously blocked targeted tests completed successfully:

`44 passed in 25.74s`

The full test suite was also executed.

The observed result was:

- **11,032 passed**
- **746 skipped**
- **13 failed**
- **14 errors**
- **9 warnings**

The remaining failures/errors were primarily associated with environment-dependent, platform-specific, optional, or unavailable backend functionality, including:

- ast-grep platform availability
- missing vector-index backends
- missing `cargo`
- platform-specific installation behavior
- memory backend initialization

These failures did not prevent the targeted Python tests related to the examined functionality from passing.

---

## 9. Limitations and Future Work

The Dynamic Lossy Scaling mechanism described in this report is a **proposed extension**, not a claim of an already-merged implementation.

A production implementation would require:

1. Adding the scaling function to the appropriate compression-policy or compression pipeline layer.
2. Adding unit and property-based tests.
3. Evaluating multiple prompt sizes and content types.
4. Comparing static and dynamic compression policies.
5. Measuring information-retention impact.
6. Measuring latency and token savings.
7. Validating behavior across PAYG, OAuth, and Subscription modes.
8. Running the complete regression suite after implementation.

The existing `CompressionPolicy` and `adaptive_sizer` provide suitable architectural foundations for such an extension.

---

## 10. Conclusion

The current Headroom architecture already provides centralized authentication-aware compression policies, cache-aware mutation economics, and adaptive information-based sizing.

The proposed **Dynamic Lossy Scaling** extension would build on these capabilities by adjusting compression aggressiveness according to runtime input characteristics while remaining strictly bounded by the existing authentication-mode policies.

This approach could provide a better balance between:

- token savings
- information retention
- cache stability
- compression cost
- authentication-specific safety constraints

The next development step would be to implement the proposed scaling function and evaluate it against the current static `max_lossy_ratio` policy using controlled benchmarks and regression tests.
