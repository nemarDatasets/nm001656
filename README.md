[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001656-blue)](https://doi.org/10.82901/nemar.nm001656)

# Surface EMG signals in very late-stage of Duchenne muscular dystrophy: a case study

This is a raw BIDS-EMG conversion of the four deposited sEMG MAT recordings in Figshare collection version 1 (10.6084/m9.figshare.c.3866554.v1).

## Scope

The versioned collection contains five supplemental files. All four MAT files containing time-series recordings were converted: biceps MVIC, triceps MVIC, biceps SVIC, and triceps SVIC. The fifth file, `12984_2017_292_MOESM5_ESM.pdf`, contains simulation figures rather than time-series recordings and is omitted. No source MAT file or PDF is included in this BIDS tree.

The source paper describes one participant, represented here by one BIDS participant label (`sub-01`). The four BDF recordings contain two channels each, Biceps Brachii (`EMGb` upstream) and Triceps Brachii (`EMGt` upstream). The deposited arrays were sampled at 1 kHz. Their values are preserved numerically apart from 24-bit BDF quantization. The source does not document a physical unit for the deposited MAT values, so channel units are `n/a` rather than inferred.

## Label key

- `task-maximumcontraction`: maximal voluntary isometric contractions (MVICs).
- `task-submaximumcontraction`: sub-maximal voluntary isometric contractions (SVICs).
- `acq-biceps`: the upstream file identifies the biceps as the instructed agonist.
- `acq-triceps`: the upstream file identifies the triceps as the instructed agonist.

The linked paper reports a Delsys Bagnoli-16 amplifier bandwidth of 20–450 Hz, gain 1000, 1 kHz sampling, 16-bit acquisition, and an online fourth-order Butterworth high-pass filter at 20 Hz. Conversion added no filtering, resampling, event timing, or physical-unit assumption.

## Ethics

The linked paper states: "The Medical Ethics Committee of the Radboud University Nijmegen Medical Center approved the study design, protocols and procedures, and written informed consent was obtained from each subject."

## Source and rights

- Versioned dataset record: https://figshare.com/collections/Surface_EMG_signals_in_very_late-stage_of_Duchenne_muscular_dystrophy_a_case_study/3866554/1
- Dataset DOI: https://doi.org/10.6084/m9.figshare.c.3866554.v1
- Linked paper: https://doi.org/10.1186/s12984-017-0292-4
- Registry rights for the versioned collection: Creative Commons Attribution 4.0 International (`CC-BY-4.0`). The linked paper additionally states that its CC0 waiver applies to data unless otherwise stated.
