Before I begin, here's what my basic directory structure looks like:

    LCORLNovaseq|
                |_1_fastqc
                |_2_trim
                |_3_trimmedfastqc
                |_4_star
                |_5_salmon
                |_merged_raw
                |_raw_data


I started with my data off the NovaSeq with raw gunzipped .fastq's, with four files per sample, as they were run on two lanes and had forward and reverse reads.<br>
To start, I soft-linked all the .fastq's to  my raw_data folder, using:<br>
`ln -s /path/to/files/outside/my/workspace/*.fastq.gz .`

This made it easier for me to refer back to them when needed, as it was kind of a long, annoying path.
I should also note that I had 372 files just for this, and at every step of the way, it was a lot of files. To ensure I actually had the correct amount of files copied, or that a command would finish running, I'd use this command as a sanity check:<br>
`ls -1 | wc -l`

This would tell me how many of a file I specified I had. Some of these jobs took a long time and if I didn't allocate enough time, they'd die early, so it was a very useful way to make sure nothing was getting left behind.

On to actually doing things with the data!

# FASTQC
I started with running a fastqc on everything, to know what I was working with and make sure I had something usable.
Here's the sbatch command I gave to ISAAC.

    #!/bin/bash
    #SBATCH -J fastqc
    #SBATCH --nodes=1
    #SBATCH --ntasks=12
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p condo-ut-genomics
    #SBATCH -q genomics
    #SBATCH -t 06:00:00

    module load fastqc

    fastqc -t 6 -o . ../raw_data/*.fastq.gz

To break this down a little bit,<br>
* the job's name is fastqc, <br>
* the next 5 lines are telling ISAAC to use my lab's node and project number, and how many tasks to use. The max ntasks I can do is 48, which I will use for other commands, but for fastqc, 12 works ok.<br>
* -t tells ISAAC how long to work on the job before just killing it. My actual command I ran gave it 4 hours, which was not enough, and I still had a couple dozen samples' worth left to go. If I ran this again, I'm like 99% sure 6 hours would be enough.<br>
* module load is needed to load the modules used in the sbatch command. We're just using fastqc here, so...<br>
* Last line is the fastqc command. I gave it 6 threads (some commands I find ISAAC gets mad if I use the same amount of threads as tasks, I am still figuring out for which commands). The -o option tells fastqc to output its files here, since I am asking it to perform fastqc on the files in the raw_data directory. If I didn't do this, it would put its output in the same directory as the file it's run on, regardless of where you run fastqc.

Coming back 6 hours later, and we have our fastqc's! Yeah! But... I don't want to look at 372 fastqc's... :(<br>
Thankfully, I have multiqc, which can make a summary html that shows everything.

Multiqc is installed with the conda environment. I don't really feel like explaining this (it's in their documentation), especially since I only had to do this once, so... I'm just gonna show how I use it on a normal basis.<br>
`conda activate py3.7`<br>
`multiqc --interactive .`

So now I have a multiqc report! I can log off and download it using<br>
`scp lmajeres@login.isaac.utk.edu:/path/to/my/project/LCORLNovaseq/1_fastqc/multiqc_report.html .`

I'll pull out the important things I used to decide my trimming parameters.<br>
On average, I had ~17.6 million reads per file (these are unmerged, so it's like 35 million reads per sample)<br>
![image](https://user-images.githubusercontent.com/106170740/206588791-1e78d4e0-e836-4748-9446-922bc5fd44af.png)<br>
The average quality was good overall! But those first couple bases don't seem very reliable.

![image](https://user-images.githubusercontent.com/106170740/206589266-ebe8b568-eb80-425a-a70e-98f985dc4638.png)<br>
There are some low-quality sequences that probably shouldn't be used for later analysis.

![image](https://user-images.githubusercontent.com/106170740/206589417-99674382-45fa-4ce4-9d20-d4f3a223c74f.png)<br>
There are two samples that got flagged as red here, 379A and 403A. All of their fastqc's were considered failed here. I think something just is wonky with the libraries for these two, as in the later steps, they continue to have weird numbers. I get the feeling based on things that happened with previous labmates that they'll probably throw off my principal component analysis, so they probably won't make it for the final analysis. But I want to at least get them to that point to make that decision.

![image](https://user-images.githubusercontent.com/106170740/206589839-6b2e1128-5555-49f4-8072-02858af570c1.png)<br>
This length distribution looks good to me! It's really consistent.

![image](https://user-images.githubusercontent.com/106170740/206590074-70072766-469b-4b53-8c52-9783c50440bd.png)<br>
Ok... This is gonna be the biggest problem. Looks like my libraries came out really short, because we have a lot of read-through here. It'll be important to remove this when trimming.

# MERGING
Before trimming, I thought it best to merge the lanes. Since trimmomatic would be handling my files as paired-ends, I thought it would be best to give it all the reads for a sample at once, if that makes sense. It also would reduce my file clutter, now that I knew from my fastqc that it wasn't like the lanes came out different and would need to be handled differently.<br>
So, in the merged_raw directory, I ran...

    #!/bin/bash
    #SBATCH -J merge
    #SBATCH --nodes=1
    #SBATCH --ntasks=48
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p condo-ut-genomics
    #SBATCH -q genomics
    #SBATCH -t 04:00:00

    for file in ../raw_data/*L001_R1_001.fastq.gz
    do
    ID=$( basename $file | sed 's/_L001_R1_001.fastq.gz//g')
    echo $ID
    cat ../raw_data/$ID'_L001_R1_001.fastq'.gz ../raw_data/$ID'_L002_R1_001.fastq'.gz > $ID'_merged_R1.fastq'.gz
    cat ../raw_data/$ID'_L001_R2_001.fastq'.gz ../raw_data/$ID'_L002_R2_001.fastq'.gz > $ID'_merged_R2.fastq'.gz

    done

Basically this just takes the contents of the files for the same sample on different lanes and spits the contents of both into a new file to merge the lanes. I have to do two separate lines to keep the forward and reverse reads separate. We don't want to merge those! Just the lanes.<br>
This isn't the biggest thing to ask of ISAAC. It's a lot of files, with a lot of content, but it doesn't take 4 hours. I could probably set it to 2 or perhaps even 1 and it'd be ok.

# TRIMMING
My samples were trimmed with trimmomatic. I learned a lot about how it worked from working with my data. I went through a lot of iterations to decide the final parameters to spare as much of my data as possible while ensuring I got rid of the adapter content and had satisfactory quality. I'll spare you the details, but here's the final code I ran.

    #!/bin/bash
    #SBATCH -J trim
    #SBATCH --nodes=1
    #SBATCH --ntasks=48
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p condo-ut-genomics
    #SBATCH -q genomics
    #SBATCH -t 48:00:00

    module load trimmomatic

    for file in ../merged_raw/Leif_20221108_5*R1.fastq.gz
    do
    ID=$( basename $file | sed 's/_R1.fastq.gz//g')
    trimmomatic PE -threads 6 -summary $ID'stats'.txt ../merged_raw/$ID'_R1.fastq.gz' ../merged_raw/$ID'_R2.fastq.gz' -baseout $ID'trimmed.fastq'.gz \
    ILLUMINACLIP:adapters.fa:2:30:7 HEADCROP:2 SLIDINGWINDOW:13:28 MINLEN:73

    done

Notice that this received a lot more tasks, and a lot more time. It doesn't use the full 48 hours, but it does take a long while to run.<br>
Trimmomatic received 6 threads (any more than that and sometimes ISAAC would just kill it).<br>
The summary option gives a nice stats summary of what % of reads survived, paired or unpaired.<br>
Trimmomatic can run in paired mode, so by giving it a forward and reverse read, and giving it a base output name, it can put its outputs as forward and reverse, paired and unpaired (1P, 2P, 1U, 2U).<br>
The trimming parameters I gave can be broken down as follows.
* IlluminaClip will remove adapters based on a fasta with sequences I gave it. The numbers following are parameters for how it looks for the adapters, and how much needs to be aligned for it to accept it as a match. 2:30:10 is the parameter I see most commonly, but my testing found I still had surviving adapter contamination near the very end. Switching to 2:30:7, decreasing the simple clip threshold, made a negligible difference in reads discarded, while eliminating this contamination.
* Headcrop hard clips the first two bases. Based on my first sequence quality histogram, the first couple bases had noticeably lower quality than the rest. Additionally, the first several bases tend to have a sequence bias, perhaps due to being RNA-seq data but I do think it may have something to do with the library prep kit as well. I could also have done head to only clip based on quality, but I don't think this was too harsh.
* Sliding window searches with a window of 13 through the sequence, and if there's sequence that is below an average quality score of 28 in this window, it gets dropped. I spent a lot of iterations finding a happy compromise between quality of sequence and amount of sequence discarded with this parameter.
* Minimum length for surviving sequences was set at 73 bases.

According to the stats from trimmomatic, the average paired survival rate was 84.8%, averaging 29.9 million reads per sample.

# FASTQC AGAIN
We should look at how our trim results came out before we go forward with mapping them. This is basically identical to the first FastQC step in terms of code, with the exception that I'm pathing to the trimmed files instead of the raw stuff.

    #!/bin/bash
    #SBATCH -J fastqc
    #SBATCH --nodes=1
    #SBATCH --ntasks=12
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p condo-ut-genomics
    #SBATCH -q genomics
    #SBATCH -t 04:00:00

    module load fastqc

    fastqc -t 6 -o . ../2_trim/*.fastq.gz

Multiqc again as well.

![image](https://user-images.githubusercontent.com/106170740/206600025-b8d38277-5ed7-419c-89da-fadbe0532e23.png)<br>
![image](https://user-images.githubusercontent.com/106170740/206600088-79304a4e-7a48-4c82-8333-7d8254a05abc.png)<br>
Quality looks great! Adapters were removed too (less than 0.1% adapter content detected in any sample). But...

![image](https://user-images.githubusercontent.com/106170740/206600303-b0123d90-13ca-42fa-b3ee-7fa505fd8365.png)<br>
The length has some wonkiness now. We can see the samples that didn't need to get trimmed, then a lot of length variation among those short libraries that had their adapters removed. It's unfortunate so many of my libraries came out so short, but I don't think it's world ending.

With this done, we can move on to mapping with STAR and giving salmon a try!