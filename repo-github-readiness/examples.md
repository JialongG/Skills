# Examples: tone and structure

## README: weak vs strong

**Weak (generic, easy to generate, low signal):**

> This repository aims to leverage state-of-the-art techniques to revolutionize the pipeline.

**Strong (specific, verifiable):**

> Training entrypoint: `python scripts/train.py --config configs/default.yaml`. Expects MyData at `MYDATA_ROOT`. Weights are not included; see “Artifacts”.

## Comments: weak vs strong

**Weak:**

```python
# Loop over the batch
for x in loader:
    ...
```

**Strong:**

```python
# x: (B, 3, H, W) float32 in [0, 1] before normalize
for x in loader:
    ...
```

## Migration: hollow vs real

**Hollow:** add empty `src/pipeline/__init__.py` with no moved logic.

**Real:** move the training loop module from `notebooks/train.ipynb` into `src/myproject/train.py`, update `scripts/train.py` imports, and leave the notebook as a thin demo calling `myproject.train`.
