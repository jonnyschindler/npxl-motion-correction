# Human Neuropixels Pipeline

- `lfp_motion_correction.ipynb` — estimates and corrects LFP-band motion, then cleans the signal.
- `npxl_unit_sorting.ipynb` — corrects AP-band motion using the LFP motion estimate and runs Kilosort4.

## Environment

```bash
conda env create -f environment.yml
conda activate ephys
```
