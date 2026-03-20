## Step 7: Juicer
```
mkdir Juicer
cd Juicer/

# Primary
mkdir Primary
cd Primary

mkdir references
cd references/
cp </pwd/Hifiasm_output.bp.p_ctg.fasta> .

ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.bp.p_ctg.fasta
cd ..

mkdir restriction_sites
cd restriction_sites/
ml Python/3.12.3-GCCcore-13.3.0
python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.bp.p_ctg ../references/Hifiasm_output.bp.p_ctg.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.p_ctg_DpnII.txt > Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes
cd ..

mkdir fastq
cd fastq/
cp /path_to/subset_SRR29288224_R1.fastq .
cp /path_to/subset_SRR29288224_R2.fastq .
cd ..

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g Hifiasm_output.bp.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.txt
```

## Result
```
Output is in the /aligned folder with named aligned/inter.hic and aligned/merged_nodups.txt

This file will be uploaded in the Juicebox for further analysis. [Juicebox](https://aidenlab.org/juicebox/)
```

## Homework
```
Repeat above steps with Hap1 and Hap2 and update on Github.
```