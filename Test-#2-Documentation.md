# Test #2

Run the essential steps to identify SNPs and indels against the same reference genome we used in class. This includes fastqc, trimming, read mapping, adding read groups, and calling variants per sample using GATK HaplotypeCaller. (You do not need to do any filtering or follow the process of calling gvcfs and combining them for this part of the test; both are addressed in the extra credit opportunity).

1. Document each step of your work. You should make it clear and easy to follow.
    * Create a github account.
    * Create a new repository under your account.
    * Create a wiki for that repository, which will hold your answers to this test. 
    * Explicitly document each command you run with all parameters and arguments. Each command line should be formatted using the wiki markdown for code blocks (backticks). (26 points)
    * Include all the basic information that someone would need to follow your protocol (this type of text is not in a code block). Write a sentence for each step providing a basic explanation for what it is doing (checking quality, mapping reads, etc). Our class labs are a good example to follow. (16 points)
    * For the analysis on sphinx, maintain the same analysis directory structure we used in class with each step in a separate folder. (This should be clear from your wiki documentation and II will be able to see your directory) (10 points)
    * Provide a link to your github wiki so we can see your documentation.
2. Provide a screenshot of fastqc html output of any one of the libraries, just the top is fine, I just want to know you successfully copied it to your computer and opened it (8 points)
3. Provide the # of reads per sample before and after trimming  (8 points)
4. Provide the number of mapped reads (“primary mapped” from flagstat)  and the number of supplemental mappings. (8 points)
5. Number of SNPs and Indels from GATK for each individual sample for chromosome NC_052664.1. (In class we only did chromosome NC_052664.1, stick the same one here) (8 points)
6. Select a single line in one vcf file from one sample for a SNP. Paste the name of the file and that line below.  Take a screenshot of the corresponding SNP in IGV with the sample read mapping (bam file) pulled up as a track. Write a sentence or two about whether the reads visualized in IGV support the genotypes called in the vcf file. (8 points)
7. Select a single line in one vcf file from one sample for an indel. Paste the name of the file and that line below.  Take a screenshot of the corresponding SNP in IGV with the sample read mapping (original bam file, not the realigned bam file) pulled up as a track. Write a sentence or two about whether the reads visualized in IGV support the genotypes called in the vcf file. (8 points)

Submission:
Download this template file [[https://docs.google.com/document/d/1yl0yE0F5EqOjwfv9T73jxM6-OTuzeI9JH1K1QDUmhkU/edit]], fill it in, and upload it to Canvas.

### Extra credit:

1. Do all of the above (fastqc, bwa mem, GATK Haplotype Caller) with for loops, not running each sample individually. (You don’t have to redo the work, just make sure to use for loops above and note on the test that you did so) (8 points)
2. Continue on to joint genotype the samples for the variants on the entire genome (like the class example). Use HaplotypeCaller to produce gvcfs (instead of vcfs) for each sample, combine across samples with CombineGVCFs and filter using the same GATK recommended parameters we used in class ("QD < 2.0","FS > 60.0", "MQ < 40.0","SOR > 4.0" etc). Add to your documentation and give me the # of SNPs and Indels from GATK that pass the filtering steps. (8 points)