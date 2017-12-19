# Remapping Data Description
Here are some descriptors of the sample and the data quality.

## Sample Size, Coverage, Diversity
These are results from mapping the samples against the v1 reference. Not all
samples have been mapped to the v1 reference.

| Population            | N    |  Aligned Coverage   | Mean π | Stdev  |
|-----------------------|------|---------------------|--------|--------|
| Pachón - Cave         | 10\* | 9.94 (7.65, 17.74)  | 0.0012 | 0.0002 |
| Tinaja - Cave         | 10   | 10.05 (7.27, 12.35) | 0.0016 | 0.0004 |
| Rascon - Surface      | 8    | 10.90 (8.63, 13.15) | 0.0030 | 0.0003 |
| Molino - Cave         | 9    | 9.39 (7.47, 12.32)  | 0.0007 | 3e-04  |
| Río Choy - Surface    | 9    | 9.27 (8.38, 10.26)  | 0.0046 | 0.0004 |
| Chica - Pool 1        | 14   | ?                   | ?      | ?      |
| Chica - Pool 5        | 5    | ?                   | ?      | ?      |
| *A. aeneus*           | 2    | ?                   | ?      | ?      |
| *A. mexicanus* \*\*   | 1    | ?                   | ?      | ?      |
| White Long Fin \*\*\* | 1    | ?                   | ?      | ?      |

\*: Including v1 reference data.

\*\*: From Texas. Within Molino-Choy clade

\*\*\*: Have a *de novo* SOAP assembly, can try to use as mapping target

## Per-sample Mapped Coverage
These values are from mapping against the v1 assembly. They may not be
representative of what the v2 assembly will yield, but it is a good place to
start.

| Sample                     | Merged Cov | Deduped Cov | Prop Dup Reads |
|----------------------------|------------|-------------|----------------|
| Choy1                      | 9.19       | 8.80        | 0.042          |
| Choy5                      | 9.95       | 9.56        | 0.039          |
| Choy6                      | 8.38       | 8.01        | 0.044          |
| Choy9                      | 9.14       | 8.76        | 0.042          |
| Choy10                     | 8.82       | 8.49        | 0.037          |
| Choy11                     | 9.41       | 9.00        | 0.044          |
| Choy12                     | 9.42       | 9.03        | 0.041          |
| Choy13                     | 10.26      | 9.80        | 0.045          |
| Choy14                     | 8.88       | 8.51        | 0.042          |
| Molino2a                   | 10.13      | 9.50        | 0.062          |
| Molino7a                   | 9.67       | 9.17        | 0.052          |
| Molino9b                   | 9.35       | 8.86        | 0.052          |
| Molino10b                  | 10.74      | 10.13       | 0.057          |
| Molino11a                  | 8.04       | 7.59        | 0.056          |
| Molino12a                  | 9.24       | 8.70        | 0.058          |
| Molino13b                  | 12.32      | 11.51       | 0.066          |
| Molino14a                  | 7.47       | 7.06        | 0.055          |
| Molino15b                  | 7.52       | 7.12        | 0.053          |
| Pach3                      | 11.78      | 11.28       | 0.042          |
| Pach7                      | 8.60       | 8.25        | 0.041          |
| Pach8                      | 9.37       | 8.98        | 0.042          |
| Pach9                      | 8.64       | 8.28        | 0.042          |
| Pach11                     | 7.98       | 7.66        | 0.040          |
| Pach12                     | 9.76       | 9.32        | 0.045          |
| Pach14                     | 7.65       | 7.34        | 0.041          |
| Pach15                     | 9.86       | 9.46        | 0.041          |
| Pach17                     | 8.04       | 7.71        | 0.041          |
| Pach_Ref                   | 17.74      | 13.36       | 0.247          |
| Rascon2                    | 13.15      | 12.59       | 0.043          |
| Rascon4                    | 12.47      | 11.92       | 0.044          |
| Rascon6                    | 10.06      | 9.61        | 0.045          |
| Rascon8                    | 8.63       | 8.28        | 0.041          |
| Rascon13                   | 10.51      | 10.05       | 0.044          |
| Rascon15                   | 10.60      | 10.11       | 0.046          |
| TinajaB                    | 11.84      | 11.22       | 0.052          |
| TinajaC                    | 10.96      | 10.39       | 0.052          |
| TinajaD                    | 8.56       | 8.15        | 0.048          |
| TinajaE                    | 10.63      | 10.10       | 0.050          |
| Tinaja2                    | 8.42       | 8.01        | 0.049          |
| Tinaja3                    | 9.41       | 8.94        | 0.050          |
| Tinaja5                    | 7.27       | 6.93        | 0.047          |
| Tinaja6                    | 9.88       | 9.38        | 0.051          |
| Tinaja11                   | 11.21      | 10.64       | 0.051          |
| Tinaja12                   | 12.35      | 11.70       | 0.053          |
| *A. aeneus*: Surface       | 9.61       | 9.06        | 0.057          |
| *A. aeneus*: Granadas cave | 9.23       | 8.78        | 0.049          |
| *A mexicanus*: Surface\*   | 47.68      | 42.85       | 0.101          |
| HiSeq 2000 median          | 9.42       | 9.02        | 0.046          |
| HiSeq 2000 mean            | 9.83       | 9.28        | 0.052          |

\*: This sample was sequenced on a HiSeq2500.
