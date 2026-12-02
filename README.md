<h1 align="center">Compute ECG Artifact SSP Projectors</h1>

<p align="center">
  Computes SSP (signal-space projection) projectors for heartbeat (ECG) artifacts in continuous MEG/EEG data with MNE-Python.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.672"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.672-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Computes SSP (signal-space projection) projectors for heartbeat (ECG) artifacts in continuous MEG/EEG data with MNE-Python.**

Detects ECG events (heartbeats) in a continuous raw `.fif` recording and computes SSP projectors for them with `mne.preprocessing.compute_proj_ecg`: the data are epoched around the detected heartbeats, optionally averaged, and the projectors are derived from the ECG-locked response. The App then saves the projectors (`proj.fif`), a topomap of the projectors, ECG-evoked joint plots and an HTML report; `product.json` gives the number of projectors computed and shows the topomap. Use it to build ECG projectors to apply in later preprocessing. It needs a continuous raw `.fif` recording (`mne.io.read_raw_fif`; epoched files are not accepted) with an ECG channel, or MEG data from which MNE can reconstruct one, or a channel named by `ch_name`.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/projection` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.672](https://doi.org/10.25663/brainlife.app.672) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG recording (raw `.fif`) with an ECG channel, MEG channels from which an ECG signal can be reconstructed, or a channel named by `ch_name`. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/projection` (tag `proj-ecg`) | ECG SSP projectors (`proj.fif`). |
| `out_figs` | `generic/image/png` | Topomap of the ECG projectors (`ecg_projectors.png`) and ECG-evoked joint plots (`ecg_<i>.png`, one per channel type). |
| `out_report` | `report/html` | HTML report with the projectors and the ECG-evoked joint plots (`report.html`). |

