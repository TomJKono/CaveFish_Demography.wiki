# New Surface Fish Assembly
A new assembly of a surface fish genome was released in September 2017, through
NCBI's genome portal. We will use this reference for remapping.

## Data Location
The link for the data is ftp://ftp.ncbi.nlm.nih.gov/genomes/Astyanax_mexicanus/.
The data are housed at `/home/mcgaughs/shared/References/2017-09_Astyanax_mexicanus`
on MSI. The directory is organized in the following way:

- `/home/mcgaughs/shared/References/2017-09_Astyanax_mexicanus`: Root
    - `Separate_Chr/`: separate chromosomes, downloaded from NCBI
    - `BWA/`: BWA indices
    - `BLAST_db/`: Nucleotide BLAST database
    - `README_from_NCBI`: README file from NCBI
    - `README.md`: README file that describes the same info here, kept on MSI
    - `7994_ref_Astyanax_mexicanus-2.0_Complete.fa.gz`: Concatentated chromosomes
    - `7994_ref_Astyanax_mexicanus-2.0_Complete_gbID.fa.gz`: Reference with only the GenBank ID for sequence names
    - `ref_Astyanax_mexicanus-2.0_top_level.gff3.gz`: Stock GFF from NCBI
    - `ref_Astyanax_mexicanus-2.0_top_level_FixedNames.gff3.gz`: GFF with consistent naming. All are `NW_` names.

Note that the chromosome sequence names in the stock GFF from NCBI do not match
those in the FASTA. The chromosomes have both a `NC_` name and a `NW_` name. The
unmapped contigs only have a `NW_` name. Both names are given below.

| Chromosome | Name 1      | Name 2         |
|------------|-------------|----------------|
| 1          | NC_035897.1 | NW_019170535.1 |
| 2          | NC_035898.1 | NW_019170536.1 |
| 3          | NC_035899.1 | NW_019170537.1 |
| 4          | NC_035900.1 | NW_019170538.1 |
| 5          | NC_035901.1 | NW_019170539.1 |
| 6          | NC_035902.1 | NW_019170540.1 |
| 7          | NC_035903.1 | NW_019170541.1 |
| 8          | NC_035904.1 | NW_019170542.1 |
| 9          | NC_035905.1 | NW_019170543.1 |
| 10         | NC_035906.1 | NW_019170544.1 |
| 11         | NC_035907.1 | NW_019170545.1 |
| 12         | NC_035908.1 | NW_019170546.1 |
| 13         | NC_035909.1 | NW_019170547.1 |
| 14         | NC_035910.1 | NW_019170548.1 |
| 15         | NC_035911.1 | NW_019170549.1 |
| 16         | NC_035912.1 | NW_019170550.1 |
| 17         | NC_035913.1 | NW_019170551.1 |
| 18         | NC_035914.1 | NW_019170552.1 |
| 19         | NC_035915.1 | NW_019170553.1 |
| 20         | NC_035916.1 | NW_019170554.1 |
| 21         | NC_035917.1 | NW_019170555.1 |
| 22         | NC_035918.1 | NW_019170556.1 |
| 23         | NC_035919.1 | NW_019170557.1 |
| 24         | NC_035920.1 | NW_019170558.1 |
| 25         | NC_035921.1 | NW_019170559.1 |

## Data Download and Preliminary Processing
Download the data from the FTP server with `lftp` on MSI:

```bash
ssh lab
mkdir -p /home/mcgaughs/shared/References/2017-09_Astyanax_mexicanus
cd /home/mcgaughs/shared/References/2017-09_Astyanax_mexicanus
lftp ftp://ftp.ncbi.nlm.nih.gov/genomes/Astyanax_mexicanus/
mget CHR*/*.fa.gz
get GFF/ref_Astyanax_mexicanus-2.0_top_level.gff3.gz
```

This will download all the separate chromosome FASTA files. and the GFF. Move 
the FASTA files into a sub directory, and calculate MD5 values:

```bash
mkdir Separate_Chr/
mv *.fa.gz Separate_Chr/
cd Separate_Chr/
md5sum -b * > md5sums
```

We can then concatenate the chromosomes into a full reference:

```bash
cd /home/mcgaughs/shared/References/2017-09_Astyanax_mexicanus
for i in {1..25}
    do
    gzip -cd Separate_Chr/7994_ref_Astyanax_mexicanus-2.0_chr${i}.fa.gz \
        >> 7994_ref_Astyanax_mexicanus-2.0_Complete.fa
    done
gzip -cd Separate_Chr/7994_ref_Astyanax_mexicanus-2.0_chrUn.fa.gz \
    >> 7994_ref_Astyanax_mexicanus-2.0_Complete.fa
gzip 7994_ref_Astyanax_mexicanus-2.0_Complete.fa
```

Then, we want to synch up the assembly names with the GFF names. Because NCBI
has two different names for the chromosomes and scaffolds, we need to play some
`sed` tricks. The following command will replace the long sequence names of the
FASTA file with just the GenBank ID.

```bash
gzip -cd 7994_ref_Astyanax_mexicanus-2.0_Complete.fa.gz \
    | sed -E 's/.+\|(N._.+)\|.+$/>\1/g' \
    | gzip -c \
    > 7994_ref_Astyanax_mexicanus-2.0_Complete_gbID.fa.gz
```

We then use a `sed` script to replace the names of chromosomes 1-25 in the GFF.
They are given as `NC_` names in the GFF, and `NW_` names in the FASTA.

## BWA Indexing
The reference was indexed with BWA. The index files are available in the `BWA/`
subdirectory under the main reference directory.

```bash
/home/mcgaughs/shared/Software/bwa-0.7.16a/bwa index \
    -p BWA/7994_ref_Astyanax_mexicanus-2.0_Complete \
    7994_ref_Astyanax_mexicanus-2.0_Complete.fa.gz
```

## GFF Name Fixing
The GFF distributed with the reference assembly has different names for the
chromosomes than the sequence file. Use 
`Remapping/Scripts/Data_Handling/Rename_GFF_Contigs.sed` to make the names
consistent with the FASTA file:

```bash
cd /home/mcgaughs/shared/References/2017-09_Astyanax_mexicanus
gzip -cd ref_Astyanax_mexicanus-2.0_top_level.gff3.gz \
    | sed -f Rename_GFF_Contigs.sed \
    | gzip -c \
    > ref_Astyanax_mexicanus-2.0_top_level_FixedNames.gff3.gz
```

## BLAST Database Generation
The BLAST database was generated from the combined FASTA file that has only the
GenBank IDs as sequence names. Note that `makeblastdb` does not know how to read
gzipped FASTA, so we have to unzip it.

```bash
module load ncbi_blast+/2.6.0
mkdir BLAST_db/
gzip -cd 7994_ref_Astyanax_mexicanus-2.0_Complete_gbID.fa.gz \
    > 7994_ref_Astyanax_mexicanus-2.0_Complete_gbID.fa
makeblastdb \
    -in 7994_ref_Astyanax_mexicanus-2.0_Complete_gbID.fa \
    -dbtype nucl \
    -out BLAST_db/7994_ref_Astyanax_mexicanus-2.0_Complete_gbID
```
