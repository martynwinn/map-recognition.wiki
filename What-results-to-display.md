## Global quantities

Such as overall accuracy. Want to know how these vary with hyper-parameters and dataset.

The code should also give the FPR, FNR, TPR, TNR. In the repository version, these are only identified for the first 100 test images. I need to upload a version that does it for all images.

## Per-image quantities

For each image, we get the probability that it belongs to each class ("prediction" in the code). FPR etc are calculated based on these, but there is no distinction (I think) between a probability of 0.55 and 0.95.

## Relating back to the original 3D map

I have some code that does this. Must check it in ... Where in the structure are the good predictions, and where the bad?

