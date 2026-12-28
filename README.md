# Kim HanGyeol

**AI infrastructure engineer and researcher.** I work on GPU scheduling and LLM serving: how GPUs are shared, partitioned and allocated, and what that costs the workloads running on them.

**Focus:** Kubernetes GPU scheduling · MIG and GPU sharing · GPU defragmentation · KV cache offloading · MoE serving

## Open source

### Merged

| Project | Contribution |
|---|---|
| **Volcano** | [#6632](https://github.com/volcano-sh/volcano/pull/6632): Apply `gpuMemoryFactor` when picking MIG instances, so a scaled request no longer lands on a partition that is too small (release-1.14 backport) |
| **KAI Scheduler** | [#3106](https://github.com/kai-scheduler/KAI-Scheduler/pull/3106): Fix the node label and selector in the MPS examples |

### In review

| Project | Contribution |
|---|---|
| **Kueue** | [#21591](https://github.com/kubernetes-sigs/kueue/pull/21591): Fix flavor assignment for workloads with an empty required node affinity term |
| **NVIDIA Dynamo** | [#21366](https://github.com/ai-dynamo/dynamo/pull/21366): Prevent the planner from adding an extra replica because of batch drain rounding |
| **SGLang** | [#60806](https://github.com/sgl-project/sglang/pull/60806): Count the tokens actually generated in the Truss benchmark, not the requested maximum |
| **vLLM** | [#76723](https://github.com/vllm-project/vllm/pull/76723): Fix Bash line continuations in the expert parallel deployment examples |

## Research and measurements

- **Proactive GPU defragmentation, KAI Scheduler.** Design proposal for freeing whole GPU nodes before a workload is stuck pending. [Design PR #2917](https://github.com/kai-scheduler/KAI-Scheduler/pull/2917) (in review)
- **KV cache offloading overhead, vLLM.** Measured on an H200 how store chunk size trades decode throughput against tail latency. Larger chunks recover some throughput but make rare long gaps between tokens much longer. [Results](https://github.com/vllm-project/vllm/issues/77160#issuecomment-8029376271)
- **GPU metric double counting, DCGM Exporter.** Reproduced a case where a Pod holding two time-slicing slots on one GPU reports twice its real utilization and memory. [Analysis](https://github.com/NVIDIA/dcgm-exporter/issues/725#issuecomment-7983746752)

## Publication

- **Two-Stage Expert Offloading for Domain-Aware MoE Inference.** Hangyeol Kim, Honguk Woo, Younghwan Kim. IEEE Access, 2026. [doi:10.1109/ACCESS.2026.3665697](https://doi.org/10.1109/ACCESS.2026.3665697)
