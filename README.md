# Kim HanGyeol

**AI infrastructure engineer and researcher.** I work on GPU scheduling and LLM serving: how GPUs are shared, partitioned and allocated, and what that costs the workloads running on them.

**Focus:** Kubernetes GPU scheduling · MIG and GPU sharing · GPU defragmentation · KV cache offloading · MoE serving

[Google Scholar](https://scholar.google.com/citations?user=6B9n5Q0AAAAJ)

## Publications

- **Two-Stage Expert Offloading for Domain-Aware MoE Inference**<br>
  **Hangyeol Kim**, Honguk Woo, Younghwan Kim. *IEEE Access*, vol. 14, pp. 33610–33624, 2026. [doi:10.1109/ACCESS.2026.3665697](https://doi.org/10.1109/ACCESS.2026.3665697)
- **Embedded Core-Based Machine Learning Design for Baseboard Management Controller**<br>
  **Hangyeol Kim**, Jaehoon An, Younghwan Kim. *Advances in Computer Science and Ubiquitous Computing (CUTECSA 2023)*, Springer LNEE, pp. 383–388, 2024. [doi:10.1007/978-981-97-2447-5_60](https://doi.org/10.1007/978-981-97-2447-5_60)

## Research and measurements

- **KV cache offloading overhead (vLLM).** On an H200 with Qwen3-8B, storing KV in 16-block chunks instead of single blocks cut the decode throughput loss from 3.9% to 2.1% at 64 concurrent requests. It also roughly tripled p99.9 inter-token latency compared with offloading turned off (median of two runs), which p99 alone did not show. [Results and setup](https://github.com/vllm-project/vllm/issues/77160#issuecomment-8029376271)
- **Proactive GPU defragmentation (KAI Scheduler).** Design proposal for freeing whole GPU nodes before a workload is stuck pending. [Design PR #2917](https://github.com/kai-scheduler/KAI-Scheduler/pull/2917), in review
- **GPU metric double counting (DCGM Exporter).** Reproduced a Pod with two time-slicing slots on one GPU being reported at 1,020 MiB and 66% utilization when it really used 510 MiB and 33%. [Analysis](https://github.com/NVIDIA/dcgm-exporter/issues/725#issuecomment-7983746752)

## Open source

| Project | Contribution | Status |
|---|---|---|
| **Volcano** | [#6632](https://github.com/volcano-sh/volcano/pull/6632): Apply `gpuMemoryFactor` when picking MIG instances (release-1.14 backport). On an RTX PRO 6000, a 30,000 MiB allocation failed on the undersized partition before the fix and [succeeded after it](https://github.com/volcano-sh/volcano/pull/6632#issuecomment-8020137383). | Merged |
| **KAI Scheduler** | [#3106](https://github.com/kai-scheduler/KAI-Scheduler/pull/3106): Fix the node label and selector in the MPS examples | Merged |
| **Kueue** | [#21591](https://github.com/kubernetes-sigs/kueue/pull/21591): Fix flavor assignment for workloads with an empty required node affinity term | In review |
| **NVIDIA Dynamo** | [#21366](https://github.com/ai-dynamo/dynamo/pull/21366): Prevent the planner from adding an extra replica because of batch drain rounding | In review |
| **SGLang** | [#60806](https://github.com/sgl-project/sglang/pull/60806): Count the tokens actually generated in the Truss benchmark, not the requested maximum | In review |
