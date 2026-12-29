# When the caller needs more than a decision

[Back to the main experiment](Discussion.md) · [Score interval replay ZIP](https://github.com/JulianBradshaw/hallmark-fp2-replay/releases/download/v0.1.0-preview.1/hm16-replay-rc3.zip)

The main experiment tells the caller whether a score reached the cutoff. Could a proof also tell them how far the score was from that cutoff? I tested a workaround in a separate experiment called **HM16**. It uses one bit for the decision and 15 bits for a range of possible margins. FP2's split flag (Piece) is separate.

On one 1,021-token request the proof puts the margin in **[55,296, 55,552)**. A caller knows it cleared 55,000. The receipt alone can't say whether it cleared 55,500. Recomputing the margin on CPU from the checkpoint gave 55,546.78. That calculation checks the workaround on a known example. A caller doesn't need the checkpoint to verify the interval.

![All 13 recomputed margins fell inside their corresponding verified intervals.](margins.png)

I changed the reported interval while preserving the decision. The verifier rejected that change in both batches. [The reference margins](margins.csv) cover all 13 distinct requests.

This earlier experiment uses equal weights on the final 64 positions of the exchange, including the reply. It has a different classifier and score scale. **The new all-user proof returns a decision, with no score interval.** No run yet combines the two features.

## Replay HM16 separately

Use a fresh directory with the same [Linux prerequisites](README.md). This replay also rejects macOS. Both archives include the same upstream verifier build. If you have already built it, supply its absolute path in the final command instead of rebuilding.

~~~sh
set -eu
echo '44ee01c6fac9b591f68248061a1f41695b6eb10ff2b7ba4e98a7ff51178da497  hm16-replay-rc3.zip' | sha256sum -c -
python3 -I -B -m zipfile -e hm16-replay-rc3.zip .
cd hm16-replay
bash build.sh ../hm16-verifier
python3 -I -S -B verify.py all --kit hm16 --plan plan --verifier ../hm16-verifier --evidence evidence --report ../hm16-result.json
~~~

The score interval replay on Linux took 3.92 seconds after building. The archive contains the numerical reproduction code. Regenerating the margins from scratch requires the model weights.
