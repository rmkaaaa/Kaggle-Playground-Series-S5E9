# Song tempo

Estimate `BeatsPerMinute` from [Kaggle Playground S5E9](https://www.kaggle.com/competitions/playground-series-s5e9/data).

## Validation

A fixed 20% split (seed 42) is shared by all candidates. Classification splits preserve label proportions. Category codes use training levels only. The winning model is refit on all training rows. Model selection uses this same holdout, so the estimates may be optimistic.

The extended model adds `tempo_proxy=x.RhythmScore*x.Energy, vocal_energy=x.VocalContent*x.Energy` to the original predictors.

Git author and committer dates were reconstructed retrospectively to reflect a 2025 study schedule.
