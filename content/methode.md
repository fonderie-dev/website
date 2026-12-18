---
title: "Méthode"
description: "How Fonderie works: open weights, run records, artefacts, safe loading and licensing."
lede: "The rules every atelier follows. They are written before the code, so the code can be held to them."
---

## Open weights, local first

Model selection is restricted to weights and licences that permit inspection,
modification and local use. Training and evaluation are performed on hardware
under our control. Hosted model APIs are used only if explicitly required by
the task definition.

## The run record

Each training, editing or evaluation run is documented alongside its outputs.
Only results traceable to the corresponding run record are reported.

| Field | Content |
|---|---|
| Base model | Identifier and revision as a commit hash, never a branch name |
| Data | Manifest of every input file with its SHA-256 checksum |
| Configuration | The configuration file, under version control, and its commit |
| Seeds | Every random seed the run used |
| Software | Package versions, Python version, driver and CUDA version |
| Hardware | Accelerator model and count, memory |
| Time | Start and end, in UTC |
| Outputs | Every output file with its checksum |

## Weights are artefacts, not source

Checkpoints, datasets, caches and run directories are kept outside Git.
Released artefacts are archived with a persistent identifier. The accompanying
model card identifies the base model, the data, the run record and the known
limitations.

## Safe loading

Weights are read from `safetensors`. Loading pickle-based formats (`.bin`, `.pt`,
`.pth`, `.ckpt`, `.pkl`) can execute code. These files are therefore opened only
if obtained from a trusted source. Enabling `trust_remote_code` requires prior
review of the remote code and a pinned revision. Model and dataset downloads
are pinned to a commit hash.

## Licensing and memorisation

The licence obligations of the base model and the training data also apply
to the fine-tuned model. As the permissions granted by open-weight licences
vary, each licence is checked before training and again before release.

Models can memorise and reproduce training examples. If restricted or
personal data are used for training, the same restrictions apply to the
resulting weights, adapters and generated samples. These outputs are not
published. Evaluation items used for a reported result must be absent from
the training data. The run record documents how this was verified.

## Status scale

The status stamp for each atelier refers to the code currently in the
repository. Planned functionality is excluded from the assessment.

| Stamp | Meaning |
|---|---|
| ○○○ scaffold | The package installs and its smoke test passes; the scope is not implemented. |
| ●○○ draft | Parts of the scope work and are tested; interfaces may change. |
| ●●○ usable | The stated scope works and is tested; a release is being prepared. |
| ●●● released | A versioned release is archived with a persistent identifier. |
