# Review packet: mendeley_s8tp7d75dw

- cid: mendeley:s8tp7d75dw | family: nirx | census format: nirx | device: NIRx | licence: CC-BY-4.0 | census hours 6.18 | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/mendeley_s8tp7d75dw/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/73d18a11e3/scripts/fnirs_bids (commit 73d18a11e3)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/73d18a11e3/scripts/fnirs_bids/configs/mendeley_s8tp7d75dw.json

## Gate report
```json
{
 "id": "mendeley_s8tp7d75dw",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1850,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1254,
   "warning:JSON_KEY_RECOMMENDED": 595,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 67,
  "ok": 66,
  "data_exact": 66,
  "n_times_ok": 66,
  "time_equal": 66,
  "mne_ok": 66
 },
 "events": {
  "expected": 528,
  "tsv": 528,
  "src_stim_rows": 528,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [
  "task label unknown"
 ],
 "privacy": {
  "n_files": 402,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 402,
 "bytes": 45577785,
 "subjects": 66,
 "hours": 6.086,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format nirx; formats seen {'nirx': 67, 'duplicates_by_fingerprint': 0}; selected 67; ok 66; fail 1; subjects 66 (census measured unknown); hours 6.086; subject rules {'auto:folder': 67}
- errors: 1
  - rec 43: ValueError: the number of columns changed from 64 to 1 at row 2661; use `usecols` to select a subset and avoid this error
- first and last recordings (of 67):
  - {"bids": "sub-p001/nirs/sub-p001_task-unknown_nirs.snirf", "n_times_src": 2661, "n_times_out": 2661, "n_ch_src": 28, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "reader_stim", "fs": 7.8125, "duration_s": 340.608, "pos_dim": 0, "mne_ok": true, "notes": ["NIRx export: events from hdr; positions (probeInfo.mat) not converted"], "types": {"NIRSCWAMPLITUDE": 28}}
  - {"bids": "sub-p002/nirs/sub-p002_task-unknown_nirs.snirf", "n_times_src": 2809, "n_times_out": 2809, "n_ch_src": 28, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "reader_stim", "fs": 7.8125, "duration_s": 359.552, "pos_dim": 0, "mne_ok": true, "notes": ["NIRx export: events from hdr; positions (probeInfo.mat) not converted"], "types": {"NIRSCWAMPLITUDE": 28}}
  - {"bids": "sub-p003/nirs/sub-p003_task-unknown_nirs.snirf", "n_times_src": 2692, "n_times_out": 2692, "n_ch_src": 28, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "reader_stim", "fs": 7.8125, "duration_s": 344.576, "pos_dim": 0, "mne_ok": true, "notes": ["NIRx export: events from hdr; positions (probeInfo.mat) not converted"], "types": {"NIRSCWAMPLITUDE": 28}}
  - {"bids": "sub-p066/nirs/sub-p066_task-unknown_nirs.snirf", "n_times_src": 2523, "n_times_out": 2523, "n_ch_src": 28, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "reader_stim", "fs": 7.8125, "duration_s": 322.944, "pos_dim": 0, "mne_ok": true, "notes": ["NIRx export: events from hdr; positions (probeInfo.mat) not converted"], "types": {"NIRSCWAMPLITUDE": 28}}
  - {"bids": "sub-p067/nirs/sub-p067_task-unknown_nirs.snirf", "n_times_src": 2735, "n_times_out": 2735, "n_ch_src": 28, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "reader_stim", "fs": 7.8125, "duration_s": 350.08, "pos_dim": 0, "mne_ok": true, "notes": ["NIRx export: events from hdr; positions (probeInfo.mat) not converted"], "types": {"NIRSCWAMPLITUDE": 28}}
- aggregates over recordings: {'data_exact': 66, 'time_equal': 66, 'mne_ok': 66, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 66, 'events_from_reader_stim': 66, 'pos_dim_None': 1, 'events_from_None': 1}

## Tree (top level + first subject; tree total 402 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-p001
- sub-p002
- sub-p003
- sub-p004
- sub-p005
- sub-p006
- sub-p007
- sub-p008
- sub-p009
- sub-p010
- sub-p011
- sub-p012
- sub-p013
- sub-p014
- sub-p015
- sub-p016
- sub-p017
- sub-p018
- sub-p019
- sub-p020

## dataset_description.json
```
{
  "Name": "Effect of acute moderate-intensity exercise on the mirror neuron system: role of cardiovascular ﬁtness (fNIRS)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Xu, Zebo"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17632/s8tp7d75dw.1",
    "https://doi.org/10.3389/fpsyg.2020.00312"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "73d18a11e3",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "URL": "https://doi.org/10.17632/s8tp7d75dw.1"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.3389/fpsyg.2020.00312)."
}

