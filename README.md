[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001801-blue)](https://doi.org/10.82901/nemar.nm001801)

# EEG data for "Conversation electrified: ERP correlates of speech act recognition in underspecified utterances"

EEG from 42 participants who listened to short spoken dialogues in Dutch and judged which speech act the second speaker performed. The recordings are continuous and were converted from BrainVision files to BIDS.

## Source

- Dataset record: https://zenodo.org/records/13003 (DOI 10.5281/zenodo.13003, version 1)
- Paper: Gisladottir RS, Chwilla DJ, Levinson SC (2015). Conversation Electrified: ERP Correlates of Speech Act Recognition in Underspecified Utterances. PLoS ONE 10(3): e0120068. https://doi.org/10.1371/journal.pone.0120068
- Licence: CC-BY-4.0 (see `LICENSE`)

## Participants

The dataset holds 42 participants (`sub-001` to `sub-042`), with one recording each and 28.58 hours in total. The paper reports that 44 right-handed Dutch speakers were recruited and that EEG data from two were removed because of excessive artifacts. Individual age and sex are not in the source record, so `participants.tsv` lists only `participant_id`.

## Task and stimuli

The task label is `speechact`. The stimuli are auditory two-utterance dialogues in Dutch, reflecting informal conversations between friends or relatives. The paper describes 378 dialogues, built from 126 critical utterances that each appear in three contexts. The context utterance makes the critical (target) utterance an Answer, a Declination or a Pre-offer. Half of the target sentences start with "I have" (Set 1); the other half is more varied (Set 2).

Each participant heard 126 experimental dialogues, preceded by 18 practice items. After each dialogue the participant indicated with a mouse click whether the second speaker was answering, offering or declining. The audio files are not part of the source record or of this dataset.

## Recording

- Format: BrainVision (`.vhdr`, `.vmrk`, `.eeg`), 32-bit floating point; the source files hold 16-bit integers
- Channels: 36 (35 EEG and 1 vertical EOG electrode below the left eye), actiCap active electrodes
- Sampling rate: 500 Hz. Each recording duration is the number of samples per channel divided by 500, in seconds.
- Online reference: left mastoid
- Amplifier band: 10 s time constant (about 0.016 Hz) to 250 Hz, notch off

## Events

**Mapping rule:** `trial_type` is the source marker type and description, unchanged, and `value` is the number in that description. Source marker `S 11` is `Stimulus/S 11` with value 11, and `S240` is `Stimulus/S240` with value 240. The `.vmrk` files carry the same codes. Versions before 1.0.3 held recording-specific sequence numbers in `value` and in the `.vmrk` files (for example 64 for `S240` in one recording and 65 in another); these have been replaced by the source codes.

For example, in the first recording the old markers `S  2` and `S 64` correspond to source markers `S 11` and `S240`, respectively. The old numbers cannot be used as a common lookup table across recordings.

These codes are described in the source deposit:

| trial_type | value | Meaning |
|---|---|---|
| `Stimulus/S240` | 240 | Start of the target utterance |
| `Stimulus/S 11` | 11 | First word of the target utterance: Answer, Subset 1 |
| `Stimulus/S 21` | 21 | First word of the target utterance: Answer, Subset 2 |
| `Stimulus/S 31` | 31 | First word of the target utterance: Pre-offer, Subset 1 |
| `Stimulus/S 41` | 41 | First word of the target utterance: Pre-offer, Subset 2 |
| `Stimulus/S 51` | 51 | First word of the target utterance: Declination, Subset 1 |
| `Stimulus/S 61` | 61 | First word of the target utterance: Declination, Subset 2 |

The other codes in the recordings are not described in the source deposit. They are kept with their source numbers and left unmapped: 1, 12, 13, 14, 15, 16, 17, 22, 23, 24, 25, 26, 27, 28, 32, 33, 34, 35, 36, 37, 42, 43, 44, 45, 46, 47, 48, 52, 53, 54, 55, 56, 57, 62, 63, 64, 65, 66, 67, 68, 71, 72, 73, 74, 75, 76, 77, 81, 82, 83, 84, 85, 86, 87, 88, 91, 92, 93, 94, 95, 96, 97, 241, 242, 243, 244.

The deposit also supplies verb and final-word times per trial in separate text files. Those times are not included here. There are 66,972 events in total, and `*_events.json` lists every code.

## Files

- `sub-*/eeg/`: one BrainVision recording per participant with its `_eeg.json`, `_channels.tsv`, `_events.tsv` and `_events.json`
- `derivatives/neuralreport/`: automated quality-control summary (`README.md`, `dataset_description.json`, `report.html`, `summary.json`)

All 42 recordings of the source record were converted. The channel layout PDF, the marker workbook and the archive of marker times remain in the source record.

## Ethics

The paper states: "The study was approved by the Ethische Commissie Gedragswetenschappelijk Onderzoek at Radboud University Nijmegen. Participants gave written informed consent according to the Declaration of Helsinki prior to the study and were paid 8 Euro per hour for their participation."
