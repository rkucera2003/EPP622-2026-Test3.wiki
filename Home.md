Welcome to the EPP622-2026-Test3 wiki!

## Map the trimmed reads to the whole genome with minimap2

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


## Call structural variants on that BAM with cuteSV.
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

## Stats with SURVIVOR
```
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
```
path to vcf stats results: `/lustre/isaac24/proj/UTK0505/rkucera/test3/02_cutesv/CherBrave3.vcf.stats.txt`

path to bam file stats: `/lustre/isaac24/proj/UTK0505/rkucera/test3/01_minimap/CherBrave3.stats.txt`

## Chromosome 9 results from lab vs. Whole-genome

| Length | Del (Chr9) | Del (Whole) | Dup (Chr9) | Dup (Whole) | Inv (Chr9) | Inv (Whole) | Ins (Chr9) | Ins (Whole) | TRA (Chr9) | TRA (Whole) | UNK (Chr9) | UNK (Whole |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0-50 bp | 3892 |14986 | 0 | 0 | 3 | 0 | 3836 | 12933 | 0 | 2828 | 0 | 0 |
| 50-100 bp | 0 | 0 | 3110 | 9232 | 0 | 0 | 4 | 0 | 3030 | 8181 | 0 | 0 |
| 100-1000 bp | 0 | 0 | 5529 | 9570 | 104 | 8 | 57 | 103 | 4115 | 8405 | 0 | 0 |
| 1000-10000 bp | 0 | 0 | 2411 | 5589 | 338 | 79 | 73 | 97 | 2712 | 3731 | 0 | 0 |
| 10000+ bp | 0 | 0 | 666 | 1779 | 87 | 87 | 67 | 134 | 61 | 144 | 0 | 0 |

## Reflection

Compare your minimap2 mapping stats from the lab (chromosome 9 only) against the whole-genome run. Which stats are red flags now that you have something to compare them to? Cite the actual numbers.

Chromosome 9 results from lab show lower amounts of 

How many SV calls on chromosome 9 did we get in lab, and how many do you get on chromosome 9 when you map to the whole genome? Break the comparison down by SV type. How do you interpret the change?
This result is surprising. We normally map long reads to a complete reference, but can you think of a situation where you would only have a partial reference? Would this level of mismapping lead you to an incorrect conclusion in that situation? There is no single right answer — give a well-reasoned perspective.