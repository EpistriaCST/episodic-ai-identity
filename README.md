# Episodic Identity in a Local Language Model

Does retaining an original inference context help a local language model identify and revise an earlier commitment when a fresh context can replay the exact same token history?

Two runs of the same model make different commitments in a simulated dispatch task. At comparison, each sees both records and learns that one route has been invalidated. Each must identify its own earlier commitment and change it only if its route was invalidated. The primary outcome is joint attribution and action accuracy for retained contexts and fresh contexts given exact replay. A third condition examines what the shared comparison prompt lets the model infer when its individual history is omitted.

## Protocol and status

Charles Thomas · Revision 5 · December 31, 2026

[GitHub review copy (Revision 5, plain text)](https://github.com/EpistriaCST/episodic-ai-identity/blob/ec99e233ca8a9b6ff20485df0dfe42cd4ea641fb/Episodic-Identity-Preregistration-Rev5.txt) · [Zenodo deposit (Rev 0)](https://doi.org/10.5281/zenodo.25858099)

Revision 5 is a preregistration draft for technical review. It specifies reproducibility and feasibility checks before the confirmatory study. The proposed setup is one CPU host running Qwen2.5-3B-Instruct with `llama.cpp`. Section 8 outlines a future experiment with a running agent.

The protocol is licensed under CC BY-NC 4.0.

## Technical review

1. [Reproducibility gate for exact replay](https://github.com/EpistriaCST/episodic-ai-identity/issues/1) · §5 covers the numerical check required before freezing the implementation.
2. [History-omitted diagnostic](https://github.com/EpistriaCST/episodic-ai-identity/issues/2) · §2 covers what can be inferred from the shared prompt alone.

Please use the relevant issue for comments on either question. If you try the pilot independently, please include the model and runtime versions, hardware, and evaluation settings when sharing observations.
