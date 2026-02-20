# [Sample LongQC Report](https://outlookuga-my.sharepoint.com/:u:/g/personal/lky52434_uga_edu/IQDFG2MDV0pcTp8id6KCvan3ASBMvnP6gFYBXVKMjW7HQsY?e=GsCeTr)

# Jellyfish & Genomescope

## 1. Make 2 new folders named: LongQC and Jellyfish

## 2. Get into interactive mode
```
interact -c 4 --mem=40g
```

## 3. Copy the subset datasets from the instructors folder.
### * Pacbio subset data from Genome_Assembly_Data folder
``````
singularity exec /apps/singularity-images/longqc_1.2.1.sif longQC.py \
                                          sampleqc \ 
                                          -x pb-sequel \
                                          -o longqc_output \
                                          subset_SRR29286022.fastq
``````

### * Jellyfish datasets from Jellyfish folder
```
ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo

```

## 4. Run longqc on subset Pacbio dataset

## 5. Run Jellyfish on the subset illumina dataset.

## 6. Export the .histo file onto your local computer.

## 7. Navigate to [Genomescope](http://genomescope.org/)


# Homework
## Run Genomescope on Illumina data of Cherokee Rose
```
Path to dataset
/work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data
```
