# Test #2
 **Need to edit these because I put them in the wrong directory until skewer**
## Fastqc
* Before beginning the assignment, I logged on to my sphinx account on the command line
* Changed my directory to /pickett_sphinx/teaching/EPP622_2024/test2/analysis/julmer
``` 
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/julmer
mkdir t2_fastqc/
```
* I then linked the fastq files to my directory with the following code and made sure they were there
```
ln -s ../../../test2/raw_data/*fastq .
ls
```
* Then I loaded fastqc and ran all of the fastq files through it.
```
spack load fastqc
fastqc *.fastq
```
* Fastqc outputs results in `.zip` and `.html` formats which we can't inspect on Sphinx, so I copied it onto my computer
```
scp julmer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/analyses/julmer/t2_fastqc/\*html .
```
* I then opened the files on my computer using the finder application

## Skewer
* Made a skewer directory and change into it
```
mkdir 2_skewer
cd 2_skewer
```

## IGV
* igv.org.app
* have to scp your files into your computer (bam and bam.bai)
* 

## 
* VCF file tells you where there are SNPs and indwells