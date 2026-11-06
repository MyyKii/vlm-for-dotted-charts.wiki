### 2026-11-06 — Week 3

**Participants:** Mohsin, Tommy, Markus  
**Note-taker:** Markus  
**Next meeting:** 2026-11-10, 18:00 (Week 4)

#### Progress and Key Findings

| Issue / Reference | Key finding / outcome | Relevance to our research |
| --- | --- | --- |
| Creating the Repo + `chore/project-setup` | Prepared the initial repository structure, dependencies, technical blueprint, and project documentation. Source code (`src/`) is separated from datasets and generated artifacts (`data/`). Team review and integration were still pending. | Establishes a shared foundation for implementing and evaluating the research pipeline. |

#### Discussion and Decisions

The meeting focused on identifying the main research questions and defining the next investigation priorities. **No final methodological choices were documented yet.**

| Topic | Conclusion / current direction | Reasoning |
| --- | --- | --- |
| Dataset selection | Investigate suitable synthetic and real-world event logs before selecting an initial dataset. | Dataset characteristics and potential data leakage must be understood before defining the training and evaluation setup. |
| Patterns and VLM training | Investigate candidate visual patterns, annotation strategies, and alternative VLM training approaches. | The appropriate representation and supervision strategy remain unclear and require further literature research. |
| Computing resources | Clarify available GPU resources and contact the supervisor regarding access. | Available compute will influence feasible model sizes and fine-tuning experiments. |

#### Open Questions and Challenges

| Question / challenge | Current understanding |
| --- | --- |
| **Datasets and splitting** | Which synthetic or real event logs are suitable? How can related chart variants be kept within the same train, validation, or test split? |
| **Patterns and labeling** | Which patterns should we investigate first? Should we use synthetic injection, manual labeling, or a hybrid approach? How can bounding boxes and ambiguous or negative examples be validated? |
| **Training data and methodology** | Should we train on full charts, crops, or multiple views? Could metadata, raw event logs, plotting code, or explanation traces improve performance? How can we prevent ground-truth leakage? What alternatives does the literature suggest? |
| **Model training and compute** | Which GPUs or clusters are available? What would be a feasible initial zero-shot and QLoRA experiment, potentially using Qwen2.5-VL-3B? |
| **Evaluation and first milestone** | Which baselines and metrics should be used? How can we evaluate localization ambiguity and generalization to real logs? What should the first end-to-end demonstration achieve? |

#### Next Research Direction

Until Week 4, the focus is on **establishing a well-founded starting point for dataset selection and VLM training**, rather than committing prematurely to a specific implementation.

The main investigations are:

- **[Dataset Research](https://github.com/MyyKii/vlm-for-dotted-charts/issues/1#issue-6243897318):** Compare candidate event logs and recommend an initial dataset and split strategy.
- **[VLM Training & Pattern Research](https://github.com/MyyKii/vlm-for-dotted-charts/issues/2#issue-6243978888):** Investigate visual patterns, annotation methods, training-data representations, and relevant literature.
- **GPU availability:** Clarify available computing resources and contact the supervisor. Ownership of this follow-up still needs confirmation.

Detailed findings, references, discussions, and task progress are maintained in the corresponding GitHub Issues and will be reviewed at the next meeting.