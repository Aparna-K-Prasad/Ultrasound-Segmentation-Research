# Dataset Splits

This directory documents reproducible training,
validation and testing partitions.

## Objectives

- Maintain consistent splits across comparable experiments.
- Prevent data leakage.
- Enable fair model comparison.
- Preserve reproducibility.

## Splitting Protocol

Official dataset partitions will be used wherever available.

When official partitions are unavailable, a documented
splitting strategy will be established.

Patient-level splitting will be preferred over image-level
splitting whenever patient identifiers are available.

## Split Documentation

Each split record will include:

- Dataset name and version
- Split identifier
- Random seed
- Splitting methodology
- Training sample count
- Validation sample count
- Testing sample count
- Data leakage verification

## Important

Data augmentation must be performed after dataset splitting.

Test data must not be used for training, hyperparameter
selection or model selection.

Only permitted, non-sensitive split identifiers will
be stored in this repository.

## Status

Dataset partitions have not yet been finalized.