```
## participants.tsv
```
participant_id
sub-p001
sub-p002
sub-p003
sub-p004
sub-p005
sub-p006
sub-p007
sub-p008
sub-p009
sub-p010
sub-p011
sub-p012
sub-p013
sub-p014
sub-p015
sub-p016
sub-p017
sub-p018
sub-p019
sub-p020
sub-p021
sub-p022
sub-p023
sub-p024
sub-p025
sub-p026
sub-p027
sub-p028
sub-p029
sub-p030
sub-p031
sub-p032
sub-p033
sub-p034
sub-p035
sub-p036
sub-p037
sub-p038
sub-p039
sub-p040
sub-p041
sub-p042
sub-p043
sub-p045
sub-p046
sub-p047
sub-p048
sub-p049
sub-p050
sub-p051
sub-p052
sub-p053
sub-p054
sub-p055
sub-p056
sub-p057
sub-p058
sub-p059
sub-p060
sub-p061
sub-p062
sub-p063
sub-p064
sub-p065
sub-p066
sub-p067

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
# Effect of acute moderate-intensity exercise on the mirror neuron system: role of cardiovascular ﬁtness (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Effect of acute moderate-intensity exercise on the mirror neuron system: role of cardiovascular

## Source

- Repository: mendeley (mendeley:s8tp7d75dw)
- URL: https://doi.org/10.17632/s8tp7d75dw.1
- Creators (repository metadata): Xu, Zebo
- Publication year: 2019
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.3389/fpsyg.2020.00312 (Effect of Acute Moderate-Intensity Exercise on the Mirror Neuron System: Role of Cardiovascular Fitness Level) [dataset config (reviewed)]

## Contents of this copy

- Recordings converted: 66 of 67 selected (nirx files in the release); subjects: 66; total duration: 6.086 h.
- fNIRS recording files found by the census, by format: {'nirx': 67}. Only the nirx files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 63, 'nosatflags_wl2': 35, 'nosatflags_wl1': 35, 'jpg': 5}. They stay available from the source repository.
- Not converted: NIRx side files (.dat, .avg, .set, .inf, .tpl, _config.txt, _probeInfo.mat), the .nosatflags_wl1/.nosatflags_wl2 files (35 recordings; the wavelength data without NIRStar saturation flags; the converted .wl1/.wl2 keep NaN where samples were flagged) and 5 image files. They stay available from the source repository.
- Tasks (BIDS task labels): unknown.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (NIRx .wl1/.wl2).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 1848}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 66 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- Each sub- label is one recording (one task session), not one person: the release is a flat folder of date-named NIRx exports without a participant key (header Subject=1 in all files). The paper reports 36 participants who each did an experimental (exercise) and a control session, so most participants appear under two labels that cannot be linked.

## Conversion

- NIRx exports (.hdr + .wl1/.wl2) were written to SNIRF 1.1: channels are the S-D-Mask pairs in S-D-Key order, time = sample index / SamplingRate, events from the header marker table (or .evt file); durations are n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 66 of 66 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: NIRx export: events from hdr; positions (probeInfo.mat) not converted.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (a) MNI / template 3D.

## Events

