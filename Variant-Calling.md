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