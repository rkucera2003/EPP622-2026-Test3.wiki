Welcome to the EPP622-2026-Test3 wiki!
# Step 1

## Step 1: Quality Control (FastQC + MultiQC)

### Map the trimmed reads to the whole genome with minimap2

```bash
#!/bin/bash
#SBATCH --job-name minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rkucera@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run minimap2 on two sequence sets
for FASTQ in /lustre/isaac24/proj/UTK0505/rkucera/module3/CherBrave3.trimmed.fq.gz
do

  # The */ matches any text ending with a forward sla$
  SAMPLE="${FASTQ##*/}"
  # second, remove trimmed.fq.gz from the file name
  SAMPLE="${SAMPLE%.trimmed.fq.gz}"

  # minimap2 memory is based on index size; samtools $

  minimap2 \
  -a -x map-hifi \
  -t 7 \
  /lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
  $FASTQ \
  | samtools sort -@ 7 -m 6G -O BAM \
  -o $SAMPLE.bam
  samtools index $SAMPLE.bam
  samtools stats $SAMPLE.bam > $SAMPLE.stats.txt
  samtools coverage $SAMPLE.bam > $SAMPLE.coverage.txt
done


```
minimap2 data and code: `/lustre/isaac24/proj/UTK0505/rkucera/test3/01_minimap`


### Call structural variants on that BAM with cuteSV.
```bash
#!/bin/bash
#SBATCH --job-name cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rkucera@utk.edu
# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run cutesv on two sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/rkucera/test3/01_minimap/*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  # We need a working directory, separate for each sample, for cutesv
  mkdir -p ${SAMPLE}_workdir

  cuteSV \
  $BAM \
  /lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8

done
```

### Stats with SURVIVOR
```
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
```
path to vcf stats results: `/lustre/isaac24/proj/UTK0505/rkucera/test3/02_cutesv/CherBrave3.vcf.stats.txt`
path to bam file stats: `/lustre/isaac24/proj/UTK0505/rkucera/test3/01_minimap/CherBrave3.stats.txt`
This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastqc/multiqc_report.html`

One sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free. Label each sample below with its quality issues.
For each sample, report R1 + R2.

| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | 804650 + 804650 | 120697500 | No issues |
| B | 160930 + 160930 | 24139500 | low coverage |
| C | 804650 + 804650 | 120697500 | adapter/polyG |
| D | 804650 + 804650 | 120697500 | low quality |