- 528 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Onsets come from the NIRx header marker table ([Markers] Events, sample column / SamplingRate). In 25 of the 67 recordings the .evt trigger file of the release has the same 8 markers shifted by a constant per-file offset (between -16.8 s and +20.7 s); which timing is correct is not stated by the source. trial_type 1 is the only trigger code.
- Condition labels found by the census: 1.

## Known gaps

- 1 source file(s) are unusable as released (no signal data, truncated or corrupt file; see the error list below) and are not included.
- participant identity: recordings cannot be grouped by person (see participants note).
- 1 recording (2660 full samples followed by NUL padding) is not converted.


```
## sample sub-p001/nirs/sub-p001_task-unknown_nirs.json
```
{
  "TaskName": "unknown",
  "SamplingFrequency": 7.8125,
  "NIRSChannelCount": 28,
  "NIRSSourceOptodeCount": 7,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 340.608,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH",
  "ManufacturersModelName": "NIRSport 8x8"
}

```
## sample sub-p001/nirs/sub-p001_task-unknown_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S1_D2 850	NIRSCWAMPLITUDE	S1	D2	850.0	n/a	good
S2_D2 760	NIRSCWAMPLITUDE	S2	D2	760.0	n/a	good
S2_D2 850	NIRSCWAMPLITUDE	S2	D2	850.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S2_D3 850	NIRSCWAMPLITUDE	S2	D3	850.0	n/a	good
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	n/a	good
S2_D4 850	NIRSCWAMPLITUDE	S2	D4	850.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S3_D3 850	NIRSCWAMPLITUDE	S3	D3	850.0	n/a	good
S3_D5 760	NIRSCWAMPLITUDE	S3	D5	760.0	n/a	good
S3_D5 850	NIRSCWAMPLITUDE	S3	D5	850.0	n/a	good
S3_D7 760	NIRSCWAMPLITUDE	S3	D7	760.0	n/a	good
S3_D7 850	NIRSCWAMPLITUDE	S3	D7	850.0	n/a	good
S4_D5 760	NIRSCWAMPLITUDE	S4	D5	760.0	n/a	good
S4_D5 850	NIRSCWAMPLITUDE	S4	D5	850.0	n/a	good
S4_D6 760	NIRSCWAMPLITUDE	S4	D6	760.0	n/a	good
S4_D6 850	NIRSCWAMPLITUDE	S4	D6	850.0	n/a	good
S4_D8 760	NIRSCWAMPLITUDE	S4	D8	760.0	n/a	good
S4_D8 850	NIRSCWAMPLITUDE	S4	D8	850.0	n/a	good
S5_D4 760	NIRSCWAMPLITUDE	S5	D4	760.0	n/a	good
S5_D4 850	NIRSCWAMPLITUDE	S5	D4	850.0	n/a	good
S6_D4 760	NIRSCWAMPLITUDE	S6	D4	760.0	n/a	good
S6_D4 850	NIRSCWAMPLITUDE	S6	D4	850.0	n/a	good
S7_D8 760	NIRSCWAMPLITUDE	S7	D8	760.0	n/a	good
S7_D8 850	NIRSCWAMPLITUDE	S7	D8	850.0	n/a	good

```
## sample sub-p001/nirs/sub-p001_task-unknown_events.tsv
```
onset	duration	trial_type	value
52.352	n/a	1	1.0
87.424	n/a	1	1.0
122.368	n/a	1	1.0
157.44	n/a	1	1.0
192.512	n/a	1	1.0
227.584	n/a	1	1.0
262.528	n/a	1	1.0
297.6	n/a	1	1.0

```
## sample sub-p001/nirs/sub-p001_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a
D3	detector	n/a	n/a	n/a	n/a	n/a	n/a
D4	detector	n/a	n/a	n/a	n/a	n/a	n/a
D5	detector	n/a	n/a	n/a	n/a	n/a	n/a
D6	detector	n/a	n/a	n/a	n/a	n/a	n/a
D7	detector	n/a	n/a	n/a	n/a	n/a	n/a
D8	detector	n/a	n/a	n/a	n/a	n/a	n/a

```
## sample sub-p001/nirs/sub-p001_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
