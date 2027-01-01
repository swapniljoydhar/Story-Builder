# Repository implementation review: second-pass corrections and additional findings

Reviewed: 12 November 2026. This addendum corrects and extends `repository-implementation-review-2026-11.md`. Where the two documents conflict, this addendum governs the specific items below. It remains a static code review, not execution, penetration testing, or reproduction of reported results.

## 1. Corrections to the previous review

### StoryScope paper version

The earlier implementation review identified the paper as arXiv version 5. The current arXiv record identifies **version 6, revised 10 August 2026**. Use version 6 for the paper-level findings and cite the version explicitly when reproducing a claim. The reviewed repository tree remains the separately recorded `main` snapshot `b82d93534ab25dbf20dfe902c21e77d0b0602ca1`; do not assume the paper version and code snapshot are identical artifacts.

Source: https://arxiv.org/abs/2604.03136

### StoryScope SHAP bootstrap implementation

The previous review described the repository as using bootstrapped SHAP analysis. That describes the intended method, but the inspected implementation has a material resampling defect in `storyscope/6_classification/shap_analysis.py`, function `run_bootstrap_shap()`:

```python
boot_groups = rng.choice(unique_groups, size=len(unique_groups), replace=True)
boot_mask = np.isin(groups, boot_groups)
X_boot, y_boot = X[boot_mask], y[boot_mask]
```

Sampling is with replacement, but `np.isin` converts the sampled group list into a membership mask. It removes multiplicity: if a group is sampled twice, its rows still appear once; groups not selected are omitted. The resulting dataset is therefore not a conventional cluster bootstrap sample. Consequently, the reported bootstrap variation and feature-ranking stability should not be interpreted as ordinary with-replacement group-bootstrap estimates without checking a corrected implementation. This is an implementation observation from source inspection, not a claim that the paper's reported headline classifier result is invalid.

A corrected cluster bootstrap would sample group IDs with replacement and concatenate the row indices for each sampled group in draw order, preserving duplicate draws. Any corrected analysis should also record the random seed, group count, duplicate counts and evaluation split.

## 2. Additional implementation and security findings

### Human Detectors: command-line credential exposure

`detect.py` and `evade.py` accept `--api_key` as a command-line argument, and pass it into `models.py`. Depending on the operating system, shell configuration and process-inspection permissions, command-line secrets can be retained in shell history or exposed in process listings. Prefer a protected secret store or environment-based credential injection for a separately authorized research execution. Do not paste a real key into a command that may be logged, and never include a key in a manuscript, prompt, issue, or test fixture.

The `--key_file` option also reads a local file as a plaintext secret. Its protection depends on file permissions, backups, sync software and the host account. The repository does not provide a dedicated secret-management layer.

`detect.py` writes the original input DataFrame together with its classification and explanation to CSV. That means the output can retain the full submitted text. Treat result files as potentially sensitive manuscript copies, with an explicit retention and storage decision.

### StoryScope: concurrent anonymization and randomization

The earlier review correctly noted that `compare_sources.py` uses Python's built-in `hash(title)` to seed anonymization. Python hash randomization means this mapping is not stable across fresh processes unless `PYTHONHASHSEED` is fixed. There is a second issue: `build_comparison_input()` calls the module-global `random.seed()` and `random.shuffle()` while comparison tasks are executed through a `ThreadPoolExecutor`. Concurrent workers can mutate the shared random generator state. Therefore, mapping reproducibility can be unreliable both across processes and under concurrent execution. A local `random.Random` instance seeded from a stable digest of the title would avoid shared-state mutation; a saved `label_map` remains necessary for auditing completed comparisons.

### StoryScope: evaluation and grouping caveat

`train_classifier.py` creates `GroupKFold(n_splits=5)` but obtains only the first split with `next(gkf.split(...))`. The inspected script therefore does not calculate a five-fold aggregate score. It also builds groups from `story_title` rather than the explicit `prompt_id`. If titles are unique prompt identifiers, this may behave as intended; title collisions or changed titles could misgroup related samples. The repository's benchmark score should not be described as independently reproduced by this static review.

### StoryScope: remote code and external processing

The `trust_remote_code=True` finding remains material. The embedding-clustering script allows repository-provided code to be loaded when fetching the tokenizer/model. Do not execute that path as part of Story Builder. The configured LLM providers also transmit story or analysis text to the selected external provider. These are research-pipeline behaviors, not Story Builder integrations.

## 3. Safe integration decision

The existing Story Builder integration remains limited to:

1. A reader-rationale structure grounded in exact text, a craft mechanism, reader effect, counter-reading, confidence and scope.
2. Proportionate global, local and cross-chapter narrative coverage, reusing existing canon, timeline, character-knowledge and open-thread registers.

Do not add or run either repository's code, model weights, classifiers, feature matrices, annotation dataset, provider clients, humanizer prompts, evasion scripts or external APIs. Do not interpret the StoryScope metric as a manuscript-quality score, an authorship probability or evidence about a specific writer. Do not use the Human Detectors guide as a grammar, punctuation, vocabulary or style checklist.

## 4. Scope and verification limits

This addendum is based on static inspection of the following source paths and repository trees:

- Human Detectors: `detect.py`, `evade.py`, `models.py`, `helpers.py`, `requirements.txt`, `prompts/detection_guide.txt`, detector and humanizer prompt files, and README.
- StoryScope: `compare_sources.py`, `train_classifier.py`, `shap_analysis.py`, `cluster_features.py`, provider implementations, `apply_features.py`, feature encoder, data README, README and requirements.

No code was executed; no dependency, model or dataset was installed or downloaded; no credentials were used; no external provider received manuscript text. Large model-weight files and the full annotation dataset were not inspected. Repository code and model artifacts can change after the recorded tree snapshots, so a future review must pin and inspect the then-current commit.
