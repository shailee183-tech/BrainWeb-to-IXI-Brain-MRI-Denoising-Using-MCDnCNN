# Experiment 2 report — companion notes

The comprehensive academic report is provided as `Experiment_2_Comprehensive_Research_Report.docx`.

## Evidence and verification notes
- Aggregate IXI results are reproduced from the supplied result table.
- BrainWeb training configuration and model dimensions are taken from the experiment summary.
- The exact epoch-wise training curve, raw visual comparison PNG, model checkpoint, NPZ volumes, and original detailed 40-row CSV were not attached to the report inputs; they are explicitly identified as required source artifacts.
- Python/PyTorch versions and the exact noise-generation implementation details require verification from the original notebook.
- No subject-level values were invented and no synthetic MRI images are presented as experimental outputs.

## Key quantitative finding
All four aggregate metrics improve at 5%, 7%, and 9%. At 3%, SSIM improves but MSE, MAE and PSNR worsen. The largest PSNR gain is 5.147407 dB at 9%.
