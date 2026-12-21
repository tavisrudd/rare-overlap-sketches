# Detecting Rare Overlap with Paired Maximum Registers

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25499222-blue.svg)](https://doi.org/10.5281/zenodo.25499222) · Originally published 2026-12-21 ([10.5281/zenodo.25499223](https://doi.org/10.5281/zenodo.25499223))

Tavis Rudd · December 2026

[Manuscript (PDF)](https://tavisrudd.github.io/rare-overlap-sketches/main.pdf) · [TeX source](main.tex) · [Build](#building-the-paper)

## Overview

Two sites record the keys they see. When they compare notes, they need to distinguish one shared key in sixteen from one in eight. Each site kept just the largest random mark in every bucket. Which marks should six bits represent?

With 96 KiB per site, one way of spending the bits leaves almost every comparison looking the same. Another lets a single count separate the two cases. The paper proves finite error bounds for two sets of equal size and explains how to design the registers when the number of keys per bucket is unknown.

## Building the paper

Use `make check` to verify the statement records and reproduce the PDF.
Use `make update` to rebuild it. The [statement records](verification/README.md)
describe the analytic evidence and the scope of the checks.

## AI assistance

This project was developed with extensive assistance from OpenAI Codex and
Anthropic Claude. Under the author's direction, the systems assisted with
proof exploration, literature research, exact computation, verification,
and manuscript drafting and revision. The author checked the resulting
arguments, computations, code, and cited sources, reviewed and edited all
AI-assisted material, and assumes responsibility for all content.

## Citation

Tavis Rudd, *Detecting Rare Overlap with Paired Maximum Registers*, December 2026.

## License

Creative Commons Attribution 4.0 International. [License text](LICENSE)
