# Agreement report

In this report I show how often the three inspectors agree, and I explain each problem I found. All numbers come from my notebook, `label_quality_audit.ipynb`.

Kappa is agreement after removing what luck alone would give: 1 is perfect, 0 is guessing.

## Kappa for each pair

| Pair | Pictures | Same label | Kappa | Kappa after the fix (R1) |
| --- | ---: | ---: | ---: | ---: |
| A-B | 300 | 85.0% | 0.798 | not affected |
| A-C | 299 | 64.9% | **0.538** | **0.850** |
| B-C | 150 | 80.7% | 0.744 | not affected |

I left `patch_0400` out of A-C because A's label is empty.

## Kappa for each batch

| Batch | A-B | A-C | B-C | On paper |
| --- | ---: | ---: | ---: | --- |
| 1 | 0.728 | | | |
| 2 | 0.888 | | | |
| 3 | 0.850 | | | B |
| 4 | 0.767 | 0.788 | 0.791 | |
| 5 | 0.754 | 0.804 | 0.628 | |
| 6 | 0.794 | 0.895 | 0.792 | |
| 7 | | **-0.032** | | A |
| 8 | | **-0.118** | | A |
| 9 | | 0.870 | | |

All inspectors agree on 308 of 449 pictures (**68.6%**) and disagree on 141 (**31.4%**). After my fix, they agree on 84.4%.

## Problem 1: labels moved by one row (process)

- **Affects:** A's labels in batches 7 and 8. It explains most of the 79 wrong house-rule labels there.
- **Evidence:** I moved A's labels down one row, and the match with C rose from 24% to 92% (batch 7) and from 12% to 88% (batch 8). I also tried 10,000 random orders, and the best match was 25 of 49, against 45 and 43 for the real move. No other move works, and batches 4, 5, 6 and 9 match best with no move.
- **Likely cause:** I think the typist skipped the first line of the sheet. In batch 8 this left the last cell empty, which is the one blank in the file.
- **Not the cause:** paper alone. I checked batch 3, where B used paper and still agreed with A on 90%.
- **Why the house rule failed:** only A and C labelled these batches, so every disagreement was a tie, and A wins ties.
- **My fix (rule R1):** I moved A's labels down one row in both batches. A's label for `patch_0301` and `patch_0351` was never typed, so I used C's label there.

## Problem 2: C calls faint stains ok (people)

- **Affects:** stains in the batches C labelled (4 to 9).
- **Evidence:** against my final labels, C called 13 of 56 stains `ok`, against 2 of 89 for A and 3 of 60 for B. It depends on darkness: 11 of 22 faint, 2 of 19 medium, 0 of 15 dark.
- **Likely cause:** C joined in October 2026 and, I think, has a stricter idea of what counts as a stain. The old guide says any visible stain counts, but has no picture of a faint one.
- **Examples:** `patch_0206`, `patch_0240`, `patch_0288`.
- **Even votes fail here:** in `patch_0162`, `patch_0235` and `patch_0277`, two of three inspectors said `ok` and the stain lost.

## Problem 3: single slips (people)

- **B** is wrong on 11.0% of pictures, against 4.1% for A and 8.4% for C. 13 of B's 32 mistakes call clean cloth a defect, for example `patch_0180` and `patch_0188`, both called `hole`.
- **A** swapped `slub` and `broken_end` 6 times, for example `patch_0006` and `patch_0128`. One is bright and horizontal, the other dark and vertical, so I think it was a wrong tap or a mixed-up word, not a hard picture.

I compared each inspector with my final labels, after R1. I use these rates to describe the pattern, not to judge anyone's performance.

## Problem 4: pictures that should not be there (not a label problem)

I removed these 9 pictures from training.

- **3 black frames:** `patch_0016`, `patch_0102`, `patch_0158`. Mean brightness is about 4 of 255. Everyone called them `ok`, because there is no label for "no picture".
- **6 copies of gold pictures:** `patch_0049`, `patch_0145`, `patch_0146`, `patch_0261`, `patch_0285`, `patch_0446`. Their pixels are identical, although the file names differ. Training on them would leak the test.