<details>
<summary><b>Parameters</b> (20)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `tmin` | number | `required` | Start of the epochs around each detected ECG event, in seconds relative to the event. |
| `tmax` | number | `required` | End of the epochs around each detected ECG event, in seconds relative to the event. |
| `n_grad` | number | `required` | Number of SSP vectors for gradiometers. |
| `n_mag` | number | `required` | Number of SSP vectors for magnetometers. |
| `n_eeg` | number | `required` | Number of SSP vectors for EEG. |
| `l_freq` | number | `required` | Filter low cut-off frequency for the data channels, in Hz. |
| `h_freq` | number | `required` | Filter high cut-off frequency for the data channels, in Hz. |
| `average` | boolean | `required` | Compute the SSP vectors after averaging the ECG-locked epochs. |
| `filter_length` | string | `required` | Filter length used for the ECG channel and the data channels, as a duration string such as `10s`. |
| `ch_name` | string | `required` | Name of the channel used to detect ECG events. Blank (converted to `None`) uses the recording's ECG channel or, if it has none, an ECG signal reconstructed from the MEG channels (MEG data only). |
| `avg_ref` | boolean | `required` | Add an EEG average-reference projector. |
| `no_proj` | boolean | `required` | Exclude the SSP projectors already present in the input file. |
| `event_id` | number | `required` | Event ID assigned to the detected ECG events. |
| `ecg_l_freq` | number | `required` | Low cut-off frequency (Hz) of the band-pass applied to the ECG channel for event detection. |
| `ecg_h_freq` | number | `required` | High cut-off frequency (Hz) of the band-pass applied to the ECG channel for event detection. |
| `tstart` | number | `required` | Start the artifact detection after `tstart` seconds. |
| `qrs_threshold` | string | `required` | QRS detection threshold between 0 and 1, or `auto` to choose the threshold that yields a plausible heart rate (40-160 beats/min). Passed to MNE as given, without parsing: a number works only as a JSON number in `config.json`, a numeric string raises an error (see Limitations). |
| `filter_method` | enum | `required` | Filtering method: `fir` or `iir`. |
| `iir_params` | string | `required` | Parameters for IIR filtering, used only when `filter_method` is `iir`; blank (converted to `None`) uses MNE's default 4th-order Butterworth (see `mne.filter.construct_iir_filter()`). Passed to MNE as given, without parsing. |
| `meg` | enum | `required` | `separate` computes the MEG projectors for magnetometers and gradiometers separately; `combined` computes them jointly (requires `n_mag == n_grad`). |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.672](https://doi.org/10.25663/brainlife.app.672).
2. Select the input `mne`: a `neuro/meeg/mne/raw` dataset from your project (continuous data; epoched data are not accepted).
3. Adjust the ECG detection and SSP parameters if needed (the form is pre-filled with the registered values).
4. Press **Execute**.
5. The ECG projectors (`proj.fif`), the figures and the HTML report (`report.html`) are saved to your project.

### Locally

You need Singularity/Apptainer, which pulls the image `brainlifemeeg/mne:1.12.1` named in `main`.

1. Clone the App with its `brainlife_utils` submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/SSP-projectors-ECG.git
   cd SSP-projectors-ECG
   ```

2. Create a `config.json` with the input path and the parameters:

   ```bash
   cat > config.json <<'EOF'
   {
       "mne": "/path/to/sub-01_task-example_raw.fif",
       "tmin": -0.2,
       "tmax": 0.4,
       "n_grad": 2,
       "n_mag": 2,
       "n_eeg": 2,
       "l_freq": 1.0,
       "h_freq": 35.0,
       "average": true,
       "filter_length": "10s",
       "ch_name": "",
       "avg_ref": false,
       "no_proj": false,
       "event_id": 999,
       "ecg_l_freq": 5,
       "ecg_h_freq": 35,
       "tstart": 0.0,
       "qrs_threshold": "auto",
       "filter_method": "fir",
       "iir_params": "",
       "meg": "separate"
   }
   EOF
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The results are written to `out_dir/`, `out_figs/` and `out_report/`, and `product.json` is written to the current directory.

## Configuration Parameters

The input path is the config key `mne` (a raw `.fif` file); the other keys are the parameters below. `main.py` stops with a message in `product.json` if `mne` is missing, and reads every other key with `config[...]` and no fallback, so each of them must be present in `config.json` (a missing key raises a `KeyError`); a blank string (`""`) is converted to `None` before use. The brainlife.io form is pre-filled with registered values that are the same as in the `config.json` shipped with the App, except for `return_drop_log` (see below).

| key | type | default | description |
|---|---|---|---|
| `tmin` | number | `required` | Start of the epochs around each detected ECG event, in seconds relative to the event. |
| `tmax` | number | `required` | End of the epochs around each detected ECG event, in seconds relative to the event. |
| `n_grad` | number | `required` | Number of SSP vectors for gradiometers. |
| `n_mag` | number | `required` | Number of SSP vectors for magnetometers. |
| `n_eeg` | number | `required` | Number of SSP vectors for EEG. |
| `l_freq` | number | `required` | Filter low cut-off frequency for the data channels, in Hz. |
| `h_freq` | number | `required` | Filter high cut-off frequency for the data channels, in Hz. |
| `average` | boolean | `required` | Compute the SSP vectors after averaging the ECG-locked epochs. |
| `filter_length` | string | `required` | Filter length used for the ECG channel and the data channels, as a duration string such as `10s`. |
| `ch_name` | string | `required` | Name of the channel used to detect ECG events. Blank (converted to `None`) uses the recording's ECG channel or, if it has none, an ECG signal reconstructed from the MEG channels (MEG data only). |
| `avg_ref` | boolean | `required` | Add an EEG average-reference projector. |
| `no_proj` | boolean | `required` | Exclude the SSP projectors already present in the input file. |
| `event_id` | number | `required` | Event ID assigned to the detected ECG events. |
| `ecg_l_freq` | number | `required` | Low cut-off frequency (Hz) of the band-pass applied to the ECG channel for event detection. |
| `ecg_h_freq` | number | `required` | High cut-off frequency (Hz) of the band-pass applied to the ECG channel for event detection. |
| `tstart` | number | `required` | Start the artifact detection after `tstart` seconds. |
| `qrs_threshold` | string | `required` | QRS detection threshold between 0 and 1, or `auto` to choose the threshold that yields a plausible heart rate (40-160 beats/min). Passed to MNE as given, without parsing: a number works only as a JSON number in `config.json`, a numeric string raises an error (see Limitations). |
| `filter_method` | enum | `required` | Filtering method: `fir` or `iir`. |
| `iir_params` | string | `required` | Parameters for IIR filtering, used only when `filter_method` is `iir`; blank (converted to `None`) uses MNE's default 4th-order Butterworth (see `mne.filter.construct_iir_filter()`). Passed to MNE as given, without parsing. |
| `meg` | enum | `required` | `separate` computes the MEG projectors for magnetometers and gradiometers separately; `combined` computes them jointly (requires `n_mag == n_grad`). |

The `config.json` shipped with the App and the registration also carry `copy` and `return_drop_log`. `main.py` does not read them: it always passes `copy=True` and `return_drop_log=False`, so changing them has no effect. (The registration declares `return_drop_log` as `true`, the shipped `config.json` as `false`.)

## Technical Details

### Projector computation

`mne.preprocessing.compute_proj_ecg` filters the ECG channel (`ecg_l_freq` to `ecg_h_freq`) and detects the heartbeats with a QRS detector (`qrs_threshold`, starting at `tstart`), filters the data channels (`l_freq` to `h_freq`), cuts epochs from `tmin` to `tmax` around the events, averages them if `average` is true, and derives `n_grad`, `n_mag` and `n_eeg` SSP vectors from the result. `main.py` calls it with `copy=True`, `reject=None`, `flat=None`, `bads=[]` and `n_jobs=-1`, so the input data are not modified and no epoch rejection or additional bad channels are applied; the recording is loaded into memory by MNE. The projectors are written with `mne.write_proj`.

### Figures and report

- `out_figs/ecg_projectors.png` is the topomap of the computed projectors (`mne.viz.plot_projs_topomap`), also shown in `product.json`.
- `out_figs/ecg_<i>.png` are the joint plots (`Evoked.plot_joint`) of the average of `mne.preprocessing.create_ecg_epochs(raw)` baseline-corrected over the whole epoch. That call uses MNE's own defaults (ECG channel found automatically, 8-16 Hz band-pass, epochs from -0.5 to 0.5 s): the config keys above (`ch_name`, `ecg_l_freq`, `qrs_threshold`, `tmin`, ...) are not forwarded to it, so this evoked response is a visual check that need not be built from exactly the same events as the projectors.
- `out_report/report.html` is an `mne.Report` titled "SSP ECG Projectors" with the projectors (`Report.add_projs`) and the joint plots.

## Limitations

- The input must be continuous raw data read with `mne.io.read_raw_fif`; epoched `.fif` files are not accepted. With a blank `ch_name` and no ECG channel (type `ecg`) in the recording, MNE reconstructs an ECG signal from the magnetometers (or gradiometers); for EEG-only recordings without an ECG channel it raises an error, so name a channel in `ch_name`.
- `qrs_threshold` is registered as a string, so a value typed in the brainlife.io form reaches MNE as a string; any string other than `auto` (for example `0.5`) makes MNE raise `ValueError: threshold value must be "auto" or a float`. A numeric threshold can only be given as a JSON number in a hand-written `config.json`.
- The ECG-evoked joint plots are saved with `for i, fig in enumerate(plot_joint())`. MNE returns a list of figures only when the data have several channel types; with a single channel type (for example EEG-only data) it returns one figure and this loop raises a `TypeError`. The error occurs after `proj.fif` and `ecg_projectors.png` have been written but before the report and `product.json`, so such a run fails without a report. This is a code limitation that this README documents and does not fix.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Compute ECG Artifact SSP Projectors. brainlife.io App. [doi:10.25663/brainlife.app.672](https://doi.org/10.25663/brainlife.app.672)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Saeed Zahran (https://github.com/zahransa)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
