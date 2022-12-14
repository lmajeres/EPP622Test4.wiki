Salmon has given me problems in the past, but hopefully that won't happen today...

# INDEXING

To start, I'll need to make an index with the bovine genome. Salmon uses a weird, decoy-aware transcriptome thing that I  didn't really get last time I ran it. But now I do! So I'm gonna hope that was my issue.

To start, I need to concatenate the genome to the end of the transcriptome.

    cat GCF_002263795.2_ARS-UCD1.3_rna.fna GCF_002263795.2_ARS-UCD1.3_genomic.fna > ARS-UCD1.3_rna.DECOY.fna

Now I need to make the decoys.txt file by getting the names for each of the chromosomes, using...

    grep '^>' GCF_002263795.2_ARS-UCD1.3_genomic.fna  | sed 's/>//' | cut -d " " -f1 decoys.txt > decoy.txt

Needed the extra step with cut because the chromosome names were listed, followed by a space with a bunch of description, which made salmon angry.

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

* -t tells salmon where the transcriptome it'll be using to build its index is.
* -i is where the index will go.
* -d is the decoys.txt
* and -k is the kmer length. 31 is the default.
I probably gave this way too many resources, but I didn't want it to die in the middle, so better safe than sorry.

# QUANTIFICATION
boy I hope this works!

    #!/bin/bash
    #SBATCH -J salmon
    #SBATCH --nodes=1
    #SBATCH --ntasks=48
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p condo-ut-genomics
    #SBATCH -q genomics
    #SBATCH -t 4:00:00

    for file1 in ../2_trim/*1P*.fastq.gz
    do ID=$( basename $file1 | sed 's/_mergedtrimmed_1P.fastq.gz//g')

     /lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
     quant \
     -i Bos_taurus_salmon_index \
     -l ISR \
     -1 ../2_trim/$ID'_mergedtrimmed_1P.fastq.gz' \
     -2 ../2_trim/$ID'_mergedtrimmed_2P.fastq.gz' \
     --validateMappings \
     -o $ID'_quant' \
     --threads 8

     done

* -i points to the index we just made.
* -l specifies library type. In my case, it is paired-end pointing **I**nward, **S**tranded, with the read 1 being on the **R**everse strand.
* -1 and -2 point to the paired ends on the library.
* --validateMappings is a default option recommended for whenever salmon is run. It lets it run in Selective Alignment mode, which is considered to be more sensitive and accurate by the developers.
* -o is how I want the output to be named... you get the idea.