Once I had my fastq's trimmed to a state I was happy with, I was good to map with STAR.

But before I could dive right in, I needed to build an index. This was the command I used to do that.

    #!/bin/bash
    #SBATCH -J starindex
    #SBATCH --nodes=1
    #SBATCH --ntasks=48
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p condo-ut-genomics
    #SBATCH -q genomics
    #SBATCH -t 48:00:00

    module load star

    STAR --runMode genomeGenerate \
    --genomeDir ./BosTaurus_Novaseq_Index/ \
    --genomeFastaFiles GCF_002263795.2_ARS-UCD1.3_genomic.fna \
    --sjdbGTFfile GCF_002263795.2_ARS-UCD1.3_genomic.gtf \
    --sjdbOverhang 146

This is a command that takes a long time to run (though admittedly not 48 hours).<br>
I acquired the fasta and gtf used to build the index using `wget` from the RefSeq database. The command is mostly self explanatory; I tell STAR that it'll be generating an index, what I want the index to be named, where to get the needed files. The only option that's not super self explanatory is sjdbOverhang, which is there to help STAR figure out how to construct its index to best accomodate my library size. The number I give it should be my library length -1. Since I already trimmed a couple bases off the head, I went with 146, though in hindsight, I think 147 would have been most correct, since I only did a headcrop of 2, and the original library size was 150 (150-2-1 = 147), though it didn't seem to have a significant impact on map rates.

My reads were mapped using this command.

    #!/bin/bash
    #SBATCH -J star
    #SBATCH --nodes=1
    #SBATCH --ntasks=48
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p condo-ut-genomics
    #SBATCH -q genomics
    #SBATCH -t 48:00:00

    module load star

    for file1 in ../../2_trim/*1P*.fastq.gz
    do ID=$( basename $file1 | sed 's/_mergedtrimmed_1P.fastq.gz//g')

    STAR --genomeDir ../BosTaurus_Novaseq_Index/ \
    --runThreadN 12 \
    --seedSearchStartLmax 30 \
    --peOverlapNbasesMin 73 \
    --outFilterScoreMinOverLread 0.5 \
    --outFilterMatchNminOverLread 0.5 \
    --readFilesIn ../../2_trim/$ID'_mergedtrimmed_1P.fastq.gz' ../../2_trim/$ID'_mergedtrimmed_2P.fastq.gz' \
    --readFilesCommand zcat \
    --outFileNamePrefix ./$ID. \
    --outSAMtype BAM SortedByCoordinate \
    --outReadsUnmapped Fastx
    done

