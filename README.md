# ECE285 HW3 — Denoising Diffusion Model on Histopathology Images

DDPM (ε-prediction U-Net, T = 1000, linear β schedule) trained from scratch on the
Histopathology collection (5,179 images) of the Kaggle `rushilprajapati/data-final` dataset at 64×64.

## Files
- `implement_diffusion.ipynb` — full code with text outputs (image outputs removed to keep the file small)
- `diffusion_results/hyperparameters.json` — all training settings
- `diffusion_results/batch_losses.csv`, `epoch_losses.csv` — training loss per step / per epoch
- `diffusion_results/metrics.csv` — Ignite FID (default 1000-d features) and IS every 100 epochs (2,000 samples)
- `diffusion_results/final_metrics.json` — final standard FID (2048-d pool features) and IS on 5,179 samples

## Final results (epoch 300, EMA weights, 1000-step DDPM sampling)
| Metric | Value |
|---|---|
| FID (2048-d) | 24.01 |
| Inception Score | 2.64 |

Intermediate checkpoints (Ignite default FID, 1000-d features; 2,000 samples):

| Epoch | FID (1000-d) | IS |
|---|---|---|
| 100 | 0.0245 | 2.14 |
| 200 | 0.0112 | 2.47 |
| 300 | 0.0101 | 2.61 |
