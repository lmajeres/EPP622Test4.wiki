Salmon has given me problems in the past, but hopefully that won't happen today...

# INDEXING

To start, I'll need to make an index with the bovine genome. Salmon uses a weird, decoy-aware transcriptome thing that I  didn't really get last time I ran it. But now I do! So I'm gonna hope that was my issue.

To start, I need to concatenate the genome to the end of the transcriptome.

    cat GCF_002263795.2_ARS-UCD1.3_rna.fna GCF_002263795.2_ARS-UCD1.3_genomic.fna > ARS-UCD1.3_rna.DECOY.fna

Now I need to make the decoys.txt file by getting the names for each of the chromosomes, using...

    grep '^>' GCF_002263795.2_ARS-UCD1.3_genomic.fna  | sed 's/>//' > decoys.txt

The ISAAC command I'll use to generate the index is

#!/bin/bash
#SBATCH -J salmon_index
#SBATCH --nodes=1
#SBATCH --ntasks=48
#SBATCH -A ISAAC-UTK0204
#SBATCH -p condo-ut-genomics
#SBATCH -q genomics
#SBATCH -t 4:00:00

/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
index \
-t ARS-UCD1.3_rna.DECOY.fna \
-i Bos_taurus_salmon_index \
-d decoys.txt \
-k 31