# What Hallmark would need to maintain

This is a standalone FlashProve 2 experiment. The reusable part is a classifier that weights every user position inside the proof. The current kit replays **two fixed batches**. A maintainer can check the result without adopting the prover changes.

## What changes from zkProbe?

Hallmark’s version of zkProbe is called [HZ21](https://github.com/OpenLabAIVerification/hallmark/blob/c52aad7c725266fe5c22fff24a48a3fd977cfae6/docs/ZKPROBE.md#L152-L162). Both experiments use TinyLlama 1.1B Chat and check the classifier inside the proof. The classifiers differ in how they read the model and what they return.

| Property | Hallmark zkProbe | This FP2 experiment |
|---|---|---|
| User positions | All 1–62, equally weighted | All 1–1,021, with learned weights |
| Excluded positions | Start token, reply and padding | Same, assuming a one-token reply |
| Model arithmetic | Integer | BF16, then an integer classifier calculation |
| Input at layer 12 | Before RMSNorm | After RMSNorm |
| What the caller can check | Exact score against the threshold in the request | Decision at a cutoff fixed in the program, plus a split flag |
| Requests per proof | One | Eight, plus supporting proofs |
| Who establishes the model identity? | Caller, before the challenge | Test host, which also generated the proofs |

I tested prompts with 10, 14, 17, 22, 62 and 1,021 user tokens. The tests check that the proof agrees with the classifier calculation. They don't establish that learned weights improve accuracy.

## Choose the job

| Goal | What it takes |
|---|---|
| Verify the saved results | Run the [CPU replay](README.md) on x86-64-v3 Linux. No weights or GPU. The verifier compares the decisions with saved CPU predictions. |
| Recompute those predictions | Follow `attention/CPU.md` with NumPy and the pinned TinyLlama checkpoint. This checks the arithmetic independently of the receipt. It does not identify the model used by the prover. |
| Prove the same prompts under fresh seeds | Build the full plan on CPU, then follow `attention/GPU.md` with the checkpoint and an H100. The compact replay plan is insufficient. The supplied staging script generates the seeds. |
| Try a new prompt | The demo pins the templates and expected decisions. A new caller interface needs to tokenize the exact input, supply a fresh challenge, keep the original request and check the returned receipt against it. A new request within the same shape and classifier need not change the mathematical rule. The kit has no arbitrary-prompt command. |
| Change the threshold or retrain | Change the public statement and the corresponding constraints, regenerate the affected programs and setup artifacts, then enroll the new identities. The current receipt cannot be rescored at a different threshold. |

## Where the changes live

Paths below are relative to the extracted all-user replay ZIP. The base is [FlashProve at c0b9013](https://github.com/anthropics/FlashProve/tree/c0b901329435f3060a9b98720529ef1d5575ae69).

1. **Classifier.** Under `attention/cpu/extension/`, `attention-users-v1.json` fixes two coefficient vectors and the lookup table. `attention_rule.py` uses both projections on the same normalized layer-12 rows. It checks the sign of the sum of each weight times its rounded score minus the cutoff, or `Σ weight × (value − 568) ≥ 0`. For a frame with one reply token, this excludes the start token and reply. `attn_driver.py` builds the public plan. See `attention/FORMAL.md` for the Lean assumptions.
2. **Prover.** `attention/gpu/fixtures.py` stages the classifier and callers. The included `attention/gpu/allocation.patch` uses temporary disk storage for public indexes and processes some setup rows individually to fit one H100. The patch is restricted to specified program fingerprints. Recheck those fingerprints if the program changes. `attention/gpu/prove.sh` applies the patch and builds the prover.
3. **Verifier.** The Rust verifier is unchanged. The Python code in `attention/verify.py`, `direct.py` and `client.py` checks the pinned program, links, caller records and receipts. Keep the application checks when integrating. A successful native proof alone does not establish that the intended model was enrolled.

## How would a caller check which model ran?

Hallmark calls this check [enrollment](https://github.com/OpenLabAIVerification/hallmark/blob/c52aad7c725266fe5c22fff24a48a3fd977cfae6/docs/decisions/0112-flashprove-zkprobe.md#question-and-acceptance). The caller first establishes trusted identifiers for the intended model and classifier. When it later sends a request with a fresh random challenge, it can insist that the proof match those identifiers. This experiment fixes the classifier statement, but the prover supplies the identifiers for the model weights, safeguard and root. The replay checks consistency with them. It cannot authenticate the checkpoint by itself.

HZ21 binds the threshold into its request and exposes an exact score for a caller-side comparison. This program exposes the decision and a split flag. It also uses eight slots per proof. Native single-request proofs, macOS replay and the full HZ21 acceptance tests remain open.

The CPU guide budgets roughly an hour, 16 physical cores, 96 GiB RAM and 100 GB free disk for a **full plan rebuild**. We have not measured a threshold-only rebuild. Those resources are unnecessary for checking the saved proofs.



