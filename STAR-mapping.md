Once I had my fastq's trimmed to a state I was happy with, I was good to start using STAR.

# INDEXING

Before I dive right in, I need to build an index. This is the command I used to do that.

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

# MAPPING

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
    --quantMode GeneCounts
    done

To explain in a bit more detail...
* It's running in mapping mode, using the index we made in the previous step.
* Using 12 threads
* peOverlapNbasesMin is a _very_ important option for my data. This option takes reads that it detects as short libraries (in this case, overlapping by 73 bases or more), and maps them as a single-end read, then re-separates them for downstream purposes. Without this option, about 25~35% of my reads would be classified as 'too short' and go unmapped, which would be a terrible waste.
* The outFilter options are relaxing the scoring and mapping thresholds needed for my reads to map just by a bit. STAR typically normalizes its thresholds to be 67% of the read's length matching. This reduces it to 50% instead. If I were to set these to zero, STAR would be unable to call a read as 'too short' to map, which was helpful during my diagnostic steps, but I do think it best now that I have options that are working for me to make sure that we are only mapping things that _should_ be mapped.
* The next line is telling STAR where to find the trimmed fastq's I want mapped.
* readFilesCommand lets STAR know that the files are gunzipped so it can handle them appropriately.
* outFileNamePrefix gives a consistent name to all the output files STAR spits out for that sample.
* outSAMtype lets me specify how I want my output. In this case, I want it as a BAM (because my files are ginormous) and sorted by coordinate so it's easier for downstream analysis, as some software prefers that output type.
* QuantMode tells STAR to give a list of counts of reads mapped in each gene, which is needed for our comparison with Salmon for this test.

* Lastly, though I didn't use it for this run, `--outReadsUnmapped Fastx` is a very useful option. It gives me a fastq of the reads that didn't get mapped. It's not as important for my final run, but when working out the best options to use, it was very helpful to see what STAR was discarding for diagnostic purposes.
