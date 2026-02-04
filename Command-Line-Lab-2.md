# Introduction of Command Line (2)

### 1. Download the Arabidopsis Genome.
```
https://www.arabidopsis.org/api/download-files/download?filePath=Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
```
### 2. Unzip/Decompress the file,

### 3. See What the genome looks like.

### 4. Count the number of chromosomes.

### 5. Count the number of A, T, G & C.
```

```
# Homework

## Introduction to Blast.

### 6. Loading the program "Blast"

### Download the Zebrafish protein sequences.
```
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
```
### 7. Make database for blast. [Sapelo2 link](https://wiki.gacrc.uga.edu/wiki/BLAST_Databases-Sapelo2)

### 8. Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database.
```
cp /work/pbgg8900/instructor_data/mgProteome.fasta .
```

### 9. Discuss the results.

### 10. Run the same commands using program "Diamond".