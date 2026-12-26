# Effect of acute moderate-intensity exercise on the mirror neuron system: role of cardiovascular ﬁtness

This raw fNIRS dataset contains 66 table-setting recordings converted from NIRx exports to SNIRF. The paper reports 36 people. The 66 BIDS subject labels identify recordings and cannot be used to count people or pair repeated observations.

## Source

Zebo Xu, Mendeley Data, version 1, DOI [10.17632/s8tp7d75dw.1](https://doi.org/10.17632/s8tp7d75dw.1). The source and this distribution use [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). See LICENSE for the terms.

Please cite the data release and [Xu et al. (2020), Frontiers in Psychology](https://doi.org/10.3389/fpsyg.2020.00312). The article links to this release in its data availability statement.

## Scope and participants

The release contains 67 NIRx exports. One export has NUL padding after 2,660 complete samples and could not be converted. The other 66 provide the wavelength data and header markers used here. The original exports, alternative saturation-flag files, probe files and five images remain outside this tree.

The paper describes four sessions per participant, including experimental and control sessions. It gives group totals without identifying which exports belong together. All 67 NIRx headers have the same subject value. Of the 67 accompanying .inf files, 66 have identical contents and one contains only NUL bytes. The 66 configuration files also share a single subject value. The probe files and five signal quality images provide no session key.

Each row in participants.tsv indexes one recording. Neither the number of distinct people represented here nor the pairing of sessions can be recovered from those fields. A verified key from the study team is needed for participant-level analysis. Splitting these recordings at random between training and test sets could put the same person in both sets.

## File layout

Each `sub-*/nirs/` directory contains one SNIRF recording, its acquisition JSON, channel and event tables, an optode table and a coordinate system JSON. The root event dictionary defines the trigger column. The [instrument notes](code/acquisition/README.md) explain how to count measurement pairs.

## Task and events

The label `tablesetting` denotes the paper's table-setting protocol, which included executing and observing actions before and after cycling or rest. The paper calls execution EXEC and observation OBS, with PRE and POST measurements around cycling (EXP) or rest (CTRL). The marker code alone cannot distinguish these conditions. The 528 events retain trigger code 1, with eight markers per recording and unspecified durations.

Onsets use the NIRx header sample numbers divided by the sampling frequency. The conversion notes report offsets of −16.8 to +20.7 seconds between the header and separate trigger files in 25 of 67 exports. The source does not resolve which timing is correct.

## Acquisition and conversion

The article names NIRx Medical Technologies, LLC and describes a NIRSport system with eight sources and eight detectors. The converter wrote NIRx Medizintechnik GmbH in the SNIRF manufacturer field. The selected measurement pairs use seven sources and eight detectors. Each of the 14 pairs contributes two continuous-wave amplitude channels at 760 and 850 nm, giving 28 channels per recording. Amplitude units are unspecified. The acquisition and stored sampling rate is 7.8125 Hz (rounded to 7.81 Hz in the paper).

The conversion used the NIRx channel mask and retained the original sampling without filtering or resampling. The SNIRF files use NaN for unavailable positions and the optode tables use n/a. The paper places the cap center at Cz and describes coverage of the left inferior frontal gyrus, premotor cortex, rostral inferior parietal lobule and superior parietal lobule. The conversion did not import coordinates from separate probe files.

## Quality report

The [quality summary](derivatives/neuralreport/summary.json) counts all 66 recordings (6.0857 hours). The light-tier [NeuralReport](derivatives/neuralreport/report.html) uses the first three recording labels for its detailed analysis. Subject counts in these reports refer to recording labels.

## Ethics

The article's Participants section states “The protocol was approved by the Ethics Committee of Guangzhou Sport University.”
