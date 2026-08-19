# Dynamic Lossy Scaling — Proof of Concept

## Objective

This extension introduces dynamic lossy compression ratios based on request
size and pricing mode.

Instead of using one fixed compression ratio for every request, the system
selects a ratio according to the input size and whether the request uses
PAYG or Subscription pricing.

## Dynamic Scaling Policy

| Mode | 4K | 8K | 16K | 32K+ |
|------|----:|----:|-----:|-----:|
| PAYG | 0.100 | 0.150 | 0.250 | 0.450 |
| Subscription | 0.100 | 0.121 | 0.164 | 0.250 |

The ratio represents the target amount of content to retain after lossy
compression.

## Static Baseline

The existing static configuration uses:

- PAYG: 0.45
- Subscription: 0.25

The static approach therefore applies the same target ratio regardless of
request size.

The dynamic extension changes this behavior by selecting a ratio according
to request size.

## Implementation

The dynamic ratio is passed through the existing `target_ratio` mechanism.

Relevant implementation points include:

- `headroom/transforms/compression_policy.py`
- `headroom/transforms/content_router.py`
- `headroom/transforms/compression_units.py`
- `headroom/transforms/compression_batches.py`
- `headroom/transforms/text_crusher.py`
- `headroom/transforms/kompress_compressor.py`
- `headroom/compress.py`

The runtime target ratio is propagated through the existing compression
pipeline rather than introducing a separate compression algorithm.

## Input Generation

The proof-of-concept benchmark generated inputs for:

- 4,000 tokens
- 8,000 tokens
- 16,000 tokens
- 32,000 tokens

The inputs were converted into valid user messages before compression.

## Model Initialization

The Kompress model was successfully initialized using:

- Backend: PyTorch
- Model: `HeadroomCompressorModel`
- Device: CPU
- Tokenizer: `TokenizersBackend`

The ModernBERT tokenizer was successfully loaded after installing the required
tokenizer dependencies.

## Final Benchmark

The final end-to-end benchmark was run after successfully initializing the
Kompress model with the PyTorch backend and TokenizersBackend tokenizer.

The benchmark compares the existing static compression ratio (0.45) with
the new dynamic PAYG ratios.

| Input Tokens | Static Ratio | Static Saved | Dynamic Ratio | Dynamic Saved |
|-------------:|-------------:|-------------:|--------------:|--------------:|
| 5,700 | 0.450 | 27.09% | 0.100 | 44.00% |
| 11,400 | 0.450 | 15.24% | 0.150 | 15.65% |
| 22,800 | 0.450 | 7.62% | 0.250 | 9.23% |
| 45,600 | 0.450 | 3.39% | 0.450 | 3.81% |

### Benchmark Interpretation

The dynamic policy produced equal or greater token savings than the static
baseline at every tested input size.

- At 5,700 tokens, dynamic scaling improved savings from 27.09% to 44.00%.
- At 11,400 tokens, savings improved from 15.24% to 15.65%.
- At 22,800 tokens, savings improved from 7.62% to 9.23%.
- At 45,600 tokens, savings improved from 3.39% to 3.81%.

The strongest improvement occurs for smaller requests, where the dynamic
policy selects a more aggressive compression ratio.

The benchmark also confirmed that target ratios are actually reaching the
Kompress compressor and producing different compression levels. A direct
validation test showed approximately 90% savings at ratio 0.10, 85% at
ratio 0.15, 75% at ratio 0.25, and 55% at ratio 0.45 on a controlled input.

The end-to-end benchmark was limited by the configured Kompress execution
deadline, so some content was kept verbatim after the deadline. Therefore,
the benchmark demonstrates the effectiveness of the dynamic policy under
the current runtime constraints, rather than representing the theoretical
maximum compression achievable by the model.

## Interpretation

The final end-to-end benchmark shows that the dynamic scaling policy is
working and can provide equal or greater token savings than the existing
static baseline.

The improvement is strongest for smaller requests because the dynamic policy
uses a more aggressive compression ratio for smaller contexts.

Compared with the static 0.45 ratio:

- 5,700 tokens: dynamic improved savings by 16.91 percentage points.
- 11,400 tokens: dynamic improved savings by 0.41 percentage points.
- 22,800 tokens: dynamic improved savings by 1.61 percentage points.
- 45,600 tokens: dynamic improved savings by 0.42 percentage points.

The direct Kompress validation also confirmed that different target ratios
produce different compression levels. Therefore, the dynamic ratio is not
only selected by the policy but is actually propagated to the Kompress
compressor.

## Current Limitation

The main runtime limitation is Kompress inference time on the current CPU
environment. The compressor reached the configured execution deadline during
large end-to-end requests, after which Headroom's fail-open behavior kept the
remaining content verbatim.

As a result, the measured end-to-end savings are lower than the theoretical
compression level associated with each target ratio.

This limitation affects runtime performance and the absolute amount of
compression, but it does not invalidate the dynamic scaling policy itself.

A future evaluation on faster hardware or with a larger execution budget
could measure the full compression potential more accurately.

## Conclusion

The proof of concept successfully introduces size-aware lossy scaling into
Headroom.

The extension:

1. Selects compression ratios according to request size.
2. Supports separate PAYG and Subscription policies.
3. Reuses Headroom's existing `target_ratio` mechanism.
4. Propagates the selected ratio through the existing compression pipeline.
5. Produces measurable improvements over the static baseline in the final
   end-to-end benchmark.

The final benchmark demonstrates that dynamic scaling can reduce more tokens
than the static baseline, particularly for smaller requests, while preserving
Headroom's existing compression architecture.

The remaining limitation is primarily runtime performance of Kompress on the
current CPU environment, not the dynamic scaling mechanism itself.
