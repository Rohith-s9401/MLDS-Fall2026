
Precision, recall, and F1 use **macro averaging**, giving each class equal
weight. AUC is **macro one-vs-rest ROC AUC**, calculated from the seven
softmax probabilities.

**ResNet101** is selected using validation macro-F1, with validation
accuracy as the tie-breaker. Its test precision is
**0.9395**, recall
**0.9391**, AUC
**0.9953**, and F1
**0.9393**.

**ResNet101** has the highest observed test macro-F1, exceeding
**ResNet50** by **0.0012**
(0.12 percentage points).
This test ranking does not change the validation-based model selection.
The observed scores alone do not establish statistically significant
superiority.

All final metrics use deterministic image processing and inference mode.
Training uses cached features from one augmented view per fitting image;
those features are reused across epochs.
