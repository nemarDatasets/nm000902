# Review packet: figshare_5900842

- cid: figshare:5900842 | family: BBCI mat | census format: BBCI mat | device: unknown | licence: CC BY 4.0 | census hours  | census participants 12
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_5900842/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/03c7e1e9d1/scripts/fnirs_bids (commit 03c7e1e9d1)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/03c7e1e9d1/scripts/fnirs_bids/configs/figshare_5900842.json

## Gate report
```json
{
 "id": "figshare_5900842",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 337,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 228,
   "warning:JSON_KEY_RECOMMENDED": 109
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 12,
  "ok": 12,
  "data_exact": 12,
  "n_times_ok": 12,
  "time_equal": 12,
  "mne_ok": 12
 },
 "events": {
  "expected": 720,
  "tsv": 720,
  "src_stim_rows": 720,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0,
  "onsets_beyond_recording": 0,
  "onset_unparsable": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 79,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 79,
 "bytes": 36640641,
 "subjects": 12,
 "hours": 6.507,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 12, 'duplicates_by_fingerprint': 0, 'added_from_archive_listing': 12}; selected 12; ok 12; fail 0; subjects 12 (census measured unknown); hours 6.507; subject rules {'regex': 12}
- errors: 0
- first and last recordings (of 12):
  - {"bids": "sub-01/nirs/sub-01_task-mentalarithmetic_nirs.snirf", "n_times_src": 19384, "n_times_out": 19384, "n_ch_src": 18, "data_exact": true, "time_equal": true, "events_src": 60, "events_tsv": 60, "events_from": "reader_stim", "fs": 10.0, "duration_s": 1938.4, "pos_dim": 0, "mne_ok": true, "notes": ["fs 10 Hz from cnt.oxy.fs", "source/detector of each channel as stated by the release (cnt.oxy.clab / cnt.deoxy.clab name each channel by its source and detector 10-5 positions ('AF7Fp1', 'AF3Fp1', 'AF3AFz', 'FpzFp1', 'FpzAFz', 'FpzFp2', 'AF4AFz', 'AF4Fp2', 'AF8Fp2'): five first names (AF7, AF3, Fpz, AF4, AF8 -> S1-S5) and three second names (Fp1, AFz, Fp2 -> D1-D3), matching the paper's 'Five NIR light sources and three detectors ... nine channels near Fp1, Fp2, and Fpz')", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)", "probe wavelengths [760.0,
  - {"bids": "sub-02/nirs/sub-02_task-mentalarithmetic_nirs.snirf", "n_times_src": 19360, "n_times_out": 19360, "n_ch_src": 18, "data_exact": true, "time_equal": true, "events_src": 60, "events_tsv": 60, "events_from": "reader_stim", "fs": 10.0, "duration_s": 1936.0, "pos_dim": 0, "mne_ok": true, "notes": ["fs 10 Hz from cnt.oxy.fs", "source/detector of each channel as stated by the release (cnt.oxy.clab / cnt.deoxy.clab name each channel by its source and detector 10-5 positions ('AF7Fp1', 'AF3Fp1', 'AF3AFz', 'FpzFp1', 'FpzAFz', 'FpzFp2', 'AF4AFz', 'AF4Fp2', 'AF8Fp2'): five first names (AF7, AF3, Fpz, AF4, AF8 -> S1-S5) and three second names (Fp1, AFz, Fp2 -> D1-D3), matching the paper's 'Five NIR light sources and three detectors ... nine channels near Fp1, Fp2, and Fpz')", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)", "probe wavelengths [760.0,
  - {"bids": "sub-03/nirs/sub-03_task-mentalarithmetic_nirs.snirf", "n_times_src": 19424, "n_times_out": 19424, "n_ch_src": 18, "data_exact": true, "time_equal": true, "events_src": 60, "events_tsv": 60, "events_from": "reader_stim", "fs": 10.0, "duration_s": 1942.4, "pos_dim": 0, "mne_ok": true, "notes": ["fs 10 Hz from cnt.oxy.fs", "source/detector of each channel as stated by the release (cnt.oxy.clab / cnt.deoxy.clab name each channel by its source and detector 10-5 positions ('AF7Fp1', 'AF3Fp1', 'AF3AFz', 'FpzFp1', 'FpzAFz', 'FpzFp2', 'AF4AFz', 'AF4Fp2', 'AF8Fp2'): five first names (AF7, AF3, Fpz, AF4, AF8 -> S1-S5) and three second names (Fp1, AFz, Fp2 -> D1-D3), matching the paper's 'Five NIR light sources and three detectors ... nine channels near Fp1, Fp2, and Fpz')", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)", "probe wavelengths [760.0,
  - {"bids": "sub-11/nirs/sub-11_task-mentalarithmetic_nirs.snirf", "n_times_src": 19472, "n_times_out": 19472, "n_ch_src": 18, "data_exact": true, "time_equal": true, "events_src": 60, "events_tsv": 60, "events_from": "reader_stim", "fs": 10.0, "duration_s": 1947.2, "pos_dim": 0, "mne_ok": true, "notes": ["fs 10 Hz from cnt.oxy.fs", "source/detector of each channel as stated by the release (cnt.oxy.clab / cnt.deoxy.clab name each channel by its source and detector 10-5 positions ('AF7Fp1', 'AF3Fp1', 'AF3AFz', 'FpzFp1', 'FpzAFz', 'FpzFp2', 'AF4AFz', 'AF4Fp2', 'AF8Fp2'): five first names (AF7, AF3, Fpz, AF4, AF8 -> S1-S5) and three second names (Fp1, AFz, Fp2 -> D1-D3), matching the paper's 'Five NIR light sources and three detectors ... nine channels near Fp1, Fp2, and Fpz')", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)", "probe wavelengths [760.0,
  - {"bids": "sub-12/nirs/sub-12_task-mentalarithmetic_nirs.snirf", "n_times_src": 19524, "n_times_out": 19524, "n_ch_src": 18, "data_exact": true, "time_equal": true, "events_src": 60, "events_tsv": 60, "events_from": "reader_stim", "fs": 10.0, "duration_s": 1952.4, "pos_dim": 0, "mne_ok": true, "notes": ["fs 10 Hz from cnt.oxy.fs", "source/detector of each channel as stated by the release (cnt.oxy.clab / cnt.deoxy.clab name each channel by its source and detector 10-5 positions ('AF7Fp1', 'AF3Fp1', 'AF3AFz', 'FpzFp1', 'FpzAFz', 'FpzFp2', 'AF4AFz', 'AF4Fp2', 'AF8Fp2'): five first names (AF7, AF3, Fpz, AF4, AF8 -> S1-S5) and three second names (Fp1, AFz, Fp2 -> D1-D3), matching the paper's 'Five NIR light sources and three detectors ... nine channels near Fp1, Fp2, and Fpz')", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)", "probe wavelengths [760.0,
- aggregates over recordings: {'data_exact': 12, 'time_equal': 12, 'mne_ok': 12, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 12, 'events_from_reader_stim': 12}

## Tree (top level + first subject; tree total 79 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- task-mentalarithmetic_events.json
- sub-01/nirs/sub-01_task-mentalarithmetic_channels.tsv
- sub-01/nirs/sub-01_task-mentalarithmetic_nirs.json
- sub-01/nirs/sub-01_coordsystem.json
- sub-01/nirs/sub-01_task-mentalarithmetic_nirs.snirf
- sub-01/nirs/sub-01_optodes.tsv
- sub-01/nirs/sub-01_task-mentalarithmetic_events.tsv

## dataset_description.json
```
{
  "Name": "Prefrontal fNIRS during eyes-closed mental arithmetic and baseline for a hybrid EEG-NIRS BCI (Shin et al. 2018)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Shin, Jaeyoung",
    "Müller, Klaus-Robert",
    "Hwang, Han-Jeong"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.5900842.v1",
    "https://figshare.com/articles/Eyes-closed_hybrid_brain-computer_interface_employing_frontal_brain_activation/5900842",
    "https://doi.org/10.1371/journal.pone.0196359"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "03c7e1e9d1",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.5900842.v1",
      "URL": "https://figshare.com/articles/Eyes-closed_hybrid_brain-computer_interface_employing_frontal_brain_activation/5900842"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1371/journal.pone.0196359)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-02
