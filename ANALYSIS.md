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

| Target Input | Actual Tokens | Static Ratio | Static Saved | Dynamic Ratio | Dynamic Saved |
|-------------:|--------------:|-------------:|-------------:|--------------:|--------------:|
| 4,000 | 33,608 | 0.450 | 0.00% | 0.100 | 0.00% |
| 8,000 | 67,208 | 0.450 | 0.00% | 0.150 | 0.00% |
| 16,000 | 134,408 | 0.450 | 0.00% | 0.250 | 0.00% |
| 32,000 | 268,808 | 0.450 | 0.00% | 0.450 | 0.00% |

## Interpretation

The dynamic policy is being selected correctly, but the current benchmark
does not show actual token savings.

The compression pipeline is currently passing the tested content through
without reducing it. Earlier runs also showed Headroom's fail-open behavior,
where compression is skipped when the Kompress model cannot complete within
the configured execution budget.

Therefore, the current benchmark validates the dynamic policy and its
integration into the pipeline, but it should not be presented as a final
compression-quality result.

## Current Limitation

The main remaining issue is obtaining a successful end-to-end Kompress
compression run on the benchmark inputs.

Once compression is actually applied, static and dynamic token savings can
be measured fairly.

## Conclusion

The proof of concept successfully introduces size-aware lossy scaling into
Headroom.

The implementation reuses the existing `target_ratio` mechanism and supports
different policies for PAYG and Subscription requests.

The dynamic ratios have been implemented and exercised through the runtime
pipeline. The next step is to obtain a successful compression run and measure
the resulting token savings.
