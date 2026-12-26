# GlucoGuard · From training to inference

[Source and trained model](https://github.com/22muppasa/GlucoGuard-ML) · [Explore the threshold](https://22muppasa.github.io/smportfolio/#glucoguard) · [Test results](https://github.com/22muppasa/GlucoGuard-ML/blob/main/original-results.json)

I built a diabetes classification prototype with a React form and a FastAPI backend. The public API now serves a neural network trained from the original **100,000-row CSV**. The [matching Hugging Face file](https://huggingface.co/datasets/GB2024/diabetes/blob/main/diabetes_prediction_dataset.csv) has the same SHA-256 digest. Its patient provenance is unverified.

## The decision that mattered most

The private prototype duplicated minority examples before cross-validation. Copies could appear on both sides of a fold. In the revised pipeline, I collapsed identical inputs, excluded conflicting labels, removed oversampling and fitted preprocessing separately inside each training fold.

With 95,964 distinct labeled inputs left, I reserved 19,193 for validation and 19,193 for the final test. I compared logistic regression with neural networks on the remaining 57,578. The selected model uses one hidden layer of 32 units.

## Reading the result

At a threshold of 0.42, the model correctly identified 1,154 of the 1,678 positives in the test set. It missed 524 and incorrectly flagged 71 negatives. That works out to **94.2% precision and 68.8% recall**. The [interactive chart](https://22muppasa.github.io/smportfolio/#glucoguard) shows how the tradeoff changes on the separate validation set.

The service loads feature order, scaler parameters, weights and biases from JSON. I checked the exported implementation against scikit-learn on every held-out row. This is retrospective classification with no clinical validation.

## A second dataset with documented provenance

The repository also includes [UCI’s hospital questionnaire CSV](https://github.com/22muppasa/GlucoGuard-ML/tree/main/data) under CC BY 4.0. It uses different features and has its own training run. Its results are separate from the API model.
