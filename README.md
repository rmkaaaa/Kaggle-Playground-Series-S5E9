# Song tempo

Estimate `BeatsPerMinute` from [Kaggle Playground S5E9](https://www.kaggle.com/competitions/playground-series-s5e9/data).

## Validation

A fixed 20% split (seed 42) is shared by all candidates. Classification splits preserve label proportions. Category codes use training levels only. The winning model is refit on all training rows. Model selection uses this same holdout, so the estimates may be optimistic.

The extended model adds `tempo_proxy=x.RhythmScore*x.Energy, vocal_energy=x.VocalContent*x.Energy` to the original predictors.

| Model | RMSE |
|---|---:|
| constant | 26.4453571 |
| tree | 26.4464492 |
| boost | 26.4411110 |
| extended | 26.4405363 |

The gain over the mean is under 0.01 BPM. More splits are needed before attributing it to rhythm or energy.

## Reproduce

Place the CSV files listed in inputs.sha256 under `data/`. From the repository root, use Python 3.12 in a fresh virtual environment.

```sh
python -m pip install -r requirements.txt
shasum -a 256 -c inputs.sha256
OMP_NUM_THREADS=2 OPENBLAS_NUM_THREADS=1 python train.py
python -m unittest
```

The local submission.csv stays outside Git. No leaderboard submission is included.

Git author and committer dates were reconstructed retrospectively to reflect a 2025 study schedule.
