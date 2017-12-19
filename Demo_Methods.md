# Demography Methods
## SFS Generation
Using the variants identified, we generated unfolded joint site frequency
spectra (2D SFS) for all 10 pairwise combinations of Choy, Molino, Pachon,
Rascon, and Tinaja. Individuals that were putative first-generation hybrids
were excluded. To reduce the effect of paralogous alignment from the ancient
teleost genome duplication, sites at 50% frequency in both populations were
masked from the demographic modeling analysis.

For each comaparison, the 2D SFS was generated using both variant and invariant
sites. For each site in the genome, a site was kept for the 2D SFS if it had
an unambiguous (homozygous) ancestral state, and complete data in the two
populations that were being compared. The White Long Fin sample was treated as
the ancestral state.

## Model Selection
A total of seven demographic models were fit to each 2D SFS to infer the timing
of population divergence, effective migration rates, and effective population
sizes. The seven models were derived from the demographic modeling analysis
reported by Tine et al. (2014). Briefly, the seven models are as follows: SI -
strict isolation, SC - secondary contact, IM - isolation with migration, AM -
ancestral migration, SC2M - secondary contact with two migration rates, IM2M -
isolation with two migration rates, and AM2M - ancestral migration with two
migration rates. Parameters and descriptions for each model are given in table
S_.

Each model was fit the full 2D SFS, including invariant sites. First, a random
starting point in the parameter space was chosen. An optimum was then found by
simulated annealing with a "hot" chain. The optimum was then used as a starting
point for a "cold" simulated annealing chain. That optimum was then used as a
starting point for Broyden-Fletcher-Goldfarb-Shanno (BFGS) optimization. The
process of hot-cold-BFGS optimization was repeated for 20 independent
replicates for each comparison.

For each replicate, Akaike Information Criterion (AIC) values were retained.
They were then converted into Akaike weights, and the model with the highest
average Akaike weight was chosen as the best fitting model.

The best-fitting demographic model for each comparison was then used to generate
estimates of the population parameters. Scaling from estimated parameters to
real-value paraemters was done assuming a mutation rate of 3e-9 per base pair,
an estimate derived from cichlids. The locus length for each comparison was
defined as the number of sites, including invariant sites, that were included
in the 2D SFS.

## Model Parameters
These tables list the parameters of interest in each demographic model. The
"theta" parameter that is estimated by dadi is not included in the table. Note
that the theta estimate is a locus estimate, similar to that of Hudson's ms
program.

### SI - Strict Isolation

| Parameter Name | Description                | Units   |
|----------------|----------------------------|---------|
| N1             | Ne of pop 1                | Nref    |
| N2             | Ne of pop 2                | Nref    |
| Ts             | Time from split to present | 2\*Nref |

### SC - Secondary Contact

| Parameter Name | Description                  | Units      |
|----------------|------------------------------|------------|
| N1             | Ne of pop 1                  | Nref       |
| N2             | Ne of pop 2                  | Nref       |
| m21            | Migration from pop 1 to 2    | 2\*Nref\*m |
| m12            | Migration from pop 2 to 1    | 2\*Nref\*m |
| Ts             | Time from split to contact   | 2*Nref     |
| Tsc            | Time from contact to present | 2\*Nref    |

### IM - Isolation With Migration

| Parameter Name | Description                | Units      |
|----------------|----------------------------|------------|
| N1             | Ne of pop 1                | Nref       |
| N2             | Ne of pop 2                | Nref       |
| m21            | Migration from pop 1 to 2  | 2\*Nref\*m |
| m12            | Migration from pop 2 to 1  | 2\*Nref\*m |
| Ts             | Time from split to present | 2\*Nref    |

### AM - Ancestral Migration

| Parameter Name | Description                              | Units      |
|----------------|------------------------------------------|------------|
| N1             | Ne of pop 1                              | Nref       |
| N2             | Ne of pop 2                              | Nref       |
| m21            | Migration from pop 1 to 2                | 2\*Nref\*m |
| m12            | Migration from pop 2 to 1                | 2\*Nref\*m |
| Tam            | Time from end of anc. migration to split | 2\*Nref    |
| Ts             | Time from split to present               | 2\*Nref    |

### SC2M - Secondary Contant, Two Migration Rates

| Parameter Name | Description                                    | Units      |
|----------------|------------------------------------------------|------------|
| N1             | Ne of pop 1                                    | Nref       |
| N2             | Ne of pop 2                                    | Nref       |
| m21            | Migration from pop 1 to 2                      | 2\*Nref\*m |
| m12            | Migration from pop 2 to 1                      | 2\*Nref\*m |
| mi21           | Migration from pop 1 to 2 in genomic "islands" | 2\*Nref\*m |
| mi12           | Migration from pop 2 to 1 in genomic "islands" | 2\*Nref\*m |
| Ts             | Time from split to contact                     | 2\*Nref    |
| Tsc            | Time from contact to present                   | 2\*Nref    |
| p              | Proportion of genome in "islands"              | 2\*Nref    |

### IM2M - Isolation With Two Migration Rates

| Parameter Name | Description                                    | Units      |
|----------------|------------------------------------------------|------------|
| N1             | Ne of pop 1                                    | Nref       |
| N2             | Ne of pop 2                                    | Nref       |
| m21            | Migration from pop 1 to 2                      | 2\*Nref\*m |
| m12            | Migration from pop 2 to 1                      | 2\*Nref\*m |
| mi21           | Migration from pop 1 to 2 in genomic "islands" | 2\*Nref\*m |
| mi12           | Migration from pop 2 to 1 in genomic "islands" | 2\*Nref\*m |
| Ts             | Time from split to present                     | 2\*Nref    |
| p              | Proportion of genome in "islands"              | 2\*Nref    |

### AM2M - Ancestral Migration With Two Migration Rates

| Parameter Name | Description                                    | Units      |
|----------------|------------------------------------------------|------------|
| N1             | Ne of pop 1                                    | Nref       |
| N2             | Ne of pop 2                                    | Nref       |
| m21            | Migration from pop 1 to 2                      | 2\*Nref\*m |
| m12            | Migration from pop 2 to 1                      | 2\*Nref\*m |
| mi21           | Migration from pop 1 to 2 in genomic "islands" | 2\*Nref\*m |
| mi12           | Migration from pop 2 to 1 in genomic "islands" | 2\*Nref\*m |
| Tam            | Time from end of anc. migration to split       | 2\*Nref    |
| Ts             | Time from split to present                     | 2\*Nref    |
| p              | Proportion of genome in "islands"              | 2\*Nref    |

## Step-by-Step Workflow
This section will describe the dadi modeling and data processing in detail.
Input files, scripts, and command lines will be included.

### SFS Generation
Use the `Demography/Scripts/Make_2DSFS.py` script to generate the 2D SFS input
files. The script takes the following arguments:

1. Gzipped VCF with invariant sites
2. Population 1 name
3. Populaiton 2 name

The gzipped VCF file is **massive** so it is not hosted on the GitHub repo. It
is located in the McGaugh MSI project space. This script takes a long time to
run, because it processes about 1 billion sites. The
`Demography/Scripts/Jobs/2DSFS.job` script will run on MSI and generate all 10
2D SFS files in parallel.

The 2D SFS files will be written in dadi-acceptable format. It will also
automatically exclude previously-identified hybrid individuals (`Rascon_6`,
`Tinaja_6`, and `Choy_14`) from the 2D SFS. The sites at 50% frequency in both
populations will be masked.

### Running Dadi Models
To run the dadi modeling, we will use the dadi package. It bundles all the
demographic model fitting, replication, and plotting into a single script.
### Model Selection
### Plotting
