# Tonic and Burst Stimulation in Myelinated Axons

Nickolaj Ajay Atchuthan, Warren M. Grill and Suzan Meijs · Aalborg University & Grill Lab, Duke University

IEEE EMBC 2025 · [Paper (IEEE Xplore)](https://ieeexplore.ieee.org/abstract/document/11253067) · [DOI](https://doi.org/10.1109/EMBC58623.2025.11253067) · [Interactive axon animation](https://nicaja.github.io/Tonic-and-Burst-Stimulation/animation/)

[![Membrane voltage along the fibre during tonic and burst stimulation](docs/figures/fiber-animation.gif)](https://nicaja.github.io/Tonic-and-Burst-Stimulation/animation/)

*Tonic (top) and burst (bottom) stimulation of a 4 µm MRG fibre model at 1.5× threshold ([interactive version](https://nicaja.github.io/Tonic-and-Burst-Stimulation/animation/)).*

Code and figures from my visiting stay in the Grill Lab at Duke University, published at IEEE EMBC 2025 (*Exploring Tonic and Burst Stimulation in Neural Fibers: A Computational Modeling Approach*, pp. 1–6).

## Overview

Using an interpolated McIntyre–Richardson–Grill (MRG) axon model in PyFibers/NEURON, we compared how conventional tonic, FAST and burst spinal cord stimulation waveforms recruit myelinated fibres and how reliably each pulse generates a propagating action potential across fibre diameters, pulse widths (0.2 and 1 ms) and active or passive charge balancing.

- Burst waveforms had lower activation thresholds than conventional and FAST stimulation, particularly in smaller fibres.
- At 150% of threshold, burst firing fidelity reached 43–53%, whereas conventional and FAST reached 100% fidelity at 116% and 124% of threshold.
- Burst stimulation produced irregular intraburst firing and both uni- and bidirectional propagation, while conventional and FAST responses stayed pulse-locked.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/waveforms-dark.png">
  <img alt="Comparison of conventional, FAST, and burst waveforms with active and passive charge balancing" src="docs/figures/waveforms.png">
</picture>

*Normalised stimulation waveforms with active and passive charge balancing.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/fidelity-dark.png">
  <img alt="Fidelity as a function of stimulation amplitude for conventional, FAST, and burst waveforms" src="docs/figures/fidelity.png">
</picture>

*Firing fidelity across stimulation amplitudes for a 4 µm fibre over a 200 ms window (source data and parameters in [docs/figures](docs/figures/)).*

## Repository layout

| Path | Contents |
|---|---|
| `functions/waveforms.py` | Waveform generators used in the study |
| `pipelines/` | Fibre simulations, threshold searches and plotting scripts |
| `pipelines/tables/` | Exported threshold tables |
| `prototyping/` | Exploratory scripts kept for reference |
| `docs/figures/` | Paper figures, source data and provenance |

## Quick check

A standalone waveform preview and unit tests run without the NEURON simulator:

```sh
python -m pip install -r requirements.txt
python -m examples.waveform_preview --output outputs/waveforms.png
python -m unittest discover -s tests -v
```

Full fibre simulations require a compatible PyFibers/NEURON setup; the archived pipeline scripts retain their original local paths and run parameters.
