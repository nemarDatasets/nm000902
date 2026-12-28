[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000902-blue)](https://doi.org/10.82901/nemar.nm000902)

# Eyes-closed hybrid brain-computer interface employing frontal brain activation

## Overview

This is a BIDS-NIRS derivative dataset (BIDS 1.10.0, SNIRF). It holds the near-infrared spectroscopy (NIRS) part of the figshare release by Shin, Müller and Hwang: oxygenated (HbO) and deoxygenated (HbR) haemoglobin concentration changes over the frontal cortex during eyes-closed mental arithmetic and rest.

- 12 participants, 12 recordings (one per participant), 6.507 hours in total.
- 18 channels per recording (9 HbO and 9 HbR), from 5 sources and 3 detectors, 30 mm apart.
- Device: NIRx NIRScout. The paper gives an acquisition rate of 12.5 Hz; the released signals are sampled at 10 Hz, and so are these files.
- Task label `mentalarithmetic`. Events: 720 trials, 30 `mental_arithmetic` and 30 `baseline` per participant.

DatasetType is `derivative` because the released values are concentration changes, not measured light intensities. The paper says that the modified Beer-Lambert law was applied.

## Source

- Dataset: Shin, J., Müller, K.-R., & Hwang, H.-J. (2018). Eyes-closed hybrid brain-computer interface employing frontal brain activation. figshare. Version 1.
- DOI: https://doi.org/10.6084/m9.figshare.5900842.v1
- URL: https://figshare.com/articles/Eyes-closed_hybrid_brain-computer_interface_employing_frontal_brain_activation/5900842/1
- Paper: https://doi.org/10.1371/journal.pone.0196359

## What is included and what is not

Included: the NIRS recordings, channel tables and trial markers of all 12 participants, and `derivatives/fnirs-montage/`, which lists the optode positions named in the paper. `optodes.tsv` coordinates are n/a because the release has no optode coordinates.

Not included, and available from figshare: the EEG recordings of the same 12 participants. The original files and the table that linked source folder numbers to subject labels are not part of this version. Both were removed in version 1.0.15.

## Files that exist only in earlier commits

Earlier commits of this repository contain original files that are no longer in the current version. They are listed here so that they can be checked.

- `matdata.zip`: the data archive of figshare version 1, unchanged (504,806,510 bytes, MD5 2388bbb94a36285d52231f0bef1df9ff, equal to the MD5 published by figshare). It holds 72 MATLAB files: `cnt.mat` (signals), `mrk.mat` (trial markers) and `mnt.mat` (channel positions) for EEG and for NIRS, for each of 12 folders named VP001 to VP012. All 72 files were opened and every text field was read. The text fields hold channel names, units, signal names, the class names MA and BL, and the MATLAB file-creation stamp of 19 February 2018. No name, birth date, contact detail or recording date was found.
- `data_description.pdf`: the description file of figshare version 1, unchanged (206,941 bytes, MD5 d4f3f60957cf2605728ca122b73ddfe4). Its document properties name the first author of the dataset.
- `10.1371_journal.pone.0196359.pdf` and `.txt`: the open-access paper (CC BY) and its text.
- `channels_distribution.png`, `channels_quality.png`, `channels_sd_heatmap.png`: signal quality plots made during conversion.
- The converter's label table: 12 rows with two columns of numeric codes. It holds no name, date or contact detail.
- Conversion scripts, conversion logs and review reports that are not needed to read or reproduce this version.

The two figshare files are publicly available from figshare under the same licence.

## Conversion

- The released values were written to SNIRF unchanged: no filtering, resampling, cropping or rescaling.
- Conversion code is in `code/`.

## Quality report

`derivatives/neuralreport/` holds an automated signal quality report. `code/qc/` holds the unit and channel checks.

## Licence

CC-BY-4.0, the licence registered for this DOI at DataCite. See `LICENSE`.

## Ethics

The paper states: "Our experiment was performed in compliance with the Declaration of Helsinki and was approved by the Ethics Committee of the Institute of Psychology and Ergonomics, Berlin Institute of Technology (approval number: SH_01_20150330)." It also states that written consent was obtained from each participant.

## Citation

Please cite the figshare dataset and the paper above.

## File Organization

- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, `README`, `task-mentalarithmetic_events.json` — root BIDS dataset metadata and task event definitions.
- `sub-01/` .. `sub-12/` — one directory per participant, each with one NIRS recording (SNIRF), its JSON sidecar, and the channel, event, optode and coordinate system files.
- `code/` — conversion and processing scripts, their inputs, and the unit and channel checks.
- `derivatives/` — the montage tables (`fnirs-montage/`) and the signal quality report (`neuralreport/`).
