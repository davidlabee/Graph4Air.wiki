
# Outlier Detection and Handling

## Motivation

Mobile sensors occasionally record **extremely high NO₂ spikes**, e.g. passing behind a diesel truck or entering a tunnel. These spikes are not representative of spatial patterns and can **bias training**. Therefore, we aim to detect and filter such *local outliers*.

## Method

1. **Compute neighborhood mean**: For each node, get the mean NO₂ value of its 1-hop neighbors in the graph.
2. **Residual = actual - neighbor_mean**
3. **Compute MAD** (Median Absolute Deviation) of residuals
4. **Flag as outlier if**:

   $$
   |x_i - \text{median}| > k \times \text{MAD}
   $$

   where *k* is group-dependent (e.g., highways = 9, local roads = 5).
## Example

```python
if abs(x_i - median) > k * MAD:
    flag_as_outlier()
```

## Implementation

We detect outliers and remove them **only from training and testing labels**, not from the graph. This preserves connectivity.

```python
train_mask[outliers] = False
test_mask[outliers]  = False
```

## Next Steps

We will perform **ablation tests** to quantify performance improvement due to outlier removal.

## Literature

- Hampel (1974): MAD-based outlier detection
- Robust statistics in spatial data (Hubert et al., 2008)
