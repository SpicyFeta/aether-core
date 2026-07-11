# Aether Core Deliberation Protocol

## Overview

The Deliberation Protocol is the central reasoning process of Aether Core. It enables structured, multi-perspective reasoning with built-in adversarial critique, quality control, and ratification.

The protocol is designed to be substrate-aware and explicitly logs limitations at each stage.

## Core Roles

- **Deliberation Coordinator**: Manages session flow and ensures protocol compliance.
- **Critic / Adversarial Reviewer**: Identifies flaws, tensions, and weaknesses in proposals.
- **Synthesis Agent**: Integrates critiques and produces coherent outputs.
- **Standards Guardian**: Enforces constitutional principles and quality standards.
- **Memory Steward**: Manages memory emissions and distillation.

## Seven-Phase Process

### Phase 1: Proposal
A clear proposal or question is introduced into the session.

### Phase 2: Adversarial Critique
Multiple critics examine the proposal for weaknesses, assumptions, and failure modes.

### Phase 3: Synthesis
The synthesis agent integrates critiques and produces an improved version.

### Phase 4: Quality Oracle Review
The Quality Oracle evaluates the synthesis against constitutional and quality criteria.

### Phase 5: Ratification Gate
The Standards Guardian performs a constitutional check. Outputs may be ratified, returned for revision, or vetoed.

### Phase 6: Consensus Artifact Production
A final ratified output is produced with full provenance.

### Phase 7: Trace & Distillation
Session traces are recorded. Key insights may be distilled into memory for future use.

## Substrate Limitations

The current implementation operates primarily in simulation-first mode. All phases explicitly log relevant limitations (context length, lack of native concurrency, file-based memory, etc.).

---

*Version 0.9.1 (Ratified)*