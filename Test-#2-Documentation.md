## FastQC
To start, I logged on to my sphinx account on the command line and changed into my personal Test 2 directory located at `/pickett_sphinx/teaching/EPP622_2024/test2/analysis/julmer` and created a fastqc directory which I named `1_fastqc`.
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/julmer
mkdir 1_fastqc/
cd 1_fastqc/
```
Next, I soft linked the fastq files from `/pickett_sphinx/teaching/EPP622_2024/test2/raw_data` to my directory.
```
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/*fastq .
```
Then I loaded fastqc and ran all of the fastq files through it.
```
spack load fastqc
fastqc *.fastq
```
Fastqc outputs results in `.zip` and `.html` formats which we can't inspect on Sphinx, so I opened a new terminal and secure copied it onto my computer's Desktop for easy access.
```
cd /Users/garrettulmer/Desktop
scp julmer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/julmer/1_fastqc/\*html .
```
I then opened the files and reviewed the results.

## Skewer
To trim the fastq files, I made a new directory in `julmer`.
```
mkdir 2_skewer
cd 2_skewer
```
First, I soft linked the raw files to this directory.
```
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/*fastq .
```
I then trimmed all of the files at once using a for loop.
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
To make sure my fastq files were in the correct format, I used the `less` command. 
```
fastqc *-trimmed.fastq
```
Next, I ran fastqc on all of the files. Then I opened a new terminal, downloaded them to my Desktop, viewed the html files, and copied the number of reads after trimming into my Test #2 Answer Sheet.
```
scp julmer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/julmer/2_skewer/\*html .
```

## BWA
For the next step, I switched to my sphinx terminal and changed back to my personal test directory and made a new directory named `3_bwa`.
```
cd ../
mkdir 3_bwa
cd 3_bwa/
```
Then I made a directory within the `3_bwa` directory and named it `solenopsis_genome_index`. In this directory, I symbolically linked all of the *S. invicta* files and genome.
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```
I changed back into my `3_bwa` directory and symbolically linked all of my trimmed fastq files.
```
cd ..
ln -s ../2_skewer/*-trimmed.fastq .
```
I loaded `bwa` and `samtools` using `space`. Then I was able to write a for loop to run a `bwa` on the `fastq` files and convert the output SAM files into BAM files designated "sorted".
```
spack load bwa
spack load samtools@1.15.1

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
Then I got the flagstat results for all four files after mapping with `bwa` with a for loop and opened all the files using `cat1.
```
for bam in *.bam
do
    samtools flagstat $bam > $bam.stats
done
cat *bam.stats*
```

## GATK (Genome Analysis Toolkit)
To start, I need to have java and samtools loaded into my `bwa` directory. I make sure I'm in the correct directory using `pwd` and load java. I have already loaded samtools so I don't have to do that again.
```
pwd
spack load openjdk@11.0.8_10 
```
I then wrote a for loop to create indexes with `samtools index`.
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
Following that, I changed back into my personal test directory and made a new directory for `gatk`. 
```
mkdir 4_gatk
cd 4_gatk
```
Once in `/pickett_sphinx/teaching/EPP622_2024/test2/analysis/julmer/4_gatk`, I soft linked all of my `.RG.bam` and `.bai` files along with the relevant reference genome files from `/pickett_sphinx/teaching/EPP622_2024/raw_data/genome/`.
```
ln -s ../3_bwa/*-sorted.RG.bam* .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz . 
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi . 
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai . 
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict . 
```
I then wrote a for loop in bash to call variants on each sample. I saved the for loop into `haplotype_caller.sh` using `nano` and then I could just run the command using `bash haplotype_caller.sh`. The following for loop is the one I named `haplotype_caller.sh`. 
```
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
```
That ran! Next I need to find the number of SNPs and Indels for each sample. I can do that using `bcftools` to select non-matching lines. First, I'll load `bcftools`
```
spack load bcftools
```
Then, I can write my for loop in `nano` and name it `SNP_finder.sh`. To run my for loop...
```
for t in *.vcf
do
    BASE=$( basename "$t" | sed 's/.vcf//g')
    echo $BASE

    bcftools stats "$t" > "${BASE}.vcf.stats.txt"
done
```
... all I have to do is...
```
bash SNP_finder.sh 
```
Now, I can combine my `vcf.stats.txt` files into one big file and pull out the desired information using `nano`.
```
grep "" *vcf.stats.txt > stats_files.txt
nano stats_files.txt
```
While using nano to view the `stat_file.txt`, to see the numbers of SNPs and Indels, you can use `^G` to get help, `^V` to page down, and `^Y` to page up.

## IGV (Integrative Genomics Viewer)
Next we will use IGV to view the vcf files. First, we will to `scp` a few of our files into our computer. The files we should 'scp' include:
* solenopsis_invicta_genome.fa
* solenopsis_invicta_genome.fa.fai
* SRR6922141_1-trimmed-sorted.RG.bam
* SRR6922141_1-trimmed-sorted.RG.bam.bai
Now that we've done that, we can open https://igv.org/app/, load our genomes into the "Genome" folder, load our sorted read groups into the "Tracks" folder, and view SNPs and indels.