sub-03
sub-04
sub-05
sub-06
sub-07
sub-08
sub-09
sub-10
sub-11
sub-12

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Eyes-closed hybrid brain-computer interface employing frontal brain activation (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Source

- Repository: figshare (figshare:5900842)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.5900842.v1
- URL: https://figshare.com/articles/Eyes-closed_hybrid_brain-computer_interface_employing_frontal_brain_activation/5900842
- Creators (repository metadata): Shin, Jaeyoung; Müller, Klaus-Robert; Hwang, Han-Jeong
- Publication year: 2018
- Licence stated by the source: CC-BY-4.0
- Associated paper: doi:10.1371/journal.pone.0196359 (Eyes-closed hybrid brain-computer interface employing frontal brain activation) [repository metadata (unknown)]

## Contents of this copy

- Recordings converted: 12 of 12 selected (table files in the release); subjects: 12; total duration: 6.507 h.
- fNIRS recording files found by the census, by format: {'table': 12}. Only the table files were converted.
- 12 files were selected from the archive's own member list, because the census inventory lists at most 3000 entries of this release.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 48, '': 1, 'pdf': 1}. They stay available from the source repository.
- Converted: the NIRS part (NIRS/VPnnn/cnt.mat signals with VPnnn/mrk.mat markers). Not converted: the EEG part of the hybrid study (EEG/VPnnn/cnt.mat, mnt.mat, mrk.mat: 30 frontal EEG/EOG channels in BBCI format; this converter writes fNIRS only), the NIRS montage mnt.mat (2-D/3-D positions of the nine channel midpoints only, no source/detector positions) and data_description.pdf (field descriptions of the MATLAB structs).
- Tasks (BIDS task labels): mentalarithmetic.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 108, 'NIRSCWHBR': 108}. channels.tsv units are n/a unless the SNIRF file states a dataUnit or the Data provenance section below gives the unit.

