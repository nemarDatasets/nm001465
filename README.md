[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001465-blue)](https://doi.org/10.82901/nemar.nm001465)

# Replication Data for: Neural correlates of sexist-related criticism: Associations between perceptions of sexism and prefrontal activity

fNIRS prefrontal responses to sexist comments in gender-stereotype vignettes in adults (Neoh et al. 2023).

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.3390%2Fbrainsci13040529-blue)](https://doi.org/10.3390/brainsci13040529)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Sexism is a widespread form of gender discrimination which includes remarks based on gender stereotypes. However, little is known about the neural basis underlying the experience of sexist-related criticism and how perceptions of criticism and sexism influence these neural processes. The present [...]


## Citation and contact

Neoh, Michelle Jin Yee, Teng, Jia Hui, Esposito, Gianluca. "Replication Data for: Neural correlates of sexist-related criticism: Associations between perceptions of sexism and prefrontal activity". https://doi.org/10.21979/N9/C3JRXS. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source

- Repository: dataverse (dataverse:10.21979/n9/c3jrxs)
- Dataset DOI: https://doi.org/10.21979/n9/c3jrxs
- URL: https://doi.org/10.21979/N9/C3JRXS
- Creators (repository metadata): Neoh, Michelle Jin Yee; Teng, Jia Hui; Esposito, Gianluca
- Publication year: 2022
- Licence stated by the source: CC-BY-NC-4.0 (https://creativecommons.org/licenses/by-nc/4.0/legalcode)
- Associated paper: doi:10.3390/brainsci13040529 (Neural Processing of Sexist Comments: Associations between Perceptions of Sexism and Prefrontal Activity) [paper link (confirmed, reverse;title)]


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-NC-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study was approved by the Psychology Ethics Committee at the Nanyang Technological University (PSY-IRB-2020-007)..


## At a glance

- 66 participant(s); 131 SNIRF recording(s); task(s): vignettes; device (sidecar): NIRx NIRSport; sampling 7.8125 Hz (conversion is preserving BIDS structure; details in Conversion below).

## Contents of this copy

- Recordings converted: 131 of 132 selected (nirs files in the release); subjects: 66; total duration: 40.966 h.
- fNIRS recording files found by the census, by format: {'nirs': 132, 'nirx': 132, 'listing_copies': 2}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'avg': 250, 'dat': 250, 'evt': 250, 'hdr': 250, 'inf': 250, 'set': 250, 'tpl': 250, 'wl1': 250, 'wl2': 250, 'mat': 250, 'nosatflags_wl1': 133, 'nosatflags_wl2': 133, 'xlsx': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): vignettes.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (Homer .nirs d); raw CW intensity (NIRx .wl1/.wl2).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 5240}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 66 converted subjects. Columns group come from the source participants.tsv or the recording file headers (66 subjects).
- Labels are the release's subject codes; each participant has two sessions (folder suffix _1/_2).
- The group column is the code prefix (CF, CM, F, M). For the 58 analysed participants in the release's Dataset.xlsx, the F/M letter agrees with the Gender column (F = female, M = male); the meaning of the C prefix is not stated by the release.

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 131 of 131 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (a) MNI / template 3D.

## Events

- 0 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- The fNIRS files of this release carry no event markers. The fNIRS files carry no markers (.evt and .hdr markers are empty). The paper gives the timing (each vignette 50 s, then 10 s fixation and a rating); the vignette order and conditions per session are only in the release's Dataset.xlsx.

## Known gaps

- 1 source file(s) are unusable as released (no signal data, truncated or corrupt file; see the error list below) and are not included.
- Participant F84, session 1: the source file holds no samples and is not included..

## Source data, code and quality checks (version 1.0.2)

- upstream source (10.21979/n9/c3jrxs, not bundled here) one-command fNIRS processing (`python upstream source (10.21979/n9/c3jrxs, not bundled here) --config upstream source (10.21979/n9/c3jrxs, not bundled here) see upstream source (10.21979/n9/c3jrxs, not bundled here)
- upstream source (10.21979/n9/c3jrxs, not bundled here) unit check OK; channel layout CONSISTENT, 1 outlier recordings.

## Paper and verification

- Paper: Michelle Jin Yee Neoh (first author) (2023). Neural Processing of Sexist Comments: Associations between Perceptions of Sexism and Prefrontal Activity. Brain Sciences. https://doi.org/10.3390/brainsci13040529
- Association with this dataset: confirmed (data statement: DR-NTU 'Replication Data for' this study (same abstract, N = 67) / deposit ReferencesAndLinks https://doi.org/10.21979/n9/c3jrxs and doi 10.3390 [...]; N: 67 participants, 58 analysed / deposit 66 sub-* folders (F 27, CM 18, M 11, CF 10), 131 recordings (132 selected); task: vignettes with gender-stereotype comments / deposit TaskName vignettes; device: NIRx NIRSport, 760/850 nm, 7.81 Hz, 8 sources, 7 detectors, 20 channels / deposit NIRx NIRSport, 7.8125 Hz, 760/850; 8 sources, 7 detectors, 20 pairs; authors: Neoh MJY, Teng JH, Esposito G et al. (Brain Sciences) / deposit Authors: Neoh, Michelle Jin Yee; Teng, Jia Hui; Esposito, Gianluca).
- Checked against this deposit at commit c8b7b8b86dc2 (match in upstream source (10.21979/n9/c3jrxs, not bundled here) every fact with deposit value, paper value, verdict, quote and source/page in upstream source (10.21979/n9/c3jrxs, not bundled here)
- Agrees (5): device.wavelengths_nm (760, 850); device.sampling_rate_hz (7.81); placement.n_sources (8); placement.n_detectors (7); placement.n_channels (20).
- Filled in from the paper (3): Manufacturer = NIRx in *_nirs.json (131 files) (doi:10.3390/brainsci13040529, page 5, paragraph 23); ManufacturersModelName = NIRSport in *_nirs.json (131 files) (doi:10.3390/brainsci13040529, page 5, paragraph 23); EthicsApprovals = The study was approved by the Psychology Ethics Committee at the Nanyang Technological University (PSY-IRB-2020-007). in dataset_description.json (doi:10.3390/brainsci13040529, page 9, paragraph 53).
- Stated by the paper, not in the BIDS metadata of this deposit (documented in MATCH.md, not written into data or participant files) (6): placement.sd_distance_mm (<=30); placement.holder (NIRS cap); placement.regions (prefrontal cortex (left, right, anterior and posterior clusters)); participants.age_mean (22); participants.age_sd (2.3); participants.population (adults).
- Disagrees (1): participants.n: deposit 66, paper 67. The data were kept; see Known issues.
- Ethics (paper): "The study was approved by the Psychology Ethics Committee at the Nanyang Technological University (PSY-IRB-2020-007)." (doi:10.3390/brainsci13040529, page 9, paragraph 53); consent: "written informed consent was obtained from participants before completing the experiment.".

## Known issues

- Paper/report check, participants.n: the paper states 67 (doi:10.3390/brainsci13040529, page 5 ; page 6, paragraph 21); the deposited data show 66 (match note: 67 recorded; 58 analysed after quality checks; the release holds 66). The data were kept as released (raw data are the reference).

## Source files not included in this release
