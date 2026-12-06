[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000997-blue)](https://doi.org/10.82901/nemar.nm000997)

# Replication Data for: Parenting Stress Undermines Mother-Child Brain-to-Brain Synchrony: A Hyperscanning Study

NEMAR BIDS release of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Synchrony refers to the coordinated interplay of behavioural and physiolog- ical signals that reflect the bi-directional attunement of each partner to the other’s emotional state. In mother-child relationships, a synchronous pattern of interaction indicates parental sensitivity. Parenting stress [...]


## Citation and contact

Esposito, Gianluca, Gabrieli, Giulio, Azhari, Atiqah, Bizzego, Andrea. "Replication Data for: Parenting Stress Undermines Mother-Child Brain-to-Brain Synchrony: A Hyperscanning Study". https://doi.org/10.21979/N9/CTR0YX. This deposit is a signal-identical BIDS conversion of that release.

## Source

- Repository: dataverse (dataverse:10.21979/n9/ctr0yx)
- Dataset DOI: https://doi.org/10.21979/n9/ctr0yx
- URL: https://doi.org/10.21979/N9/CTR0YX
- Creators (repository metadata): Esposito, Gianluca; Gabrieli, Giulio; Azhari, Atiqah; Bizzego, Andrea
- Publication year: 2019
- Licence stated by the source: CC-BY-NC-4.0 (https://creativecommons.org/licenses/by-nc/4.0/legalcode)
- Associated paper: doi:10.1038/s41598-019-47810-4 (Parenting Stress Undermines Mother-Child Brain-to-Brain Synchrony: A Hyperscanning Study) [paper link (confirmed, repo;reverse;title)]


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-NC-4.0, matching the CC-BY-NC-4.0 license declared on DR-NTU record 10.21979/n9/ctr0yx.
- Ethics approvals recorded in dataset_description.json: All methods were performed in accordance with the relevant guidelines and regulations and the study was approved by the Institutional Review Board of Nanyang Technological University. (europepmc:PMC6684640 (doi:10.1038/s41598-019-47810-4)).


## At a glance

- 57 participant(s); 57 SNIRF recording(s); task(s): unknown; sampling 7.8125 Hz (conversion is signal-identical; details in Conversion below).

## Contents of this copy

- Recordings converted: 57 of 57 selected (nirs files in the release); subjects: 57; total duration: 3.458 h.
- fNIRS recording files found by the census, by format: {'nirs': 57, 'nirx': 44}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 733, 'dat': 468, 'jpg': 204, 'evt': 132, 'avg': 66, 'hdr': 66, 'inf': 66, 'set': 66, 'tpl': 66, 'wl1': 66, 'wl2': 66, 'nosatflags_wl1': 20, 'nosatflags_wl2': 20, 'csv': 4, 'mp4': 3, 'r': 1, 'png': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): unknown.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (Homer .nirs d); raw CW intensity (NIRx .wl1/.wl2).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 2280}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 57 converted subjects. The release has no per-subject demographic table, so only participant_id is given.
- Labels join the dyad folder number and the member number (Subject1/Subject2) of the release; each label is one person.

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 57 of 57 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (e) none.

## Events

- 0 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- The fNIRS files of this release carry no event markers.

