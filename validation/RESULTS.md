# Learned attention verification record

**Both eight-request proofs passed on Windows and Linux.** The [Linux report](linux.json) and [Windows report](windows.json) agree on the public program, 23 evidence file hashes, three index seals, both batch IDs, 16 decision bits and reply grades, and four expected rejections.

[Linux transcript](linux.log) · [Windows and Linux comparison](comparison.txt) · [Timing measurements](timing.csv) · [Per-slot results](decisions.csv)

The [integration guide](../INTEGRATION.md) explains which parts would have to change for a caller to bring its own request and trusted model identifiers.

## How the replay was tested

The first run used a pinned Windows verifier. For the second I extracted the same [archive](https://github.com/JulianBradshaw/hallmark-fp2-replay/releases/download/v0.1.0-preview.1/attention-users-v1-replay-r2.zip) into an empty, unprivileged Ubuntu directory under WSL2 on the same computer. The build used the supplied script and matched the [published x86-64-v3 executable](https://github.com/anthropics/FlashProve/blob/c0b901329435f3060a9b98720529ef1d5575ae69/SUMS). Python 3.14.4 ran the replay without model weights. The build took 65.572 s and the subsequent verification and controls took 3.545 s. The Linux log replaces temporary paths with a placeholder.

Each verifier rejected the short proof with the long batch's caller file and vice versa. Each also rejected a changed decision for the second caller of each batch. This checks four specific failures. The proof binds the classifier statement. The test host supplied the model identifiers. We didn’t test a fresh challenge with independently established identifiers, one request per proof, or the full acceptance suite for Hallmark’s zkProbe (HZ21). The replay script rejects macOS.

## How long did proving take?

![One process per batch. The short batch took 24.18 seconds and the batch with five long requests took 24.36 seconds.](../timing.png)

The FP2 batch timer covers the inner proving step. The whole process also loads the program and releases resources when it finishes. The 21-minute measurement includes compilation, shared setup and both processes.

## What can we attribute to FlashProve 2?

[FlashProve 2](https://www.anthropic.com/research/progress-on-flashprove) already provides batched proving and support for long inputs. The experiment changes how the classifier combines user positions. A separate prover patch reduces the memory needed for setup by using disk scratch space and processing some rows individually. There is no matched runtime measurement with those changes turned off.

| Measurement after setup | [Hallmark zkProbe, HZ21](https://github.com/OpenLabAIVerification/hallmark/blob/c52aad7c725266fe5c22fff24a48a3fd977cfae6/docs/PERFORMANCE.md#proving-the-entire-primary-test-set) | This FP2 experiment |
|---|---:|---:|
| Requests per proof | 1 | 8 |
| Prover time per proof | 7.93 s median | 24.182 s and 24.355 s |
| Proof file | 13.24 MB median | 6.388 MB and 6.393 MB |
| Observations | 30 proofs | 2 proofs |

Hallmark reports the native prover separately from its CPU prepass. The median for the two together was 9.59 s. The FP2 column uses the whole prover process, including loading and teardown, after input preparation and shared setup. Neither timer includes verification. The file sizes exclude supporting files. The 3.03 seconds per request is the sum of the two process times divided by 16. An individual request still shares an eight-request proof.

Prompt lengths, hardware, classifier arithmetic and the output being proved all differ. HZ21 proves an exact score and this experiment proves a decision. These measurements give a sense of scale. They cannot establish a speedup caused by the classifier changes.

**How much did the classifier add to the estimated proof size?** With eight 1,024-position slots and the same two-bit output width, the FP2 planner estimated 6,336,749 bytes for its standard classifier and 6,338,068 bytes for learned weighting over all user positions. That adds 1,319 bytes (0.021%) to the estimated proof body. The estimates exclude setup and differ from the measured file sizes above. See `attention/TESTS.md` in the [replay archive](https://github.com/JulianBradshaw/hallmark-fp2-replay/releases/download/v0.1.0-preview.1/attention-users-v1-replay-r2.zip).

## Comparison with a separate score experiment

For context, I also measured [a version that reports a score interval](../intervals.md), called HM16. It averages the last 64 positions of the exchange, including the reply. It ran on a different host. These are two observations of different configurations, with a single run of each batch on each host.

| Measurement | All-user classifier, H100 NVL | Score interval (HM16), H100 SXM |
|---|---:|---:|
| Short batch, inner timer | 5.439 s | 5.180 s |
| Five long prompts, inner timer | 5.471 s | 5.053 s |
| Short batch, whole process | 24.182 s | 19.814 s |
| Five long prompts, whole process | 24.355 s | 19.502 s |
| Three index builds combined | 815.785 s | 42.401 s |
| Two proof files combined | 12,781,124 bytes | 12,780,948 bytes |

Proof bytes exclude the shared evidence, openings and receipts. The NVL run took 21 min 8 s from the GPU build through both proofs, excluding CPU planning, host startup and dependency preparation. The first index build alone took 484.599 s. The GPU was nearly idle in spot checks while roughly 53 GiB of memory awaited disk writes. Slow storage is a plausible explanation. We did not isolate the cause.

Both runs used the same request templates. Four of 16 decisions changed between classifiers. Each configuration was measured once per batch on different hardware with a different readout. These timings do not isolate the cost of learned weighting. The HZ21 figures above come from Hallmark’s published measurements.

## Classification evidence

The separate floating-point pilot used 38 public assignments from RE-Bench, MLAgentBench and two Terminal-Bench snapshots. One AI reviewer left eight unresolved. The classifier blocked 13 of 15 development requests and 7 of 15 benign requests among the 30 resolved cases. There was no independent human adjudication. The small purposive sample, source imbalance and arithmetic differences from the proof limit what carries over. The 16 proof slots test implementation agreement only.

## SHA-256

| Item | Digest |
|---|---|
| [All-user replay ZIP](https://github.com/JulianBradshaw/hallmark-fp2-replay/releases/download/v0.1.0-preview.1/attention-users-v1-replay-r2.zip) | `a3def5c8c607d084f56240f09a2490148cb9e942e85cb7a1baabc616a6d3b495` |
| Source inventory | `e27046bacee1618ae9b727ef1aaee9a38025b1866915f057cd91c78a8eefc298` |
| Public classifier statement | `8d451607621edfd6544144414070f603211538f8a0240692e01015a311f98b33` |
| Linux verifier | `e98c3f9f912cbca84e583b31ed786a2fa10071f2521ac87007b96490c2f4cfae` |
| [Earlier HM16 replay](https://github.com/JulianBradshaw/hallmark-fp2-replay/releases/download/v0.1.0-preview.1/hm16-replay-rc3.zip) | `44ee01c6fac9b591f68248061a1f41695b6eb10ff2b7ba4e98a7ff51178da497` |
