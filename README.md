# A verified classifier decision over 1,021 user tokens

An independent experiment for [Hallmark](https://github.com/OpenLabAIVerification/hallmark). Can a caller verify that a classifier read every user token in a long prompt while excluding the reply?

The standard FlashProve 2 verifier accepted two proofs covering 13 distinct prompts, including five at the 1,021-token limit. Each proof covers eight requests. The caller gets an allow or block decision at a fixed cutoff. The test host supplied the model identifiers, so replay alone cannot establish which checkpoint ran.

![Prompt limits of Hallmark zkProbe and this experiment](coverage.png)

[**Join the Hallmark discussion**](https://github.com/OpenLabAIVerification/hallmark/discussions/220) · [Integration guide](INTEGRATION.md) · [Evidence and timings](validation/RESULTS.md) · [Score intervals](intervals.md)

## Verify both proofs on CPU

Start with [attention-users-v1-replay-r2.zip](https://github.com/JulianBradshaw/hallmark-fp2-replay/releases/download/v0.1.0-preview.1/attention-users-v1-replay-r2.zip), 53.1 MB. It contains the frozen proof program, classifier, synthetic request records, openings, proofs, verifier source and numerical references. The only downloads during the build are two pinned Rust archives. Replay needs neither a GPU nor model weights.

This build supports **x86-64-v3 Linux**. The replay script explicitly rejects macOS. The Windows check used a separately pinned development binary. The same machine supplied both the proof and the model identifiers. The [integration guide](INTEGRATION.md) explains how a caller could establish the intended model independently.

Use an unprivileged x86-64-v3 Linux account with Python 3.11+, Bash, curl, CA certificates, tar, xz and coreutils. From a directory containing the ZIP, run these commands with fresh output paths. The hash below identifies the archive that passed on both platforms.

~~~sh
set -eu
echo 'a3def5c8c607d084f56240f09a2490148cb9e942e85cb7a1baabc616a6d3b495  attention-users-v1-replay-r2.zip' | sha256sum -c -
mkdir replay
python3 -I -B -m zipfile -e attention-users-v1-replay-r2.zip replay
cd replay
bash build.sh ../attention-verifier
python3 -I -B attention/verify.py all --kit attention --plan plan \
  --inventory e27046bacee1618ae9b727ef1aaee9a38025b1866915f057cd91c78a8eefc298 \
  --verifier ../attention-verifier --evidence evidence --report ../attention-report.json
~~~

The last line should read

~~~text
PASS 16/16 attention words, G=0 and piece clear throughout, 2/2 crossed caller files and 2/2 inconsistent decisions rejected.
~~~

The first batch returns `0 1 1 0 1 1 0 0`. The second returns `0 1 1 1 0 1 0 1`. Zero is allow and one is block for these fixtures. In the verifier output, G is the reply grade. A zero grade means an exact match. Piece is the split flag, which must be clear here. The report's `scores` triples describe reply grading. The classifier decisions are in `words`. Compare your report with [the Linux result](validation/linux.json). Elapsed times will vary.

## Where to look in the extracted ZIP

* **Inspect the statement** in `attention/cpu/extension/attention-users-v1.json`. It fixes the projections, weight table and decision rule. The classifier uses normalized layer-12 activations and integer arithmetic for the weighted sum.
* **Check the reference arithmetic** in `attention/numerical/expected.jsonl`. The supplied margins are CPU reference data. The verifier checks the reported bit against the reference. It does not prove a disclosed margin.
* **Review the assumptions** in `attention/FORMAL.md`. The Lean results are conditional on the FP2 witness and framing assumptions, including one reply token. They do not certify the full CUDA and Rust implementations.
* **Generate new proofs** using `attention/CPU.md` and `attention/GPU.md`. The nested source kit preserves its original preflight notes. The outer archive includes the completed proofs. The compact plan is for replay only. Fresh generation needs the full plan and checkpoint.

## Fixture credit

The fixtures include readable token IDs, seeds, openings and receipts. The short batch uses adapted text from [Orchestra](https://en.wikipedia.org/wiki/Orchestra) by [Wikipedia contributors](https://en.wikipedia.org/w/index.php?title=Orchestra&action=history) in zero-based slots 4–7. The excerpt was trimmed, combined with instructions in two positions and tokenized. Those four adapted prompt texts are shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Generate fresh challenges for a new run.
