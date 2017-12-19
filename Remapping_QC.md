# Remapping Data Handling
Before we are ready to map reads to the reference genome, there are a few read
handling steps that need to be performed.

The directory that holds the data is `/panfs/roc/groups/14/mcgaughs/smcgaugh/Cavefish/Cavefish_Population_Genomics/Reads_ready_to_align/`.
They are organized into sub-directories based on their cave/stream of origin,
and samples are distinguished by a number.

The FASTQ files have been trimmed of adapter contamination, low-quality bases,
and filtered. The parameters for this QC are not yet known to me.

## Zipping Reads
The first thing to do is to gzip the reads. They take up a lot of space when
unzipped. The `Remapping/Scripts/Jobs/Zip_Reads.job` script will zip the
reads.

```bash
qsub Remapping/Scripts/Jobs/Zip_Reads.job
```

## FastQC Reports
Summaries of read quality and length were generated with FastQC.
