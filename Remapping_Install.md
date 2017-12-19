# Remapping Software Installation
Software installation for re-mapping to the surface fish genome assembly. All
software is installed to the `/home/mcgaughs/shared/Software` directory.
Executable files are located in `/home/mcgaughs/shared/Software/bin`. Add this
directory to your `$PATH`.

## BWA
Download the latest version of BWA, extract it, and build it with `make`:

```bash
wget https://github.com/lh3/bwa/releases/download/v0.7.16/bwa-0.7.16a.tar.bz2
tar -xvjf bwa-0.7.16a.tar.bz2
cd bwa-0.7.16a
make
```

## SAMTools
Download the latest release of SAMTools, extract, and build. Note that the
`zlib` and the `xz-utils` modules need to be loaded before building and running
this version of samtools:

```bash
module load zlib/1.2.8
module load xz-utils/5.2.2_intel2015update3
wget https://github.com/samtools/samtools/releases/download/1.6/samtools-1.6.tar.bz2
tar -xvjf samtools-1.6.tar.bz2
cd samtools-1.6
./configure --prefix=/home/mcgaughs/shared/Software
make
make install
```

## Picard Tools
Picard can just be downloaded from the Broad Institute web site, and renamed to
a meaningful name:

```bash
wget https://github.com/broadinstitute/picard/releases/download/2.13.2/picard.jar
mv picard.jar Picard_Tools_2.13.2.jar
```

## GATK
The GATK can be downloaded from the Broad Institute site, and moved to MSI,
then extracted:

```bash
wget https://software.broadinstitute.org/gatk/download/auth?package=GATK -O GATK-3.8.0.tar.bz2
tar -xvjf GATK-3.8.0.tar.bz2
```

`tar` will throw some warnings about unrecognized archive headers, but this will
not impact the file integrity at all.

## VCFTools
Download the latest release of VCFTools, build, and install:

```bash
wget https://github.com/vcftools/vcftools/releases/download/v0.1.15/vcftools-0.1.15.tar.gz
tar -xvzf vcftools-0.1.15.tar.gz
cd vcftools-0.1.15
./configure --prefix=/home/mcgaughs/shared/Software/
make
make install
```

## seqtk
Clone the `seqtk` repository, and build the package:

```bash
git clone https://github.com/lh3/seqtk.git
cd seqtk
make
```
