[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001115-blue)](https://doi.org/10.82901/nemar.nm001115)

# EEGET-RSOD (figshare:26943565)

## What this dataset is

EEGET-RSOD is a simultaneous electroencephalography (EEG) and eye-tracking dataset for remote sensing object detection. The upstream record describes it as follows: "We introduce the EEGET-RSOD, a simultaneous electroencephalography (EEG) and eye-tracking dataset for remote sensing object detection. This dataset contains EEG and eye-tracking data when 38 remote sensing experts located specific objects in 1,000 remote sensing images within a limited time frame. This task reflects the typical cognitive processes associated with human visual search and object identification in remote sensing imagery. To our knowledge, EEGET-RSOD is the first publicly available dataset to offer synchronized eye-tracking and EEG data for remote sensing images. We believe that this dataset can not only serve to improve the performance of machine learning models across a variety of tasks related to remote sensing interpretation, but will also contribute to advancing research in the broader areas, such as human visual attention and cognitive process of image at the level of brain activity and eye-movement."

This NEMAR deposit contains only the EEG part of that release: 38 subjects, 38 EDF+ EEG recordings (one per subject), 35 channels per recording, sampled at 500 Hz, with 24.34 hours in total, and one task. The eye-tracking recordings of the same sessions are not part of this deposit (see "What was left out").

## Source

- Upstream title: EEGET-RSOD
- Name of this dataset: `EEGET-RSOD (figshare:26943565)`, matching the upstream Figshare dataset title `EEGET-RSOD` with the standard NEMAR Figshare identifier suffix. Only the EEG recordings from version 2 (`10.6084/m9.figshare.26943565.v2`) are included in this BIDS conversion; the eye-tracking logs are omitted as documented below.
- Upstream record: Figshare, version 2, https://figshare.com/articles/dataset/EEGET-RSOD/26943565/2, doi:10.6084/m9.figshare.26943565.v2 (published 2025-09-14). This is the version converted here. Figshare later published version 3 (2026-10-14); its file list differs from version 2 only in `EEG_clean data.zip`, and `EEG.zip`, the only upstream file converted here, has the same size and MD5 checksum in both versions.
- Associated paper: Bing He, Hongqiang Zhang, Tong Qin, Bowen Shi, Qiao Wang and Weihua Dong, "A simultaneous EEG and eye-tracking dataset for remote sensing object detection", Scientific Data 12 (2025), https://doi.org/10.1038/s41597-025-04995-w. The authors listed in `dataset_description.json` are the six authors of this paper; the Figshare record itself lists a single creator, "ICE HE".
- Please cite both the Figshare record (doi:10.6084/m9.figshare.26943565.v2) and the paper.

## Participants and recordings

- The tree has 38 participants (`sub-01` to `sub-38`) and 38 recordings, one session each, so there are no `ses-` or `run-` labels. Each participant has one label and one recording.
- The paper says that 40 participants took part (17 males and 23 females, mean age 22.5 years, according to its text). Two of them, `D01` and `D02`, were excluded by the authors because the effective sampling rate of their eye-tracking data (75.12% and 66.72%) was below the threshold; the paper states that they "were therefore excluded from the dataset". The upstream release, like this deposit, holds the other 38 participants.
- `participants.tsv` lists sex, age and educational level of the 38 participants as given in Table 1 of the paper (17 males, 21 females; ages 18 to 27 years, mean 22.5; 23 master's and 15 undergraduate students). The column `occupation` is the same for everyone because the paper defines all participants as experts for remote sensing object detection: they had completed remote sensing courses and passed an image interpretation test with more than 90% accuracy. The paper's text (17 males, 23 females among 40) and the sex column of its Table 1 (18 males, 22 females among 40) do not agree with each other; this deposit follows Table 1 for the 38 participants it contains.
- The recordings last between 33.7 and 52.5 minutes (87,623 seconds in total, 24.34 hours), as written in the EDF+ headers. Each recording was counted once.

## Task label

- `task-objectdetection`: the remote sensing object detection task of the paper. According to the paper, participants first completed a 13-point eye-tracking calibration and a keypress training with three test images, then viewed five blocks of 100 remote sensing images. Each image was shown for 3,000 ms and a grayscale image for 500 ms was shown between images. Participants were instructed to search for and fixate on all airplanes in each image and could rest between blocks. The paper also says that the whole release contains 1,000 remote sensing images; the images are not part of this deposit.

## What the recordings contain

- Device and montage as given in the paper: Neuroelectrics Enobio 32 (named "NE Enobio 32" in the paper), 32 conductive silver chloride gel electrodes placed according to the international 10-20 system, reference electrode at the right mastoid, sampling rate 500 Hz, electrode impedance below 5 kOhm. The 32 EEG channels are named in `channels.tsv`.
- Each EDF+ file has 35 signal channels and an EDF+ annotation channel: the 32 EEG channels (unit microvolt, as written in the EDF header) and three accelerometer channels `X`, `Y`, `Z`, typed `MISC` in `channels.tsv`, with the unit `mm/s2` that the EDF header gives. All 35 channels have a sampling rate of 500 Hz. No channel is flat or unused in any recording, so none is marked bad.
- Filtering: the EDF header of every EEG channel carries the prefilter text `HP:0.1Hz`, which is recorded as `SoftwareFilters` in the `*_eeg.json` files (the source does not say whether amplifier or software applies it). The paper does not describe any other filter applied during acquisition. In 837 of the 1,216 EEG channel recordings (32 channels times 38 participants) the prefilter text is `HP:0.1Hz Clipped`; the paper does not explain the word "Clipped". These files are the raw recordings of `EEG.zip`: the dataset is `DatasetType` raw. Upstream's preprocessed version (`EEG_clean data.zip`: 0.1 Hz high-pass, 80 Hz low-pass, 50 Hz notch filter, average reference, independent component analysis with manual removal of eye-movement artifacts) is not part of this deposit. Nothing was filtered, re-referenced, resampled or rescaled during conversion.
- Comparison with the upstream files: for all 38 recordings, the signal header (channel labels, units, prefilter fields, sample counts) and all data records are byte-identical to the corresponding file in `EEG.zip`. The only bytes that differ are in the recording identification and start date/time fields of the 256-byte main header, described next.

## What was changed in the headers

- The upstream EDF+ headers contain the real recording dates (all in June 2022; the recording identification field reads "Startdate" followed by the day, month and year of the session, and the start date/time fields hold the same date and the clock time). In this deposit these fields were reset: the recording identification reads `Startdate X X X X`, the start date is `01.01.85` and the start time `00.00.00`. The `acq_time` column of every `*_scans.tsv` is `n/a`. The patient identification field already read `X X X X` upstream.
- The EEG markers keep their onsets relative to the start of each recording; they carry no calendar dates.

## Events

- Each `*_events.tsv` lists the markers stored in the recording's own EDF+ annotation channel, in the order recorded: 845 markers in total (73 `Trigger#1`, 102 `Trigger#2`, 237 `Trigger#3`, 189 `Trigger#4`, 244 `Trigger#5`), between 14 and 29 per recording. `trial_type` is the annotation text exactly as recorded, `value` is the number in it, and `sample` is the onset times 500.
- The markers are keyboard inputs: the paper says that eye-tracking and EEG acquisition software both recorded the participant's key presses so that the two recordings could be aligned. The upstream eye-tracking logs name the keys `NumPad3`, `NumPad4` and `NumPad5` in messages whose times coincide with the markers `Trigger#3`, `Trigger#4` and `Trigger#5` (paired by time for 36 of the 38 participants after fitting one clock offset per participant: every one of the 422 markers that coincided with a logged key press carried the same number as the key; for the other two participants the eye-tracking logs hold only one and three such messages, too few to pair). The paper describes key presses at the start and end of blocks (it names the keys 1 and 3) but does not say what each of the five recorded markers stands for; `Trigger#1` and `Trigger#2` occur only before the first `Trigger#3` of a recording and have no counterpart in the eye-tracking logs. `events.json` therefore describes the markers only as far as these sources document them and does not give them block or stimulus meanings.
- The times of the individual stimulus images exist only in the upstream eye-tracking logs, which are not part of this deposit, so there are no stimulus events here.

## What was left out

The upstream record has nine files. Only `EEG.zip` (38 raw EDF+ recordings) was converted. Not converted and not part of this deposit: the 38 eye-tracking logs (`ET.zip`, SMI RED250 eye tracker at 250 Hz, text files with gaze, pupil, fixation, saccade and blink data) and `ET_clip.zip` (a second eye-tracking archive that the paper does not describe), the preprocessed EEG (`EEG_clean data.zip`), the gaze heatmaps (`Heatmap.zip`), the 1,000 stimulus images (`Stimuli.zip`), the object label files (`label.zip`), the time-synchronisation table (`Time Synchronization Data.xlsx`) and the PDF of the paper. They remain available from the Figshare record above. The eye-tracking logs were not converted because the header of every log carries a free-text description field, filled in for all 38 participants, and the recording date; converting them would first require anonymising those fields. Because the eye-tracking data are not in the tree, the hours stated here count the EEG recordings only and nothing is counted twice.

## Other files in this tree

- `derivatives/neuralreport/` holds an automated signal-quality summary generated with NeuralReport on 2026-12-25. It read all 38 recordings (35 channels, 500 Hz, 24.34 hours) and found no corrupt, all-NaN or flat recording. Its event summary (78 events: 3 of type Eeg and 75 of type Stimulus) covers only the first three participants, because the report ran in its light tier; the complete set of 845 markers is in the `*_events.tsv` files.

## Privacy check

- On 2026-12-25 the main header and every EDF+ annotation of all 38 recordings at this revision were read in full. Every patient field reads `X X X X`, every recording field reads `Startdate X X X X`, every start date is `01.01.85`, and the 845 annotation texts are only `Trigger#1` to `Trigger#5`. No name or other identifier was found. This check covers the annotations that the platform's automatic identifier screen did not finish reading because of its read limit.
- The original source files are not part of this dataset; they are available from the Figshare record above.

## Licence

- Licence: CC-BY-4.0. The DataCite record of doi:10.6084/m9.figshare.26943565.v2 gives the rights as "Creative Commons Attribution 4.0 International" (identifier `cc-by-4.0`); the licence field of the Figshare API is empty for this record. The associated paper is published under CC BY-NC-ND 4.0, which applies to the article and not to the dataset.

## Ethics

- Quoted from the Participants section of the paper (https://doi.org/10.1038/s41597-025-04995-w): "This study was approved by the Ethics Committee of Beijing Normal University (No: 20221024111)." The same sentence is the value of `EthicsApprovals` in `dataset_description.json`.

## File Organization

- Root files: `.bidsignore`, `.gitattributes`, `.gitignore`, `CHANGES`, `LICENSE`, `README.md`, `dataset_description.json`, `participants.json`, and `participants.tsv`
- `.github/workflows/`: `bids-validation.yml` and `pr-merge.yml` and `version-check.yml`
- `.nemar/metadata.json`: NEMAR repository metadata
- `sub-01/` through `sub-38/`: each contains one `sub-NN_scans.tsv` and an `eeg/` directory with one EDF+ recording (`sub-NN_task-objectdetection_eeg.edf`) and its BIDS sidecars (`*_eeg.json`, `*_channels.tsv`, `*_events.json`, and `*_events.tsv`)
- `derivatives/neuralreport/`: `README.md`, `dataset_description.json`, `report.html`, and `summary.json` NeuralReport QC outputs shipped with this release
