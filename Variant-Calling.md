## Variant Calling Lab
### Step 1: FastQC of Raw Data
```
fastqc -o results SRR*.fastq
```

### Step 2: Trim your reads
```
cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 20,20 -m 30 -o trimmed_R1.fastq -p trimmed_R2.fastq SRR7774156_1.fastq  SRR7774156_2.fastq
```

### Step 3: Fastqc of trimmed data
```
fastqc -o results_trimmed SRR_Trimmed.fastq
```

### Step 4: Copy / Download the reference genome
```
cp Tcacao_523_v2.Chrom.0.fa /work/pbgg8900/instructor_data/Chocolate_Genome
```

### Step 5: Index the reference genome
Module load BWA and Samtools
```
bwa index Tcacao_523_v2.Chrom.0.fa
```

### Step 6: Read alignment / mapping
```
bwa mem Tcacao_523_v2.Chrom.0.fa trimmed_R1.fastq trimmed_R2.fastq | samtools view -bSh -o SRR7774156_sorted.bam
```
## Homework: Convert BAM file to SAM  and also find out what percentage of your reads mapped.

## Step 7: Make a new folder for GATK and copy the .bam file in it.
```
mkdir 5_GATK
cp /work/pbgg8900/instructor_data/mapped_SRR7774156_sorted.bam
```
## Step 8: Lets look at the percentage of mapped reads
```
samtools flagstat mapped_SRR7774156_sorted.bam > mapped_SRR7774156_sorted.stats
```
## Step 9: Adding Read Groups
Now, that we have created a sorted BAM file, we have to add read groups to this file. There is no formal definition of what a 'read group' is, however in practice this term refers to a set of reads that are generated from a single run of a sequencing instrument.

Some programs require read groups to be present in the BAM files.

Generate header for picard tool
```
head -n1 /SRR7774156-trimmed-pair1.fastq | cut -f 1 -d ' '
```
Run Picard
```
ml picard/3.3.0-Java-17
java -jar $EBROOTPICARD/picard.jar \
                AddOrReplaceReadGroups \
                I=mapped_SRR7774156_sorted.bam \
                O=Final_SRR7774156_sorted_read_groups.bam \
                RGSM=SRR7774156 \
                RGLB=SRR7774156 \
                RGPL=illumina \
                RGPU=@SRR7774156.1
```

## Step 10: Index the picard output
```
samtools index Final_SRR7774156_sorted_read_groups.bam
```

## Step 11: Remove and Sort Duplicates
GATK has a combined tool to mark and sort duplicates called MarkDuplicateSpark tool. The sorts and marks duplicates based on query name and is different from Picard MarkDuplicate tool as it is coordinate sorted.

Usage:
Tool: GATK4 MarkDuplicatesSpark

Input: Aligned .bam file from BWA Step

Output: sorted and duplicate removed .bam file
```
gatk MarkDuplicatesSpark \
        -I Final_SRR7774156_sorted_read_groups.bam \
        -M Final_SRR7774156_metrics_dup.txt \
        -O Final_SRR7774156_sorted_dup_reads.bam

# Index your bam file
samtools index Final_SRR7774156_sorted_dup_reads.bam
```
## Step 12: Alignment Matrices using Picard
Here, we will use the .bam file generated in above step and the Reference Genome used in BWA step to generate alignment and insert size metrices.

Usage:
Tools: Picard Tools, Samtools

Input: sorted_dup_reads.bam; Reference Genome

Output: Merices Datafile and Histogram
```
java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
        R= Tcacao_523_v2.Chrom.0.fa\
        INPUT=Final_SRR7774156_sorted_dup_reads.bam \
        OUTPUT=Final_SRR7774156_Alignment_metrics.txt
```

## Step 13: Calling Variant
The first time we call variants to use it as an input for "Base Recalibration"

Usage:

Input: Sample_sorted_dup_reads.bam; Reference Genome

Output: Variant_raw.vcf

```
# Prepare Reference for GATK
gatk CreateSequenceDictionary -R Tcacao_523_v2.Chrom.0.fa
samtools faidx Tcacao_523_v2.Chrom.0.fa

# Call variant for base callibaration
gatk HaplotypeCaller \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_sorted_dup_reads.bam \
        -O Final_SRR7774156_Variant_raw.vcf
```

## Homework: Run the whole thing with your numbered file and update on Github Wiki

## Step 14: Extracting SNPs and Indels
Separate out Indels and SNPs for further processing

Usage:

Input: Variant_raw.vcf; Reference Genome

Output: SNP_raw.vcf, Indel_raw.vcf

```
gatk SelectVariants \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_Variant_raw.vcf \
        -select-type SNP \
        -O Final_SRR7774156_SNP_raw.vcf


gatk SelectVariants \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_Variant_raw.vcf \
        -select-type INDEL \
        -O Final_SRR7774156_INDEL_raw.vcf
```

## Step 15: Filter SNPs and Indels
The filter parameters used here are default recommended by Broad Institute.

Usage:

