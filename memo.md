# Memo

**To:** Quality head, Tantuvi Textiles
**From:** Shubhpreet Singh Verma
**Subject:** Fix the labels before you buy a bigger model

**I checked the training labels, and they are the problem.** Of 441 usable patches, I found 93 (21%) with a wrong final label.

**What I found**

- **Typing:** 79 of the 93 are in batches 7 and 8. A's paper sheets were typed in one row out of place, so most labels landed on the wrong picture. A's own judgement was fine.
- **Faint stains:** C called half of the faintest stains `ok`, but none of the darkest. The guide has no picture of a faint stain.
- **Bad pictures:** 3 frames were black, and 6 training pictures were also in the test set. I removed all nine.

**What it cost**

With the old labels, the model scored 0.868 (macro-F1, where 1 is perfect). With my cleaned labels, the same model scored 0.929. It now finds 74% of stains, up from 58%. The test has only 120 pictures, so I treat these as good estimates.

**Three changes I recommend from Monday**

1. **Stop typing labels from paper by position.** Use the tablet. If it fails, write the picture number beside every label, and check the first, middle and last picture before saving.
2. **Hang the new one-page guide at the frame.** It shows a clear and a difficult example of each label. Go through ten faint stains with C.
3. **Check agreement after every batch.** If two inspectors agree on fewer than 70% of pictures, stop and look before using the labels. Add a "no picture" button for black frames.

I would not buy a bigger model yet. Most of the remaining mistakes are faint stains, so clearer labels and better pictures of those come first.
