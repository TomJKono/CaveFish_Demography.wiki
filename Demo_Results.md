# Demography Results
## Best-fitting Models
The best-fitting models for each population comparison is shown below. For each
comparison, the mean Akaike weight for each model is also given.

| Pop1   | Pop2   | Nsites    | Model | SI | SC   | IM | AM   | SC2M | IM2M | AM2M |
|--------|--------|-----------|-------|----|------|----|------|------|------|------|
| Choy   | Molino | 553281319 | IM2M  | 0  | 0    | 0  | 0    | 0.25 | 0.5  | 0.25 |
| Choy   | Pachon | 558724289 | SC2M  | 0  | 0.2  | 0  | 0    | 0.75 | 0.05 | 0    |
| Choy   | Rascon | 573799197 | SC2M  | 0  | 0    | 0  | 0    | 0.65 | 0.2  | 0.15 |
| Choy   | Tinaja | 564709163 | SC2M  | 0  | 0.05 | 0  | 0    | 0.6  | 0.25 | 0.1  |
| Molino | Pachon | 553224180 | SC2M  | 0  | 0    | 0  | 0.05 | 0.5  | 0.4  | 0.05 |
| Molino | Rascon | 567156811 | IM2M  | 0  | 0    | 0  | 0    | 0.4  | 0.5  | 0.1  |
| Molino | Tinaja | 558564755 | SC2M  | 0  | 0    | 0  | 0    | 0.65 | 0.2  | 0.15 |
| Pachon | Rascon | 574899931 | IM2M  | 0  | 0    | 0  | 0    | 0.2  | 0.7  | 0.1  |
| Pachon | Tinaja | 566920801 | SC2M  | 0  | 0    | 0  | 0    | 0.85 | 0.1  | 0.05 |
| Rascon | Tinaja | 582610235 | SC2M  | 0  | 0.1  | 0  | 0    | 0.65 | 0.25 | 0    |

Comparisons involving Molino have some multimodality, or cannot be as precicely
determined as other comparisons. This is not very surprising, because Molino
is a small population.

## Real Values for Parameter Estimates
Shown below are the estimates of *Ne* for each popuation, averaged across the
80 replicates of modeling for each population.

| Pop    | Mean *Ne* |
|--------|-----------|
| Choy   | 365153.43 |
| Molino | 11539.38  |
| Pachon | 34516.42  |
| Rascon | 268676.65 |
| Tinaja | 44730.76  |

Choy and Rascon are the largest populations. Pachon and Tinaja are very similar
in population size, and Molino is the smallest.

Shown below are mean split and secondary contact times (if applicable) for each
pair of populations.

| Pop1   | Pop2   | Model | MeanTs (Gen) | MeanTsc (Gen) |
|--------|--------|-------|--------------|---------------|
| Choy   | Molino | IM2M  | 336495.4845  | NA            |
| Choy   | Pachon | SC2M  | 307106.471   | 35635.75857   |
| Choy   | Rascon | SC2M  | 251342.7168  | 81459.21177   |
| Choy   | Tinaja | SC2M  | 220140.1268  | 75566.37913   |
| Molino | Pachon | SC2M  | 237036.4495  | 113662.1563   |
| Molino | Rascon | IM2M  | 1808207.174  | NA            |
| Molino | Tinaja | SC2M  | 322616.7438  | 127165.4658   |
| Pachon | Rascon | IM2M  | 1514160.979  | NA            |
| Pachon | Tinaja | SC2M  | 163930.4678  | 36120.12667   |
| Rascon | Tinaja | SC2M  | 216473.6793  | 13275.35675   |

The estimated split times for the IM2M models are **way** deeper than the split
times estimated by the SC2M models. Also, the IM2M mmodels only show up as the
best in comparison with Rascon. And not really by that large of a margin. Do
we want to use IM2M for these comparisons?

And finally, shown are the mean migration rate estimates and the proportion of
the genome in "islands" of low migration rate. Note that the migration rates are
reported as proportions of migrants per generation in the population.

| Pop1   | Pop2   | Model | MeanM21  | MeanM12  | MeanMi21 | MeanMi12 | MeanP       |
|--------|--------|-------|----------|----------|----------|----------|-------------|
| Choy   | Molino | IM2M  | 2.29E-05 | 3.02E-05 | 3.72E-06 | 5.43E-06 | 0.48220452  |
| Choy   | Pachon | SC2M  | 7.06E-05 | 3.13E-05 | 1.91E-06 | 8.32E-06 | 0.318066536 |
| Choy   | Rascon | SC2M  | 4.18E-05 | 5.55E-05 | 2.26E-06 | 1.14E-06 | 0.280335436 |
| Choy   | Tinaja | SC2M  | 4.02E-05 | 2.71E-05 | 1.05E-06 | 3.61E-06 | 0.426131433 |
| Molino | Pachon | SC2M  | 4.70E-05 | 4.04E-05 | 2.44E-06 | 1.72E-06 | 0.42230264  |
| Molino | Rascon | IM2M  | 5.20E-05 | 1.37E-05 | 2.33E-06 | 6.82E-07 | 0.598906745 |
| Molino | Tinaja | SC2M  | 5.49E-05 | 2.88E-05 | 1.13E-06 | 5.05E-06 | 0.391492594 |
| Pachon | Rascon | IM2M  | 9.85E-06 | 1.74E-05 | 6.66E-07 | 1.13E-06 | 0.64543904  |
| Pachon | Tinaja | SC2M  | 7.02E-05 | 1.07E-04 | 1.68E-06 | 8.71E-06 | 0.4104727   |
| Rascon | Tinaja | SC2M  | 7.12E-05 | 5.63E-05 | 4.50E-07 | 5.32E-06 | 0.372092938 |

## Plots
These values are easier to visualize in plots.

![Pop size estimates](Ne_Estimates.png)

![Split time estimates](Ts_Estimates.png)

![Migration rate estimates](M_Estimates.png)
