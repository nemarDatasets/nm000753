# Effect of acute moderate-intensity exercise on the mirror neuron system: role of cardiovascular ﬁtness

This raw fNIRS subset contains 66 table-setting recordings from a 36-person study. The recordings form 32 provisional groups based on the original folder labels. One group may be a repeat. Participant-level analyses and train/test splits by person require confirmation from the study team.

## Source

Zebo Xu, Mendeley Data, version 1, DOI [10.17632/s8tp7d75dw.1](https://doi.org/10.17632/s8tp7d75dw.1). The source and this distribution use [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). See LICENSE for the terms.

Please cite the data release and [Xu et al. (2020), Frontiers in Psychology](https://doi.org/10.3389/fpsyg.2020.00312). The article links to this release in its data availability statement.

## Scope and participants

Mendeley version 1 contains 3,453 files with 807 distinct filenames. The same filenames occur in different directories. The original conversion used a flat collection with 67 wavelength pairs. One pair had NUL padding after 2,660 complete samples. This subset retains the 66 readable pairs out of 294 source .wl1 files. The other 228 .wl1 files, native exports, ancillary files and images are outside this distribution.

Both wavelength checksums together identify one source folder for each selected recording. Reading the header and wavelengths from that folder reproduces every sample in the 66 SNIRF signal matrices. Using the correct folder also resolves the apparent conflict between the header and trigger times in the flat collection.

We grouped recordings by the participant text in the source folder names after separating the acquisition prefix and condition. The text itself is omitted for privacy. The 32 rows in participants.tsv comprise 13 groups with one recording, 11 with two, three with three, three with four and two with five. One source label has an additional suffix and shares its base and condition with another recording. We retained it separately because the source does not establish whether this is a repeat. The subset does not cover all 36 study participants.

## File layout

The 46 session directories under `sub-*/ses-*/nirs/` each contain an optode table and coordinate system JSON. Each recording has a SNIRF file, acquisition JSON, channel table and event table. The [instrument notes](code/acquisition/README.md) explain how to count measurement pairs.

## Task and events

`task-tablesetting` denotes the table-setting protocol. The source folders distinguish exercise (`ses-exp`) from rest (`ses-ctrl`). Acquisition labels combine timing and action.

| Acquisition | Table-setting action | Timing relative to exercise or rest |
| --- | --- | --- |
| preexe | Execution | Before |
| preobs | Observation | Before |
| postexe | Execution | After |
| postobs | Observation | After |

The source uses 前 and 后 for before and after, and exe and obs for execution and observation. The 528 events retain trigger code 1 with unspecified duration. Condition labels describe whole recordings. For all eight events in each recording, the header sample number divided by 7.8125 Hz agrees with the trigger file in the same folder. This corrected 104 onsets across 13 recordings.

## Acquisition and conversion

The article names NIRx Medical Technologies, LLC and describes a NIRSport system with eight sources and eight detectors. The converter wrote NIRx Medizintechnik GmbH in the SNIRF manufacturer field. The selected measurement pairs use seven sources and eight detectors. Each of the 14 pairs contributes two continuous-wave amplitude channels at 760 and 850 nm, giving 28 channels per recording. Amplitude units are unspecified. The acquisition and stored sampling rate is 7.8125 Hz (rounded to 7.81 Hz in the paper).

The conversion used the NIRx channel mask and retained the original sampling without filtering or resampling. The SNIRF files use NaN for unavailable positions and the optode tables use n/a. The paper places the cap center at Cz and describes coverage of the left inferior frontal gyrus, premotor cortex, rostral inferior parietal lobule and superior parietal lobule. The conversion did not import coordinates from separate probe files.

In 19 of the 66 recordings, some amplitude values are missing and stored as NaN: 39,076 of 4,792,480 values (0.8%). Twelve channels in six recordings are entirely missing and marked `bad` in the channel tables. In `sub-029_ses-ctrl_task-tablesetting_acq-postobs`, the two channels of pair S3_D3 have 99.8% missing values and are marked `bad` as well. The quality report was generated before these two were marked. It is not known whether the gaps were already in the source files. Handle missing values before filtering.

## Quality report

The [quality summary](derivatives/neuralreport/summary.json) and [NeuralReport](derivatives/neuralreport/report.html) describe recording quality. The detailed light-tier analysis samples the first three groups. The full inventory spans 6.0857 hours. Counts of subjects refer to provisional groups.

## Ethics

The article's Participants section states “The protocol was approved by the Ethics Committee of Guangzhou Sport University.”
