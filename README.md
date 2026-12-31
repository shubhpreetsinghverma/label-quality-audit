# Task 3: Label Quality Audit and Clean-Up

**Shubhpreet Singh Verma** · Torodo, AI & Machine Learning

Tantuvi Textiles (a fictional weaving mill) trained a model to spot cloth defects, and it disappointed. Before buying a bigger model, the quality head asked: **are the labels the problem?** I checked all 450 training patches to find out.

**Yes.** I removed 9 unusable patches, and 93 of the other 441 labels (21%) were wrong. 79 of those 93 sit in two batches that were typed in from paper one row out of place.

## My result on the gold set

I used the same model and settings each time (logistic regression on the 19 given features). I scored each label set once, after I had made all my decisions.

| Label set | Patches | Macro-F1 | ok | hole | stain | broken_end | slub |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| (a) House rule | 441 | 0.868 | 1.000 | 1.000 | 0.579 | 0.800 | 0.778 |
| (b) Only where everyone agreed | 300 | 0.925 | 1.000 | 1.000 | 0.632 | 0.900 | 1.000 |
| **(c) My cleaned labels** | 441 | **0.929** | 0.977 | 1.000 | 0.737 | 0.900 | 0.944 |

The class columns show recall. My cleaned labels (c) beat the house rule (a) by 0.061, with a 95% bootstrap range of +0.015 to +0.115. (c) and (b) are too close to separate with 120 pictures (-0.030 to +0.038).

## What I found

| Problem | Kind | Evidence |
| --- | --- | --- |
| A's labels in batches 7 and 8 sit one row too high | Process | A-C kappa is -0.03 and -0.12, and becomes 0.89 and 0.84 after moving them down one row |
| C calls faint stains `ok` | People | 11 of the 22 faintest stains missed, 0 of the 15 darkest |
| 3 black frames, all labelled `ok` | Camera | Mean brightness 4 of 255 |
| 6 training patches are also in the gold set | Data | Identical pixels |

## Files

| File | What it is |
| --- | --- |
| `label_quality_audit.ipynb` | Everything, with outputs. Part 1 has the six certificate steps, Part 2 the full audit |
| `agreement_report.md` | Kappa per pair and per batch, and each problem explained |
| `label_audit.csv` | All 160 patches that I reviewed or removed, each with an action and a reason |
| `clean_labels.csv` | My final label for the 441 patches I kept |
| `flagged_contact_sheet.png` | The 60 most doubtful patches |
| `memo.md` | My one-page memo to the quality head |
| `labelling_guide.md` | My new one-page guide with pictures, and its test: a second person matched 20 of 20 patches |
| `guide_test.csv` | The 20 answers from that test |
| `gold_results.csv`, `gold_confusion.png` | The gold scores and the confusion tables |
| `data/` | The kit from Torodo, unchanged |

## Run it

```
pip install numpy pandas scikit-learn matplotlib pillow jupyter
jupyter notebook label_quality_audit.ipynb
```

All data is synthetic. I worked with Claude, an AI assistant, on the code and the patch review. The ten labels in Step 5 are my own; Claude helped me word the reasons.
