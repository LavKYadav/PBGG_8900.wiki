## Step 8: 3D-DNA

Create new folder
```
mkdir 3D-DNA
cd 3D-DNA
```
Link the Fasta and Juicer output.
```
ln -s Path_to/Juicer/aligned/merged_nodups.txt .
ln -s Path_to/Juicer/references/*fasta .
```

Run 3D-DNA
```
ml 3D-DNA/201008-foss-2023a-Python-2.7.18

run-asm-pipeline.sh Hifiasm_output.bp.p_ctg.fasta merged_nodups.txt


## Download Final .hic and .assembly files for Juicebox
Juicebox Documentation
```
https://github.com/aidenlab/Juicebox

[Juicebox Tutorial](https://www.youtube.com/watch?v=Nj7RhQZHM18)

### Save the new assembly (FASTA Format) after the Juicebox correction and run 3D-DNA again for  updated assemblies.


## Step 9: Accessing Completeness BUSCO

BUSCO [Slides](https://docs.google.com/presentation/d/1afYRKdutXpOfN3kmAaoKp_Og9Gvs38PZ3p2UXhvOrb0/edit?usp=sharing)


```
mkdir Busco
cd Busco
```

### Symbolically link the fasta file to the current directory
```
mv <path to file.fasta> .
```
Run BUSCO
```
ml BUSCO/5.8.3-foss-2023a

busco -i Hifiasm_output.bp.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results
```

## Step 10: SyRi: Visualizing the genome
Make new directory
```
mkdir Syri
cd Syri
```
Copy the fasta files in the current directory
```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Syri/*.fa .
```

make a text file to name Fasta files
```
nano genome.txt
```
"Genome.txt" file format
```
hap1_subset_9.fa        Hap1_Chr09
hap2_subset_9.fa        Hap2_Chr09
```
Run SyRi
```
ml purge
ml minimap2/2.29-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0
minimap2 --eqx -ax asm5 hap1_subset_9.fa hap2_subset_9.fa > hap1-vs-hap2.sam
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
rm hap1-vs-hap2.sam
ml purge
ml SyRI/1.7.1-foss-2023a
syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
ml purge
ml plotsr/1.1.0
plotsr --sr syri.out --genomes genome.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300
```


