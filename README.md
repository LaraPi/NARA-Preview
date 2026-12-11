# NARA

### Neural Assessment and Response Analytics

Created and developed by Laura Palmieri, PhD.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Version](https://img.shields.io/badge/Demo-v0.1.0-blue)
![Tests](https://img.shields.io/badge/Tests-Verified-green)
![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)

## Overview

NARA is a Python framework for multimodal physiological
signal analysis, measurement quality assessment and
individual physiological phenotyping.

The framework integrates neural and peripheral physiological
measurements within a common computational architecture,
with explicit treatment of temporal alignment, measurement
quality, missing observations and participant-level evaluation.

## Demonstration access

The executable Python demonstrations, synthetic datasets
and Jupyter notebooks are available free of charge upon request.

[**Request free access to NARA-Demo**](https://docs.google.com/forms/d/e/1FAIpQLSevy8f-K9jQYTnwmKOM6BVPapDZXKMdWcK8FrwW_2wg0daSxg/viewform)

## Software verification

| Metric | Result |
|---|---|
| Core software tests | 77 passed |
| Core code coverage | 91.57% |
| Demonstration tests | 7 passed |
| Executable demonstrations | 4 |
| Verified demo platforms | macOS, Linux, Windows |
| Core software version | 1.0.0rc2 |
| Demonstration version | 0.1.0 |

## Scientific demonstrations

### 01. Neural signal analysis

Estimation of EEG spectral power and analytical verification
against signals with known frequency compositions.

![EEG analysis](figures/01_neural_analysis.png)

### 02. Quality-aware cardiac analysis

Pulse-rate estimation, interval screening and assessment
of temporal coverage under controlled signal disturbances.

The demonstration illustrates both the recovery of accurate
pulse-rate estimates following signal dropout and the
limitations of screening under periodic interference.

![Cardiac analysis](figures/02_cardiac_quality.png)

### 03. Multimodal physiological integration

Temporal alignment of independently acquired signals,
feature extraction over common analysis windows and
modality-specific handling of missing observations.

![Multimodal analysis](figures/03_multimodal_analysis.png)

### 04. Individual physiological phenotyping

Estimation of individual physiological profiles, baseline
deviations, measurement reliability and participant-disjoint
evaluation of multimodal features.

![Physiological phenotyping](figures/04_phenotyping.png)

## Scientific scope

All demonstrations presented here use synthetic data.
They illustrate computational methods and their limitations.
They do not establish clinical validity, diagnostic accuracy
or physiological biomarker specificity.

A scientific manuscript describing the framework and its
validation is in preparation.

## Authorship

Laura Palmieri, PhD

Creator, founding developer and scientific maintainer of NARA.

## Access and distribution

This repository provides a public scientific preview.
The executable software is maintained separately.

Demonstration access is free and subject to approval.
Public visibility of this preview does not grant permission
to redistribute the underlying software.

## Contact

[Request demonstration access](https://docs.google.com/forms/d/e/1FAIpQLSevy8f-K9jQYTnwmKOM6BVPapDZXKMdWcK8FrwW_2wg0daSxg/viewform)

[Developer GitHub profile](https://github.com/LaraPi)

