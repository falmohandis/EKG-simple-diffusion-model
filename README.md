# Stable Diffusion for Synthetic 12-Lead ECG Generation

This repository documents my work building an end-to-end pipeline for atrial fibrillation classification and synthetic ECG generation using short-term 12-lead ECG recordings.

The project started from the goal of exploring whether ECG-only models can classify atrial fibrillation, and whether demographic and clinical information can later be used to generate realistic synthetic ECG data for held-out patients. The broader objective is to compare model performance on real ECG signals versus generated ECG signals.

## Project Goals

The project is organized around the following goals:

1. Build an atrial fibrillation classifier using only ECG waveform data.
2. Develop a synthetic ECG generation model conditioned on demographic and clinical information.
3. Use the synthetic ECG model to generate ECG data for a held-out atrial fibrillation cohort.
4. Compare classifier performance on original ECG data versus generated ECG data.
5. Document the modeling process, analysis decisions, and future validation steps.

## Dataset

I used a public 12-lead ECG dataset containing more than 10,000 patient records. The dataset includes multiple rhythm labels and cardiovascular conditions. For this project, I focused on separating atrial fibrillation cases from non-atrial-fibrillation cases.

The available metadata included fields such as:

- Patient age
- Gender
- Rhythm label
- Beat or comorbidity labels
- Ventricular rate
- Atrial rate
- QRS duration
- QT interval
- Corrected QT interval
- Axis measurements
- QRS count
- Waveform onset and offset measurements

Because the ECG data contained 12 leads, the modeling approach needed to account for multiple waveform channels rather than treating the signal as a simple single-lead input.

## Data Preparation

The dataset was filtered into atrial fibrillation and non-atrial-fibrillation groups. I manually organized these records into separate local folders to support downstream training and testing workflows.

A portion of the atrial fibrillation data was reserved as a `holdout_AF` set. This holdout group was intended to be used later for evaluating how well synthetically generated ECGs could support atrial fibrillation classification.

## Atrial Fibrillation Classification Model

For the classification stage, I built a multi-head 1D convolutional neural network designed to process all 12 ECG leads in parallel.

The reasoning behind this architecture was that each ECG lead captures a different projection of cardiac electrical activity. Instead of reducing the data to a single lead, the model treats each lead as a separate signal stream and learns lead-specific waveform features before combining them for classification.

### Completed Work

- Loaded and processed 12-lead ECG waveform data.
- Split the data into atrial fibrillation and non-atrial-fibrillation groups.
- Reserved a holdout atrial fibrillation set for later synthetic ECG evaluation.
- Built a multi-head 1D CNN for ECG-only classification.
- Trained the model for a small number of epochs as an initial proof of concept.
- Produced promising early classification results despite limited training time.

### Manual Model

The main completed classifier was built manually with a fixed model architecture. This version successfully trained and produced useful early results, even though it was only run for a limited number of epochs due to hardware constraints.

### Automated Model Search

I also experimented with a more automated approach for selecting model parameters. This version was designed to test combinations of hyperparameters such as filter sizes and learning rates.

The search logic itself appeared to work, but the full search was too computationally expensive to complete reliably on my local machine. Because of this, the manual model became the primary working classifier.

## Synthetic ECG Generation Work

The synthetic ECG generation stage was more challenging because the selected dataset used 12-lead ECG recordings. This made the problem more complex than generating a single-lead ECG signal.

I explored the generation problem in two stages.

### Single-Lead Prototype

The first prototype simplified the task by using only Lead I. This was not meant to be the final model. Instead, it served as a sandbox for testing how ECG waveform data and demographic information could be passed through the same modeling pipeline.

This prototype included:

- A CNN pathway for ECG waveform data.
- Dense layers for demographic and clinical inputs.
- A combined model structure that could connect signal-based and metadata-based features.

One limitation of this prototype is that it relied on synthetic placeholder outputs rather than real test data. As a result, its evaluation metrics were not meaningful. However, it helped establish the basic structure for combining ECG data with demographic information.

### Multi-Lead Prototype

I then adapted the prototype to work with multiple ECG leads and added a train-test split. This version was closer to the intended final direction because it processed more than one lead and used real data splits.

Due to computational cost, I only trained this version briefly and stopped after processing a subset of the leads. The early outputs showed that the model could run, but the results were not yet sufficient to consider the synthetic generation task complete.

I was also concerned about possible data leakage, so this part of the project needs further review before being treated as a validated synthetic ECG generation workflow.

## Current Project Status

### Completed

- Dataset selection and initial preprocessing.
- AF versus non-AF filtering.
- Manual organization of ECG records into class-specific folders.
- Multi-head 1D CNN classifier for 12-lead ECG data.
- Initial classifier training and evaluation.
- Experimental hyperparameter-search framework.
- Single-lead synthetic generation prototype.
- Multi-lead synthetic generation prototype with train-test splitting.

### In Progress

- Finalizing the synthetic ECG generation model.
- Checking for and preventing data leakage.
- Scaling the multi-lead generation approach beyond the early prototype.
- Improving the conditioning strategy using demographic and clinical features.

## Next Steps

The next major task is to complete the third stage of the project: generating ECG data for the `holdout_AF` cohort using demographic and clinical information only.

Planned next steps:

1. Revisit the train-test split to ensure the holdout data is fully isolated.
2. Audit the synthetic generation workflow for data leakage.
3. Decide whether the final generator should use all 12 leads directly or a staged lead-wise generation strategy.
4. Replace prototype outputs with a validated synthetic ECG generation pipeline.
5. Generate ECG signals for the `holdout_AF` patients using only demographic and clinical metadata.
6. Run the existing AF classifier on both original and generated ECG data.
7. Compare classifier performance between real and synthetic ECG inputs.
8. Add an external validation script for reproducible evaluation.

## Technical Notes

- The classifier uses 1D convolution because ECG recordings are time-series signals.
- The 12 ECG leads can be treated similarly to channels, but lead-specific processing is useful because each lead contains distinct signal information.
- The synthetic generation pipeline needs careful validation because generated medical time-series data can easily appear plausible while still encoding leakage or unrealistic signal patterns.
- The current generation work should be treated as exploratory until the leakage concern is resolved and the holdout evaluation is completed.

## Repository Structure

The project work was developed across several Jupyter notebooks:

```text
.
├── task a- manually generate the model.ipynb
├── task a- algorithmically choose the best model.ipynb
├── task b single lead- synthetic demographics.ipynb
├── task b multiple leads- test data.ipynb
└── README.md
```

## Summary

This project currently includes a working ECG-only atrial fibrillation classifier and early prototypes for synthetic ECG generation. The classification model is the most mature part of the workflow. The synthetic ECG model is still under development, especially for the full 12-lead setting.

The immediate next milestone is to complete the synthetic generation workflow for the `holdout_AF` cohort and then compare AF classification performance on real versus generated ECG signals.
