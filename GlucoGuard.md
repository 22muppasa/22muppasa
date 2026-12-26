# GlucoGuard · From training to inference

[Try the threshold illustration](https://22muppasa.github.io/smportfolio/#glucoguard) · [Return to my profile](https://github.com/22muppasa)

GlucoGuard is an educational diabetes classification prototype. I built a React interface, a FastAPI prediction endpoint and a scikit-learn training pipeline. The public illustration uses a made-up score and accepts no personal information. The [public backend](https://github.com/22muppasa/GlucoGuard-ML) retrains on synthetic fixtures at startup. The original dataset, serialized artifacts and development history remain private.

## What crosses the API boundary?

| Stage | Decision | Why it matters |
| --- | --- | --- |
| Request | Validate incoming fields with Pydantic. | A malformed request should fail before inference. |
| Features | Encode categories, align columns to the saved training order and apply the fitted scaler. | A numeric vector can have the right length and still put values in the wrong columns. |
| Inference | Evaluate a multilayer perceptron and compare its positive-class score to a saved threshold. | A label depends on both the model and the decision rule. |
| Response | Return the score and binary prediction separately. | The interface can distinguish a continuous output from a discrete label. |

For example, the same synthetic score of **0.62** yields class 1 at a threshold of 0.50 and class 0 at 0.70. Raising the threshold can miss positives. A score alone does not establish a calibrated probability.

## Original evaluation and public revision

The script uses a stratified 60/20/20 split. Scaling is fitted on training rows, but category expansion happens before splitting and minority examples are duplicated before the cross-validation search. Copies can land on both sides of a validation fold.

The public edition splits raw examples first and fits encoding and scaling inside each training fold. It skips upsampling entirely. I would compare with a simple baseline, select a threshold on validation data while tracking both precision and recall, and evaluate once on the untouched test set. Dataset provenance and redistribution rights also need verification.

This prototype has no validated clinical use. It should not guide medical decisions.
