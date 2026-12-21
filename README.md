[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001336-blue)](https://doi.org/10.82901/nemar.nm001336)

# SignEEG v1.0 : Multimodal Electroencephalography and Signature Database for Biometric Systems

## Overview

This BIDS raw EEG dataset (`DatasetType: raw`) contains 2047 raw `.edf` EEG recordings (totaling 49.59 h measured from EDF headers) across 76 BIDS subject labels (`sub-*`), converted from the public Zenodo v1 archive `SignEEGv1.0.zip` (`10.5281/zenodo.8332198`, CC-BY-4.0). Recordings were acquired with an Emotiv Insight headset while participants performed genuine signature (`task-genuine`) and signature forgery (`task-forged`) trials as described in the companion *Scientific Data* publication (`https://doi.org/10.1038/s41597-024-03546-z`).

## Subject Count and Label-Assignment Rule (70 Upstream Directories -> 76 BIDS Labels)

The upstream Zenodo archive `SignEEGv1.0.zip` organizes files into 70 signer directories (matching the 70 subjects summarized in the *Scientific Data* article), where each recording carries both a `SubjectID` (the participant wearing the EEG headset) and a `SignerID` (whose signature is drawn or imitated). During BIDS conversion, each recording was assigned to `sub-<SubjectID>` based on the EEG wearer's numeric `SubjectID`:
- When `SubjectID == SignerID`, the recording is stored under `sub-<SubjectID>` as `task-genuine`.
- When `SubjectID != SignerID`, the recording is stored under `sub-<SubjectID>` as `task-forged` with `acq-imitating<SignerID>`.
Across the 70 upstream signer directories, all 70 signers have `task-genuine` recordings (`55` also perform `task-forged` trials; `15` have `task-genuine` only), and `6` additional numeric `SubjectID` labels (`sub-000000000368539`, `sub-000000002886641`, `sub-002108410100015`, `sub-002108410100042`, `sub-002108410200036`, `sub-002108410300043`) appear exclusively as forgers (`task-forged`) within other signers' folders, producing `70 + 6 = 76` unique BIDS `sub-*` directories in `participants.tsv`.

## Recording Setup and Counts

- **Participants / BIDS subject directories:** 76 (`sub-*`)
- **Recordings:** 2047 continuous EDF recordings (49.59 h total)
- **Tasks:** `genuine` (participant's own signature), `forged` (imitating another signer's signature, denoted by `acq-imitating<SignerID>`)
- **Sampling Rate:** 128.0 Hz
- **Channel Counts:** 29 or 31 channels per recording (Emotiv Insight EDF exports; exact per-recording channel lists are given in `*_channels.tsv`)
- **Signal Preservation:** EDF signal payloads are preserved unmodified (no filtering, resampling, or channel removal); only EDF header dates and patient/recording ID fields were anonymized.

## Events

No `*_events.tsv` files are included in this release because each EDF file in the upstream archive represents a single genuine or forged signature trial without separate timestamped event-marker tables.

## File Layout and Derivatives

- `sub-<SubjectID>/`: per-subject directories containing `sub-<SubjectID>_scans.tsv` at subject root (76 files total) and `eeg/` subdirectories with `*_task-{genuine,forged}_*_eeg.edf`, `*_eeg.json`, and `*_channels.tsv`.
- Root metadata: `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, and `README`.
- `derivatives/neuralreport/`: 4-file automated BIDS quality-control summary (`README.md`, `dataset_description.json`, `report.html`, and `summary.json`) generated for the 2047 EEG recordings.

## Upstream Files Omitted from This Release

Non-EDF files from the upstream Zenodo archive remain at `https://doi.org/10.5281/zenodo.8332198` and are omitted from this raw EEG BIDS deposit: preprocessed `.mat` MATLAB structs, Wacom One `.csv` signature drawings, 2 `.m` MATLAB scripts, and 1 `.ced` montage file. No per-subject demographics were added beyond the numeric subject labels in `participants.tsv`.

## Citation, Licence, and Ethics

- **Authors:** Ashish Ranjan Mishra, Rakesh Kumar, Vibha Gupta, Sameer Prabhu, Richa Upadhyay, Prakash Chandra Chhipa, Sumit Rakesh, Hamam Mokayed, Das chakladar, Debashis, De, Kanjar, Marcus Liwicki, Foteini Simistira Liwicki, Rajkumar Saini
- **Source dataset:** *SignEEG v1.0 : Multimodal Electroencephalography and Signature Database for Biometric Systems*, Zenodo v1, https://doi.org/10.5281/zenodo.8332198 (`https://zenodo.org/records/8332198`).
- **Associated publication:** https://doi.org/10.1038/s41597-024-03546-z
- **Licence:** CC-BY-4.0 (matching the upstream Zenodo record; see `LICENSE`).
- **Ethics:** The ethical approval was obtained from the ethical review board - REC Sonbhadra, U.P., India, with reference number:72/13/REC/SONBH/2021.