Input: SNP_raw.vcf; Indel_raw.vcf; Reference Genome

Output: SNP_filtered.vcf, Indel_filtered.vcf

```
gatk VariantFiltration \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_SNP_raw.vcf \
        -O Final_SRR7774156_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"


gatk VariantFiltration \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_INDEL_raw.vcf \
        -O Final_SRR7774156_INDEL_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```

## Step 16: Remove Filtered Variants
Only Keep variants that passed our filter.

Usage:

Input: SNP_filtered.vcf, Indel_filtered.vcf

Output: BR_SNP_filtered.vcf, BR_Indel_filtered.vcf

```
gatk SelectVariants \
        --exclude-filtered \
        -V Final_SRR7774156_SNP_filtered.vcf \
        -O Final_SRR7774156_BR_SNP_filtered.vcf

gatk SelectVariants \
        --exclude-filtered \
        -V Final_SRR7774156_INDEL_filtered.vcf \
        -O Final_SRR7774156_BR_INDEL_filtered.vcf
```

## Step 17: Base Recalibration
Recalibrate Base quality predicted by the sequencing machine.

Usage:

Input: BR_SNP_filtered.vcf; BR_Indel_filtered.vcf; Reference Genome; Sample_sorted_dup_reads.bam

Output: Recalibration_data.table

```
gatk BaseRecalibrator \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_sorted_dup_reads.bam \
        --known-sites Final_SRR7774156_BR_SNP_filtered.vcf \
        --known-sites Final_SRR7774156_BR_INDEL_filtered.vcf \
        -O Final_SRR7774156_Recalibration_data.table
```
## Step 18: Apply Base Recalibration
Recalibrate BAM file for variant calling

Usage:

Input: Recalibration_data.table; Reference Genome; Sample_sorted_dup_reads.bam

Output: BR_reads.bam

```
gatk ApplyBQSR \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_sorted_dup_reads.bam \
        -bqsr Final_SRR7774156_Recalibration_data.table \
        -O Final_SRR7774156_BR_reads.bam
```

## Step 19: Variant Calling

Usage:

Input: BR_reads.bam; Reference Genome

Output: BR_Variant_raw.vcf

```
gatk HaplotypeCaller \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_BR_reads.bam \
        -O Final_SRR7774156_BR_Variant_raw.g.vcf \
        -ERC GVCF
```
## Step 20: Joint Genotyping
## Merge VCFs
Here, we merge all the sample vcf files into one. It is recommended to run GenomicsDBImport per chromosome and then combine all the resulting vcf's with picard tools. Here's is an example with Chr1. For and while loop comes in handy here.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk GenomicsDBImport \
         -V /pickett_shared/teaching/EPP531_May2022/analyses/gvcf_files/SRR.g.vcf.gz \
         -V /pickett_shared/teaching/EPP531_May2022/analyses/gvcf_files/SRR.g.vcf.gz \
         -V /pickett_shared/teaching/EPP531_May2022/analyses/gvcf_files/SRR.g.vcf.gz \
         --genomicsdb-workspace-path my_database_chrUn_random \
         -L chrUn_random
```

## Genotype GVCFs
This command does joint genotyping.  It will look at the available information for each site from both variant and non-variant alleles across all samples, and will produce a VCF file containing only the sites that it found to be variant in at least one sample.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk GenotypeGVCFs \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V gendb://my_database_chrUn_random \
        -O ChrUn_random_BR_Variant_raw.vcf

```

## Merge all chromosome level VCF file using Picard tools
```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar GatherVcfs \
        I=Chr1_BR_Variant_raw.vcf \
        I=Chr2_BR_Variant_raw.vcf \
        I=Chr3_BR_Variant_raw.vcf \
        I=Chr4_BR_Variant_raw.vcf \
        I=Chr5_BR_Variant_raw.vcf \
        I=Chr6_BR_Variant_raw.vcf \
        I=Chr7_BR_Variant_raw.vcf \
        I=Chr8_BR_Variant_raw.vcf \
        I=Chr9_BR_Variant_raw.vcf \
        I=Chr10_BR_Variant_raw.vcf \
        I=ChrUn_random_BR_Variant_raw.vcf \
        O=All_merged_final.vcf
```

## Step 21: Re-extract SNPs and Indels
Usage:

Input: BR_Variant_raw.vcf; Reference Genome

Output: BR_SNP_raw.vcf; BR_Indels_raw.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final.vcf \
        -select-type SNP \
        -O All_merged_final_SNP_raw.vcf
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final.vcf \
        -select-type INDEL \
        -O All_merged_final_Indels_raw.vcf
```

## Step 22: Re-filter SNPs and Indels
Usage:

Input: BR_SNP_raw.vcf; BR_Indels_raw.vcf; Reference Genome

Output: SNP_Filtered_Final.vcf; Indel_Filtered_Final.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \      
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final_SNP_raw.vcf \
        -O All_SNP_Filtered_Final.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"

/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \        
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final_Indels_raw.vcf\
        -O All_Indel_Filtered_Final.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```
