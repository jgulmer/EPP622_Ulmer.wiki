
## Getting Started
In this document, we will run the essential steps to identify SNPs and indels against a reference genome using fastqc, trimming, read mapping, adding read groups, and calling variants. First, we will log onto sphinx and create a personal analysis folder in the EPP 622 Test #2 analysis directory.
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/
mkdir julmer
cd julmer/
```

## FastQC
Once in our personal analysis folder, we will create another directory to run `fastqc`.
```
mkdir 1_fastqc
cd 1_fastqc/
```
We can now make a symbolic link to the raw data `/pickett_sphinx/teaching/EPP622_2024/test2/raw_data` in our `1_fastqc1` directory.
```
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/*fastq .
```
Now let's load `fastqc` using `space` and run all of the symbolically linked `fastq` files. We can run all of the files at once using a wildcard (`*`).
```
spack load fastqc
fastqc *.fastq
```
Fastqc outputs results in `.zip` and `.html` formats which we can't inspect on Sphinx, so we will open a new terminal and secure copy it onto our computer using the `scp` command. I uploaded mine to my Desktop for easy access.
```
cd /Users/garrettulmer/Desktop
scp julmer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/julmer/1_fastqc/\*html .
```
Now we can open the files and see our untrimmed results!

## Skewer
`Skewer` is a trimming tool that can be used to detect and remove adapter sequences, trim sequences based on Phred quality scores, and more. Before running `skewer`, we will make a new directory in our personal analysis directory.
```
cd ../
mkdir 2_skewer
cd 2_skewer/
```
First, we will again soft link the raw files to this directory.
```
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/*fastq .
```
Now we will use a for loop to trim all of the files at once.
```
for f in *fastq
do
    BASE=$( basename $f | sed 's/.fastq//g')
    echo $BASE

    /sphinx_local/software/skewer/skewer \
        -t 2 \
        -l 95 \
        -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
        -Q 30 $f \
        -o $BASE
done
```
In the above loop, this is what our flags do:
* `-t` is how many threads we want to use
* `-l` is the minimum length of sequences we want to keep
* `-x-` specifies the adapter sequence to take out
* `-Q` will filter out reads with Phred scores lower than 30
* `-o` says the output file should be named the same as base name

Now we have trimmed sequence files! We can check the quality using `fastqc` again.
```
fastqc *-trimmed.fastq
```
Once again these will give us `.zip` and `.html` formats which have to be opened on our computer. In a new terminal, we can run the following code to view the trimmed files.
```
scp julmer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/julmer/2_skewer/\*html .
```

## BWA (Burrows-Wheeler Alignment)
For our next trick, we will map our reads to the reference genome using `bwa`. Let's switch back into our sphinx terminal and and into our personal analysis directory. Here we will make a new directory named `3_bwa`.
```
cd ../
mkdir 3_bwa
cd 3_bwa/
```
Now we will make a directory within the `3_bwa` directory and name it `solenopsis_genome_index`. In this directory, we can symbolically link all of the *S. invicta* reference genome files.
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index/
ln -s ../../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```
Let's chang back into our `3_bwa` directory and symbolically link all of the trimmed `fastq` files we made with `skewer`.
```
cd ../
ln -s ../2_skewer/*-trimmed.fastq .
```
Now we can use `spack` to load `bwa` and `samtools`.
```
spack load bwa
spack load samtools@1.15.1
```
The `bwa` will give us a SAM file that needs to be converted into BAM files, which we can do with `samtools sort`. Let's write a for loop to run a `bwa` on the `fastq` files and convert the output SAM files into BAM files designated "sorted". This might take a second!
```
for f in *fastq
do
    BASE=$( basename $f | sed 's/.fastq//g')
    echo $BASE

    bwa mem -t 3 \
    solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \
    $f \
    | samtools sort -@ 3 -m 4G \
    -o ${BASE}-sorted.bam 
done
```
Once this stops running, we can check to make sure we got our output files using `ls`. Now we will get the stats from our sorted.bam files using `samtools flagstat` and make them each a new file designated `.stats`. Let's open our `.stats` files using `cat`.
```
for bam in *.bam
do
    samtools flagstat $bam > $bam.stats
done
cat *bam.stats*
```

## GATK (Genome Analysis Toolkit)
To start, we need to have java and samtools loaded into our `3_bwa` directory. We can make sure we're back in the right directory using `pwd`. We can load java using `spack`. We've already loaded `samtools` so we don't have to do that again.
```
pwd
spack load openjdk@11.0.8_10 
```
Now we will write a for loop to create indexes using `samtools index`.
```
for BAM in *sorted.bam
do
	BASE=$(basename "$BAM" | sed 's/-sorted.bam$//')
	/pickett_shared/software/gatk-4.2.6.1/gatk AddOrReplaceReadGroups \
			--INPUT $BAM \
			--OUTPUT ${BASE}-sorted.RG.bam \
			--RGSM $BASE \
			--RGLB $BASE \
			--RGPL ILLUMINA \
			--RGPU $BASE

	samtools index ${BASE}-sorted.RG.bam
done
```
Now we will change back into our personal test directory and make a new directory for `gatk`. 
```
mkdir 4_gatk
cd 4_gatk/
```
Once in `4_gatk`, we should soft link all of our `.RG.bam` and `.bai` files along with the relevant reference genome files from `/pickett_sphinx/teaching/EPP622_2024/raw_data/genome/`.
```
ln -s ../3_bwa/*-sorted.RG.bam* .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz . 
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi . 
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai . 
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict . 
```
The files above (in order) include:
* the compressed reference file
* the `bgzip` index for the reference
* the genome index from `samtools faidx`
* the sequence dictionary from `CreateSequenceDictionary`

Now let's write a for loop in bash to call variants on each sample using `HaplotypeCaller`. If we save the for loop into `haplotype_caller.sh` using `nano`, we can then just run the command using `bash haplotype_caller.sh`. This is what our code should look like: 
```
nano haplotype_caller.sh
# This takes you to a nano window where you will write the following for loop
for f in *-sorted.RG.bam
do
     BASE=$( basename $f | sed 's/-sorted.RG.bam//g')
     echo $BASE

     /pickett_shared/software/gatk-4.2.6.1/gatk \
     --java-options "-Xmx4G" \
     HaplotypeCaller \
     -R solenopsis_invicta_genome.fa.gz \
     -I $BASE-sorted.RG.bam \
     -O $BASE-NC_052664.1.vcf \
     -bamout $BASE-sorted_NC_052664.1.RG.realigned.bam \
     -L NC_052664.1
done
# We can exit the nano window and now run the loop
bash haplotype_caller.sh
```
Next, we need to find the number of SNPs and Indels for each sample. Let's do that using `bcftools` to select non-matching lines. First, we'll load `bcftools`
```
spack load bcftools
```
Now, we can write our for loop in `nano` and name it `SNP_finder.sh`. To run my for loop...
```
for t in *.vcf
do
    BASE=$( basename "$t" | sed 's/.vcf//g')
    echo $BASE

    bcftools stats "$t" > "${BASE}.vcf.stats.txt"
done
```
... all we have to do is...
```
bash SNP_finder.sh 
```
Now, we can combine all of our `vcf.stats.txt` files into one large file and pull out the desired information using `nano`.
```
grep "" *vcf.stats.txt > stats_files.txt
nano stats_files.txt
```
While using nano to view the `stat_file.txt`, to see the numbers of SNPs and Indels, you can use `^G` to get help, `^V` to page down, and `^Y` to page up.

## IGV (Integrative Genomics Viewer)
We will need to `scp` the following files into our computer before viewing them with IGV:
* solenopsis_invicta_genome.fa
* solenopsis_invicta_genome.fa.fai
* SRR6922141_1-trimmed-sorted.RG.bam
* SRR6922141_1-trimmed-sorted.RG.bam.bai

Now that we've secure copied our files into our computer, we can open https://igv.org/app/, load our genomes into the "Genome" folder, and load our sorted read groups into the "Tracks" folder. Finally, we can view SNPs and indels by zooming in on the reads.