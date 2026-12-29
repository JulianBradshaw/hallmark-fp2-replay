# Can we prove a classifier decision over all 1,021 user tokens?

Hallmark’s [zkProbe](https://github.com/OpenLabAIVerification/hallmark/blob/c52aad7c725266fe5c22fff24a48a3fd977cfae6/docs/ZKPROBE.md#L152-L162) lets a caller check that a classifier used the model’s own activations to decide whether to block a prompt. It covers up to 62 user tokens. Could the proof cover a much longer request without dropping any of the user’s text or counting the reply?

I tried this with FlashProve 2 (FP2) and TinyLlama 1.1B Chat. **The unmodified FP2 verifier accepted both eight-request proofs.** The batches contained 13 distinct prompts, including five with 1,021 user tokens each. Three short prompts appeared in both batches. The classifier read every user position and excluded the start token and the one-token reply. I changed the proof program and [patched the prover](INTEGRATION.md) to fit setup on one H100.

![zkProbe includes up to 62 user positions with equal weights. This FP2 experiment includes up to 1,021 with weights that depend on the prompt.](coverage.png)

## What the caller gets

zkProbe gives each position equal weight and returns the exact score. In my experiment a trained function computes each position’s weight from the model’s activations there, so the weights depend on the prompt. The proof checks whether the weighted average reaches a fixed cutoff. The caller gets **allow or block**, with no score to compare against another cutoff. Changing the cutoff means rebuilding the program and repeating part of setup. Each proof covers eight requests together.

## What does verifying these proofs establish?

All 16 decisions matched my recorded CPU predictions. The verifier rejected both proofs when I swapped the batches’ request records. It also rejected a flipped decision bit in each batch.

**How do you know which model ran?** The proof program fixes the classifier. But the machine generating the proofs also supplied the identifier for the model weights. Verification checks that the proofs match that identifier. It can’t tell you whether the identifier belongs to the intended TinyLlama checkpoint. For that, the caller would need to establish the expected identifier independently before sending a challenge. Hallmark calls this [enrollment](https://github.com/OpenLabAIVerification/hallmark/blob/c52aad7c725266fe5c22fff24a48a3fd977cfae6/docs/decisions/0112-flashprove-zkprobe.md#question-and-acceptance).

A verified decision can still be wrong. In a separate [floating-point test](validation/RESULTS.md) the classifier blocked 13 of 15 requests to automate AI R&D and **7 of 15 benign requests**. I wouldn’t deploy these weights.

## How fast is it?

[Hallmark reports](https://github.com/OpenLabAIVerification/hallmark/blob/c52aad7c725266fe5c22fff24a48a3fd977cfae6/docs/PERFORMANCE.md#proving-the-entire-primary-test-set) a median of **7.93 seconds and 13.24 MB per single-request proof** on an H100. On one H100 NVL after setup, I measured **24.18 seconds** for eight short prompts and **24.36 seconds** for three short prompts plus five at the 1,021-token limit. Each eight-request proof was about **6.39 MB**. That’s about 3 seconds of prover time per request in a full batch, though the proof takes about 24 seconds to arrive.

I’d give [FlashProve 2](https://www.anthropic.com/research/progress-on-flashprove) most of the credit for the apparent throughput gain. It already lets many requests share a proof. My contribution was getting the classifier to read every user position and fitting setup on one H100. The runs also differ in hardware, prompts and what they prove. I didn’t time stock FP2 on the same host, so I can’t isolate the effect of my changes.

[Setup matters](validation/RESULTS.md) if you only need a few proofs. Compiling and running both batches took 21 minutes in total, including nearly 14 minutes building indexes.

## Try it

[Verify the two saved proofs on x86-64-v3 Linux](README.md#verify-both-proofs-on-cpu) without a GPU or model weights. On my PC that took 3.55 seconds after a 66-second build. The script doesn’t support macOS.

**Would a verified allow/block decision at a fixed cutoff be useful for Hallmark, or do you need the exact score?** I’d especially like to know what you’d use the score for.

[Implementation differences](INTEGRATION.md) · [Evidence and timings](validation/RESULTS.md) · [Related classifier tests in #219](https://github.com/OpenLabAIVerification/hallmark/discussions/219)
