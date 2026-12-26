# aamodt_signal_diversity_morning_sleep

This BIDS derivative contains all 97 morning sleep EEG trials from 16 participants in the Figshare release. The authors re-referenced and filtered the signals before release. The study examined how EEG signal diversity varied with sleep stage and dream experience after a night of sleep deprivation.

## Source

[Figshare version 1](https://figshare.com/articles/dataset/aamodt_signal_diversity_morning_sleep/22085627/1) · DOI [10.6084/m9.figshare.22085627.v1](https://doi.org/10.6084/m9.figshare.22085627.v1)

The archive `Aamodt_morning_sleep.zip` contains the EDFs and four supporting files. Only the EDFs were converted. The three text files (`README.txt`, `ExperimentalDescription.txt`, `Records-README.txt`) and the trial table (`Records.csv`) remain available on Figshare. The table provides dream-experience codes and final sleep stages for each trial.

The authors recruited 17 participants and excluded one who could not sleep. The remaining 16 contributed 97 trials. Each trial ran from permission to fall asleep until an awakening for a dream report. The EDF headers give a total duration of 8.0264 hours, including the trailing silence described in `ExperimentalDescription.txt`. This duration measures recorded time, including padding and wakefulness.

## Recording inventory

All 97 recordings are EDF files with a matching EEG JSON sidecar and channel TSV. Every recording has 65 channels: 62 EEG channels, 2 EOG channels (`VEOGu`, `VEOGl`) and 1 EMG channel (`EMG1`, bipolar chin). Every recording has a sampling frequency of 1000.0 Hz and `RecordingType` `continuous`. There are no session labels. The task label `sleep` denotes the morning sleep trials. Run order follows the upstream case number within each subject: the first recording has no `run-` label and the following ones are `run-2`, `run-3` and so on.

| Subject | Recordings |
| --- | ---: |
| sub-00 | 7 |
| sub-01 | 7 |
| sub-02 | 11 |
| sub-03 | 6 |
| sub-04 | 6 |
| sub-05 | 6 |
| sub-06 | 6 |
| sub-07 | 6 |
| sub-08 | 4 |
| sub-09 | 6 |
| sub-10 | 5 |
| sub-11 | 7 |
| sub-12 | 8 |
| sub-14 | 6 |
| sub-15 | 2 |
| sub-16 | 4 |
| **Total** | **97** |

The per-recording channel TSVs and sidecars are uniform: each channel TSV contains 65 channel rows, and each sidecar reports `SamplingFrequency: 1000.0`, `EEGChannelCount: 62`, `EMGChannelCount: 1`, `EOGChannelCount: 2`, `ECGChannelCount: 0`, `MiscChannelCount: 0`, and `TriggerChannelCount: 0`. The channel TSV channel types are 62 `EEG`, 2 `EOG` and 1 `EMG` in every recording.

## Events, markers, and acquisition dates

No `*_events.tsv`, marker, or event files are included. The EDF+ annotation blocks contain only timekeeping information. The recording sidecars contain no event/marker fields and report zero trigger channels. The 16 subject-level `*_scans.tsv` files list every EDF and use `n/a` for `acq_time`; therefore no exact acquisition dates in `YYYY-MM-DDTHH:MM:SS` format are available in this release.

## Conversion and provenance

The upstream record describes its EDF files as re-referenced to a common average and zero-centred; their prefiltering fields state a fourth-order Butterworth high-pass filter at 0.1 Hz. The acquisition and released sampling rates are both 1000 Hz. This conversion applied no further filtering, resampling, or channel removal. Header date, patient, and recording fields were anonymised during conversion. The task label `sleep` comes from the upstream study description; it is not present in the source filenames. No per-subject demographics were inferred: `participants.tsv` contains only the subject labels, and `participants.json` describes that label field.

The recordings belong to the 2021 publication; the 2023 publication is listed by the upstream record as a related study and reports a separate set of sleep trials:

- Aamodt et al. (2021), “EEG Signal Diversity Varies With Sleep Stage and Aspects of Dream Experience,” *Frontiers in Psychology*, 12, 655884. [doi:10.3389/fpsyg.2021.655884](https://doi.org/10.3389/fpsyg.2021.655884)
- Aamodt et al. (2023), “EEG Lempel-Ziv complexity varies with sleep stage, but does not seem to track dream experience,” *Frontiers in Human Neuroscience*, 16. [doi:10.3389/fnhum.2022.987714](https://doi.org/10.3389/fnhum.2022.987714)

Ethics approval, quoted from Aamodt et al. (2021) and recorded in `dataset_description.json`: "The studies involving human participants were reviewed and approved by Regional Committees for Medical and Health Research Ethics - South East, Faculty of Medicine, University of Oslo (ref. 2018/1640). The patients/participants provided their written informed consent to participate in this study."

## Directory layout (excluding hidden files and directories)

```text
.
├── CHANGES
├── LICENSE
├── LICENSE.txt
├── README.md
├── dataset_description.json
├── participants.json
├── participants.tsv
├── derivatives/
│   └── neuralreport/
│       ├── README.md
│       ├── dataset_description.json
│       ├── report.html
│       └── summary.json
├── sub-00/
├── sub-01/
├── sub-02/
├── sub-03/
├── sub-04/
├── sub-05/
├── sub-06/
├── sub-07/
├── sub-08/
├── sub-09/
├── sub-10/
├── sub-11/
├── sub-12/
├── sub-14/
├── sub-15/
└── sub-16/
```

Each listed subject directory contains its matching `sub-XX_scans.tsv` and `eeg/` directory. Each `eeg/` directory contains the subject's `sub-XX_task-sleep[_run-N]_eeg.edf`, matching `.json` sidecar, and matching `_channels.tsv` file. There are no processing scripts or `sourcedata/` directories and no session directories. `derivatives/neuralreport/` contains the generated QC report and is not raw input data.

## Citation and license

Please cite the upstream data release and the associated publications listed above. This dataset is distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). `LICENSE` contains NEMAR’s publication text for this license. `LICENSE.txt` contains the [SPDX License List 3.27.0 text](https://github.com/spdx/license-list-data/blob/v3.27.0/text/CC-BY-4.0.txt) of the same license.
