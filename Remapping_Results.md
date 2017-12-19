# Remapping Results
## Alignment Statistics
## Per-Contig Read Counts
Per-contig read counts were generated with `samtools view -c` for each contig,
for each sample. The file is located at 
`Remapping/Results/PerContig_Counts.txt.gz` in the repository. The script to
generate the values is `Remapping/Scripts/Analysis/PerContig_Read_Counts.sh`.

Note that the counts in this file include low `MAPQ` reads, which may be a
substantial portion of the mapped reads.

## Variants
