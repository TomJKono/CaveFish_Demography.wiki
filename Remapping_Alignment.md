# Remapping Alignment Parameters and Handling
## Methods Overview
BWA was run with the MEM algorithm, with eight threads per alignment job. The
seed length was set to 12 bp, accounting for the slightly higher nucleotide
diversity in cave fish compared to humans (default 19bp). Forward and reverse
reads were handled as paired end, and unpaired reads were aligned as signle
end. BWA SAM output was cleaned of unmapped reads and split alignments, then
sorted, and written to disk as compressed BAM with SAMTools. Duplicates were
removed, and read groups were added with Picard MarkDuplicates prior to variant
calling with GATK HaplotypeCaller.

## Step-by-Step Workflow
1. Set paths in `Remapping/Scripts/Analysis/Make_Align_Jobs.sh`, and run it.
   Write the output into `Remapping/Scripts/Jobs/BWA_Remapping_Jobs.txt`. Be
   sure to create the output directory, too. The path to the output directory
   will be given in the bash script, called `${OUTDIR}`. Also note that this
   script requires bash 4.0 or later to run properly. Previous versions of bash
   do not understand associative arrays, which I use to associate sample names
   with read file paths. You can install it on OSX with `homebrew`.

   ```bash
   mkdir /output/directory
   vim Remapping/Scripts/Analysis/Make_Align_Jobs.sh
   bash Remapping/Scripts/Analysis/Make_Align_Jobs.sh \
       > Remapping/Scripts/Jobs/BWA_Remapping_Jobs.txt
   ```

   The commands that this script produces are somewhat complicated. The first
   part,

   ```bash
   (seqtk mergepe R1.fastq.gz R2.fastq.gz; gzip -cd Un.fastq.gz) |
   ```

   interleaves the forward and reverse reads with `seqtk`, then appends the
   unpaired reads as single-end reads. The combined reads are written to
   `STDOUT`, which is then piped to `bwa`:

   ```bash
   bwa mem -t 8 -k 12 -M -p ${REFBASE} - |
   ```

   which aligns the reads with 8 threads and a seed length of 12bp. `bwa` writes
   output to `STDOUT` which is piped to `samtools` for filtering and conversion
   to BAM. The `-F 260` removes reads that are unmapped and reads that are not
   in their primary alignment:

   ```bash
   samtools view -F 260 -hbu - |
   ```

   Finally, we sort the BAM and write it to the output directory:

   ```bash
   samtools sort -o /output/directory/Sample_Filtered_Sorted.bam -@ 8 -
   ```

2. Edit `Remapping/Scripts/Jobs/BWA_Align.job` to draw SUs from the correct
   account, and point to `Remapping/Scripts/Jobs/BWA_Remapping_Jobs.txt`. There
   are 68 samples (excluding the reference reads, which have to treated slightly
   differently), so we submit with a task array.

   ```bash
   vim Remapping/Scripts/Jobs/BWA_Align.job
   qsub -t 1-68 Remapping/Scripts/Jobs/BWA_Align.job
   ```

   Note that normally, we use `0` as the start for the `$PBS_ARRAYID` variable,
   but because it is being fed directly into a `sed` command, we have to start
   at `1`.

3. Next, index all the BAM files in the output directory. You can use `parallel`
   and `samtools` on Mesabi to do this:

   ```bash
   module load parallel
   module load samtools
   cd /output/directory
   find . -name '*.bam' | parallel samtools index
   ```

4. Next, use the `Remapping/Scripts/Jobs/Process_SAM.job` script to remove
   duplicate reads and add read groups. Be sure to make the necessary polished
   BAM output directory before submitting the job to the cluster. This is called
   `${OUTPUT_DIR}` in the script:

   ```bash
   mkdir /polished/output/dir
   vim Remapping/Scripts/Jobs/Process_SAM.job
   qsub -t 0-67 Remapping/Scripts/Jobs/Process_SAM.job
   ```

   Note that we use a different indexing here in the job array than in the BWA
   mapping step. This is because we are using bash array indices, which start
   at 0.

5. Note that indel realignment is no longer necessary, because the
   HaplotypeCaller will perform local realignment before outputting genotype
   likelihoods. Use the `Remapping/Scripts/Jobs/GATK_HaplotypeCaller.job` script
   to output `.g.vcf` files with genotype likelihoods for each site and each
   sample. Edit the paths, and submit. This script uses the `${PBS_ARRAYID}`
   variable for its task array, so we start the index at 0:

   ```bash
   vim Remapping/Scripts/Jobs/GATK_HaplotypeCaller.job
   qsub -t 0-67 Remapping/Scripts/Job/GATK_HaplotypeCaller.job
   ```

6. We split the genotyping step up by chromosome. It will finish faster, and
   reads on one chromosome do not help us call genotypes on other chromosomes.
   GATK can take an argument that is a list of intervals, one per line in a
   file. We separate each chromosome, and lump the unmapped chromosomes together
   into the same file. We then generate a file of files that lists the path to
   the separate intervals files. This lets us submit the genotyping jobs as a
   task array.

   ```bash
   cd /home/mcgaughs/shared/References/2017-09_Astyanax_mexicanus
   mkdir GATK_Regions/
   for i in {1..25}
      do sed "${i}q;d" All_Sequence_Names.txt > GATK_Regions/Chr_${i}.intervals
   done
   tail -n +26 All_Sequence_Names.txt > GATK_Regions/Chr_Un.intervals
   find /home/mcgaughs/shared/References/2017-09_Astyanax_mexicanus/GATK_Regions/ \
      -type f \
      | sort -V \
      > GATK_Regions.fof
   ```

7. Then, use the `Remapping/Scripts/Jobs/GATK_GenotypeGVCFs.job` script to call
   variants on the separate chromosomes. Note that this script also uses `sed`
   to read individual lines from a file, so we have to start the index at 1
   instead of 0:

   ```bash
   vim Remapping/Scripts/Jobs/GATK_GenotypeGVCFs.job
   qsub -t 1-26 Remapping/Scripts/Jobs/GATK_GenotypeGVCFs.job
   ```
