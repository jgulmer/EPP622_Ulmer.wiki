# Option 1: Nanopore and Practice Assembly

I have put a set of nanopore reads from Microcitrus australasica in:

```
/lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq
```

Assemble with Flye, calculate statistics with bbmap and BUSCO scores using compleasm. (You can actually use any assembler you want, but you need to pick something appropriate to nanopore reads. Flye is a good option and pretty easy to run)

Document all steps in your github. Keep a sensible folder structure. Do your work in `/lustre/isaac/proj/UTK0318/test3/analysis`

Write up results 
* number of input reads 
* scaffold/contig statistics for each assembly 
* BUSCO/compleasm for assembly 

# Option 2: Structural Variants and VCF Files

Redo the SV calling from the dogwood labs but use Sniffles this time, instead of CuteSV.  

Document all steps in your github. Keep a sensible folder structure. Do your work in `/lustre/isaac/proj/UTK0318/test3/analysis`

Compare the number of detected SVs between CuteSV (the lab) and Sniffles, and specifically, the number of 
* Deletion (DEL)
* Duplication (DUP)
* Insertion (INS)
* Inversion (INV)
* Translocation (TRA)
* Unknown (UNK)