## Participants

- participants.tsv lists the 12 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- Paper: 12 participants (five males and seven females), 26.7 ± 3.7 years. No per-participant table is released.

## Conversion

- signal tables were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR; BIDS types NIRSCWHBO/NIRSCWHBR); values are unchanged. Source/detector indices are the optodes named by the release channel labels (cnt.oxy.clab / cnt.deoxy.clab, '<source><detector>' 10-5 names: S1-S5 = AF7, AF3, Fpz, AF4, AF8; D1-D3 = Fp1, AFz, Fp2), applied as the config pair list; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 12 of 12 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: fs 10 Hz from cnt.oxy.fs; probe wavelengths [760.0, 850.0] nm (hemoglobin-only source file) from from the device specification, not the dataset (https://nirx.de/downloads/nirsLAB/v201706/nirsLAB_Manual_v2017.06.pdf (Chap. 4 Hemodynamic States); device NIRx NIRScout from the paper (doi:10.1371/journal.pon); source/detector of each channel as stated by the release (cnt.oxy.clab / cnt.deoxy.clab name each channel by its source and detector 10-5 positions ('AF7Fp1', 'AF3Fp1', 'AF3AFz', 'FpzFp1', 'FpzAFz', 'FpzFp2', 'AF4AFz', 'AF4Fp2', 'AF8Fp2'): five first names (AF7, AF3, Fpz, AF4, AF8 -> S1-S5) and three second names (Fp1, AFz, Fp2 -> D1-D3), matching the paper's 'Five NIR light sources and three detectors ... nine channels near Fp1, Fp2, and Fpz'); stimulus names mapped to one spelling per trigger code (dataset config trial_type_map).

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Wavelengths (nm) | 760, 850 | https://nirx.de/downloads/nirsLAB/v201706/nirsLAB_Manual_v2017.06.pdf (Chap. 4 Hemodynamic States); device NIRx NIRScout from the paper (doi:10.1371/journal.... | For NIRSport and NIRScout systems, the correct values are 760 and 850 nm, for DYNOT systems, the correct values are 760 and 830 nm. | device-spec |
| Sampling frequency (Hz) | 10.0 | every NIRS/VPnnn/cnt.mat: cnt.oxy.fs and cnt.deoxy.fs | fs 10 | stated |
| Device | NIRx NIRScout | https://doi.org/10.1371/journal.pone.0196359 (Materials and methods > Instrumentation; Europe PMC PMC5937739) | A NIRScout (NIRx GmbH, Berlin, Germany) was used to record NIRS signals (sampling rate: 12.5 Hz). Five NIR light sources and three detectors were positioned on the PFC. The adjacent sources and detectors consisted of nine channels near Fp1, Fp2, and Fpz. The inter-optode distance was set as 30 mm. | paper |
| Channel kinds | HbO (cnt.oxy) and HbR (cnt.deoxy), nine channels each, concentration changes ... | every NIRS/VPnnn/cnt.mat: cnt.oxy.signal / cnt.deoxy.signal; data_description.pdf; paper (Data analysis) | cnt.oxy.signal 'NIRS (oxy)', cnt.deoxy.signal 'NIRS (deoxy)'; data_description.pdf: 'cnt.deoxy/oxy: continuous data of deoxy-/oxy-hemoglobin'; paper: 'the modified Beer-Lambert law was applied to convert light intensity changes to the concentration changes of deoxy- and oxyhemoglobin' | stated |
| Hemoglobin unit | mmol/L | every NIRS/VPnnn/cnt.mat: cnt.oxy.yUnit and cnt.deoxy.yUnit | yUnit 'mmol/L' | stated |
| Channel layout | BBCI MATLAB export per participant: cnt.mat (cnt.oxy / cnt.deoxy: x samples x... | matdata.zip NIRS/VPnnn/{cnt,mrk,mnt}.mat (Job g3c-dv-insp4-bbci) and data_description.pdf | clab ['AF7Fp1', 'AF3Fp1', 'AF3AFz', 'FpzFp1', 'FpzAFz', 'FpzFp2', 'AF4AFz', 'AF4Fp2', 'AF8Fp2']; mrk n 60 classes ['MA', 'BL'] per class [30 30] | stated |
| Montage | S1-S5 = AF7, AF3, Fpz, AF4, AF8; D1-D3 = Fp1, AFz, Fp2; channels S1-D1, S2-D1... | cnt.oxy.clab of every NIRS/VPnnn/cnt.mat (each label = two 10-5 position 
```
## sample sub-01/nirs/sub-01_task-mentalarithmetic_nirs.json
```
{
  "TaskName": "mentalarithmetic",
  "SamplingFrequency": 10.0,
  "NIRSChannelCount": 18,
  "NIRSSourceOptodeCount": 5,
  "NIRSDetectorOptodeCount": 3,
  "RecordingDuration": 1938.4,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx",
  "ManufacturersModelName": "NIRScout",
  "FactsProvenance": {
    "wavelengths": {
      "Value": [
        760,
        850
      ],
      "Confidence": "device-spec",
      "Source": "https://nirx.de/downloads/nirsLAB/v201706/nirsLAB_Manual_v2017.06.pdf (Chap. 4 Hemodynamic States); device NIRx NIRScout from the paper (doi:10.1371/journal.pone.0196359, Instrumentation)",
      "Quote": "For NIRSport and NIRScout systems, the correct values are 760 and 850 nm, for DYNOT systems, the correct values are 760 and 830 nm.",
      "Note": "files hold HbO/HbR only; the wavelengths fill the SNIRF probe. Neither the release nor the paper states them"
    },
    "sampling_frequency": {
      "Value": 10.0,
      "Confidence": "stated",
      "Source": "every NIRS/VPnnn/cnt.mat: cnt.oxy.fs and cnt.deoxy.fs",
      "Quote": "fs 10",
      "Note": "paper: 'A NIRScout (NIRx GmbH, Berlin, Germany) was used to record NIRS signals (sampling rate: 12.5 Hz)': the release is resampled to 10 Hz"
    },
    "device": {
      "Value": "NIRx NIRScout",
      "Confidence": "paper",
      "Source": "https://doi.org/10.1371/journal.pone.0196359 (Materials and methods > Instrumentation; Europe PMC PMC5937739)",
      "Quote": "A NIRScout (NIRx GmbH, Berlin, Germa
```
## sample sub-01/nirs/sub-01_task-mentalarithmetic_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 hbo	NIRSCWHBO	S1	D1	n/a	mmol/L	good
S1_D1 hbr	NIRSCWHBR	S1	D1	n/a	mmol/L	good
S2_D1 hbo	NIRSCWHBO	S2	D1	n/a	mmol/L	good
S2_D1 hbr	NIRSCWHBR	S2	D1	n/a	mmol/L	good
S2_D2 hbo	NIRSCWHBO	S2	D2	n/a	mmol/L	good
S2_D2 hbr	NIRSCWHBR	S2	D2	n/a	mmol/L	good
S3_D1 hbo	NIRSCWHBO	S3	D1	n/a	mmol/L	good
S3_D1 hbr	NIRSCWHBR	S3	D1	n/a	mmol/L	good
S3_D2 hbo	NIRSCWHBO	S3	D2	n/a	mmol/L	good
S3_D2 hbr	NIRSCWHBR	S3	D2	n/a	mmol/L	good
S3_D3 hbo	NIRSCWHBO	S3	D3	n/a	mmol/L	good
S3_D3 hbr	NIRSCWHBR	S3	D3	n/a	mmol/L	good
S4_D2 hbo	NIRSCWHBO	S4	D2	n/a	mmol/L	good
S4_D2 hbr	NIRSCWHBR	S4	D2	n/a	mmol/L	good
S4_D3 hbo	NIRSCWHBO	S4	D3	n/a	mmol/L	good
S4_D3 hbr	NIRSCWHBR	S4	D3	n/a	mmol/L	good
S5_D3 hbo	NIRSCWHBO	S5	D3	n/a	mmol/L	good
S5_D3 hbr	NIRSCWHBR	S5	D3	n/a	mmol/L	good

```
## sample sub-01/nirs/sub-01_task-mentalarithmetic_events.tsv
```
onset	duration	trial_type	value
38.3	10.0	mental_arithmetic	1.0
66.9	10.0	baseline	1.0
95.4	10.0	baseline	1.0
123.9	10.0	mental_arithmetic	1.0
152.3	10.0	mental_arithmetic	1.0
181.8	10.0	baseline	1.0
211.3	10.0	baseline	1.0
240.7	10.0	mental_arithmetic	1.0
271.2	10.0	mental_arithmetic	1.0
299.7	10.0	baseline	1.0
329.1	10.0	mental_arithmetic	1.0
357.6	10.0	baseline	1.0
388.1	10.0	mental_arithmetic	1.0
416.6	10.0	baseline	1.0
445.1	10.0	baseline	1.0
474.6	10.0	mental_arithmetic	1.0
505.1	10.0	baseline	1.0
535.5	10.0	mental_arithmetic	1.0
566.0	10.0	mental_arithmetic	1.0
596.5	10.0	baseline	1.0
684.5	10.0	baseline	1.0
713.1	10.0	mental_arithmetic	1.0
743.5	10.0	baseline	1.0
773.0	10.0	mental_arithmetic	1.0
801.5	10.0	mental_arithmetic	1.0
831.9	10.0	baseline	1.0
862.4	10.0	baseline	1.0
890.8	10.0	mental_arithmetic	1.0
919.4	10.0	mental_arithmetic	1.0
947.9	10.0	baseline	1.0
976.3	10.0	baseline	1.0
1006.8	10.0	mental_arithmetic	1.0
1037.3	10.0	baseline	1.0
1065.9	10.0	mental_arithmetic	1.0
1095.3	10.0	baseline	1.0
1123.8	10.0	mental_arithmetic	1.0
1152.3	10.0	baseline	1.0
1180.7	10.0	mental_arithmetic	1.0
1209.2	10.0	mental_arithmetic	1.0
1237.7	10.0	baseline	1.0
1327.0	10.0	baseline	1.0
1357.5	10.0	mental_arithmetic	1.0
1388.1	10.0	mental_arithmetic	1.0
1418.5	10.0	baseline	1.0
1448.0	10.0	mental_arithmetic	1.0
1478.5	10.0	baseline	1.0
1508.9	10.0	baseline	1.0
1537.4	10.0	mental_arithmetic	1.0
1566.8	10.0	mental_arithmetic	1.0
1596.3	10.0	baseline	1.0
1625.8	10.0	mental_arithmet
```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a
D3	detector	n/a	n/a	n/a	n/a	n/a	n/a

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
