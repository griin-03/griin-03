# Selected AI Engineering Labs

Coursework completed during the ongoing **VinUni & Vingroup Applied AI training program, Cohort 5**. These are learning exercises built on course-provided starters, alongside the independent products and Carevia team work on my [profile](../README.md).

This index was reviewed on **7 December 2026**. It links to original submissions and committed reports; publication of this index does not represent a fresh execution of every experiment. Individual work and team contributions are distinguished below. Original repositories retain their submission names, history, protected files and attribution.

## Guardrails and red-team evaluation — Day 11

**Individual coursework.** Focus: input/output safeguards, recognized attacks, safe-input handling, rate limiting and red-team evaluation using the course framework and fixtures.

- [Source and original instructions](https://github.com/griin-03/K5-L3B-DAY11-LeThanhTung-2A202603819-Guardrails-HITL-Responsible-AI)
- [Generated report](https://github.com/griin-03/K5-L3B-DAY11-LeThanhTung-2A202603819-Guardrails-HITL-Responsible-AI/blob/main/outputs/lab_report.md) · [Machine-readable evidence](https://github.com/griin-03/K5-L3B-DAY11-LeThanhTung-2A202603819-Guardrails-HITL-Responsible-AI/blob/main/outputs/grade_report.json)

The committed report records safe inputs blocked **0/6**, attacks blocked **8/8**, and guarded red-team leaks **0/5**, with **10 public tests passing** in that recorded run. This supports discussion of the evaluation protocol and specific cases. The small set does not establish a general attack-detection or privacy guarantee; some rubric items explicitly require human review.

## Reproducible agent evaluation — Day 20

**Individual coursework.** Focus: audit of benchmark trajectories, replayed end-state checking, separation of harness/simulator/model effects, repeated-trial reliability, confidence intervals, cost accounting and frozen manifests.

- [Source and original instructions](https://github.com/griin-03/K5-L3B-Track3-Day20-LeThanhTung-2A202603819-AdvancedAgentEvaluationAndBenchmarking)
- [Individual report](https://github.com/griin-03/K5-L3B-Track3-Day20-LeThanhTung-2A202603819-AdvancedAgentEvaluationAndBenchmarking/blob/main/report_individual.md)
- [Audit notes](https://github.com/griin-03/K5-L3B-Track3-Day20-LeThanhTung-2A202603819-AdvancedAgentEvaluationAndBenchmarking/blob/main/reports/manual_audit_notes.md)

The course environment is explicitly **offline**, using `tau2_bench_lite` and course-supplied harness/model/simulator profiles. Its configuration comparisons and cost/latency records demonstrate evaluation mechanics. They are not official full tau2-bench results, real-provider billing measurements, or evidence that I improved a trained model from 43% to 90%.

## Knowledge-base and retrieval comparison — Day 17

**Individual coursework.** Focus: completing the lab implementation, running the retrieval experiments and analyzing closed-book, flat RAG, agentic retrieval, compiled wiki, graph and hybrid approaches.

- [Source and original instructions](https://github.com/griin-03/K5-L3-Track3-DAY17-LeThanhTung-2A202603819-AgentKnowledgeBase)
- [Individual report](https://github.com/griin-03/K5-L3-Track3-DAY17-LeThanhTung-2A202603819-AgentKnowledgeBase/blob/main/REPORT.md)

The report records a **25-question** comparison. Flat and agentic approaches both received a 94% aggregate score, while the recorded query latency was approximately 7.01 seconds for flat versus 18.94 seconds for agentic retrieval. The useful result is a measured architecture trade-off under that protocol. A small, single-run experiment does not establish universal retrieval superiority. Reported zero-dollar API cost reflects free-tier configuration, not a general serving-cost estimate.

## Deployment, benchmarking and observability — Day 14

**Individual coursework using the course starter.** Focus: student SLO definitions, recorded load/scaling experiments, tail-latency analysis, alert behavior and trace-based bottleneck diagnosis with Prometheus, Grafana and Jaeger.

- [Source and original instructions](https://github.com/griin-03/K5-L3B-DAY14-LeThanhTung-2A202603819-Deployment-Benchmark-Observability)
- [Benchmark report](https://github.com/griin-03/K5-L3B-DAY14-LeThanhTung-2A202603819-Deployment-Benchmark-Observability/blob/main/BENCHMARK_REPORT.md)

The service workload uses a **mock LLM** with configurable latency and upstream-error behavior. The report's throughput, p95/p99, estimated token-cost and quality figures belong to that controlled workload. Its 100% quality result is limited to the mock knowledge base and test set; it does not demonstrate elimination of hallucinations in a real LLM.

## Verifier-guided synthetic dataset — Day 19

**Team coursework, Aliba6.** My documented contribution covers generation, grading/filtering, dataset artifacts, rejection statistics and the README. The environment and verifier are attributed to my teammate in the original team record.

- [Team source and original instructions](https://github.com/justcoffeee/K5-L3B-Track3-DAY19-Aliba6-SyntheticDatasetLab)
- [Contribution record](https://github.com/justcoffeee/K5-L3B-Track3-DAY19-Aliba6-SyntheticDatasetLab/blob/main/TEAM.md) · [Dataset statistics](https://github.com/justcoffeee/K5-L3B-Track3-DAY19-Aliba6-SyntheticDatasetLab/blob/main/results/stats.md)

The recorded pipeline sampled **240 generations**, retained **82 examples** after the current verifier and deduplication, and assembled **53 DPO pairs**. These are dataset-construction artifacts, not a model-training result. The report documents limitations, including a single schema, template-bound questions, verifier permissiveness around rounding, and a known weakness when verification seeds are predictable. The retained set requires stricter curation before use as training-quality ground truth.

## Reproduction and attribution

Use each original repository's README and pinned dependencies for its execution instructions. Offline exercises and live-provider experiments have different setup requirements. Reproduction should preserve the original benchmark/checker contracts and report the actual dataset, execution mode and measured scope.

Course-provided framework code, fixtures and documentation remain attributed to their original authors. The Day 19 team contribution is explicitly scoped above. This index does not copy course datasets, secrets or a teammate's source into a new repository.
