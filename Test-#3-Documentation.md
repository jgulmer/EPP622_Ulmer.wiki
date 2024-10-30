# Option 1: Nanopore and Practice Assembly

First, we will log on to the Isaac server using `ssh julmer@login.isaac.utk.edu`

Note that anytime `julmer` is used, it can be replaced with your username.

We'll change directories into the Test 3 Analysis directory and make our own directory for this project. I'll also make a directory for this portion of the test and name it `citrus`.
```
cd /lustre/isaac/proj/UTK0318/test3/analysis/
mkdir julmer
cd julmer
mkdir citrus
cd citrus
```

Now we will secure copy the Microcitrus australasica nanopore reads.
```
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq .
```

Assemble with Flye, calculate statistics with bbmap and BUSCO scores using compleasm. (You can actually use any assembler you want, but you need to pick something appropriate to nanopore reads. Flye is a good option and pretty easy to run)
--nano-raw
conda create -n flye bioconda::flye

Document all steps in your github. Keep a sensible folder structure. Do your work in `/lustre/isaac/proj/UTK0318/test3/analysis`

Write up results 
* number of input reads 
* scaffold/contig statistics for each assembly 
* BUSCO/compleasm for assembly 



# Option 2: Structural Variants and VCF Files

https://github.com/fritzsedlazeck/Sniffles
te
Redo the SV calling from the dogwood labs but use Sniffles this time, instead of CuteSV.  

Document all steps in your github. Keep a sensible folder structure. Do your work in `/lustre/isaac/proj/UTK0318/test3/analysis`

Compare the number of detected SVs between CuteSV (the lab) and Sniffles, and specifically, the number of 
* Deletion (DEL)
* Duplication (DUP)
* Insertion (INS)
* Inversion (INV)
* Translocation (TRA)
* Unknown (UNK)