# Evaluation protocol (proposed)

Prediction unit: student-module-presentation enrollment, restricted to students active at day 60. Predict subsequent final outcome. Exclude future activity, final grades and withdrawal dates from predictors. Group by student for train/validation/test; evaluate a separate later-cohort holdout if feasible. Tune only on training folds. Report class support, macro F1, balanced accuracy, accuracy, ROC-AUC and uncertainty. Audit performance across demographic groups; predictions must not be used for punitive decisions.

For academic QA, freeze a held-out question set with expert reference answers and source passages. Compare LLM-only, RAG, multi-agent and verified multi-agent under the same model and resource budget. Report correctness, unsupported claims, retrieval recall, abstention coverage and latency. Record model versions, seeds, dataset versions and failures. Targets are aspirational, not measured results.
