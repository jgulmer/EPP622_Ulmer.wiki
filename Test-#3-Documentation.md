# Nanopore and Practice Assembly

First, we will log on to the Isaac server using `ssh julmer@login.isaac.utk.edu`. Note that anytime `julmer` is used, it can be replaced with your username. We'll change directories into the Test 3 Analysis directory and make our own directory for this project. I'll also make a directory for this portion of the test and name it `citrus`.
```
cd /lustre/isaac/proj/UTK0318/test3/analysis/
mkdir julmer
cd julmer
mkdir citrus
cd citrus
```
## Flye
Our first step is to assemble the Microcitrus australiasica using flye. Let's make a flye directory and move into it. 
```
mkdir 1_flye
cd 1_flye
```

Now we will secure copy the Microcitrus australasica nanopore reads into our `1_flye` directory.
```
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq .
```

We will create a new condo environment and install the flye package from the bioconda channel. 
```
conda create -n flye bioconda::flye
```
When prompted to install the package, type `y` to proceed. Activate flye.
```
conda activate flye
```

Next I made a submission script to for flye to assemble the genome using `nano`.
```
nano flye.qsh
```
```
#!/bin/bash
#SBATCH -J flye
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --output=log.txt
#SBATCH --mail-type=END
#SBATCH --mail-user=julmer@vols.utk.edu

flye \
--nano-raw microcitrus_australasica_nanopore.4.fastq \
 -o microcitrus_australasica_flye.4.fastq 
```
Next we submit the job. We can make sure that it is running using the `squeue` command along with the username flag (`-u`) followed by our username. WARNING: This job takes (_**insert**_)!
```
sbatch flye.qsh
squeue -u julmer
```
**NOT FINISHED**

## BBMAP
Next we will calculate statistics with bbmap. Let's make a new directory for bbmap within the `citrus` directory and name it `2_bbmap`.
```
cd ../
mkdir 2_bbmap
cd 2_bbmap
```
**NOT FINISHED**

## Compleasm
Compleasm will be used to find BUSCO scores for our genome. Let's make a new directory for compleasm within the `citrus` directory and name it `3_compleasm`.
```
cd ../
mkdir 3_compleasm
cd 3_compleasm
```

Write up results 
* number of input reads 
* scaffold/contig statistics for each assembly 
* BUSCO/compleasm for assembly 


# Option 2: Structural Variants and VCF Files

First we will make a `dogwood` directory inside of our username at `/lustre/isaac/proj/UTK0318/test3/analysis/julmer`.
```
cd /lustre/isaac/proj/UTK0318/test3/analysis/julmer
mkdir dogwood
cd dogwood
```
Once in the our `dogwood` directory, we need to link the dogwood ____ files.
```
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/analysis/julmer/2_minimap2/CherBrave_Run1.bam
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/analysis/julmer/2_minimap2/CherBrave_Run1.bam.bai
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11.fasta
```
We also need to install the `sniffles` package.
```
conda create -n sniffles bioconda::sniffles
```
When prompted to install the package, type `y` to proceed. Activate sniffles.
```
conda activate sniffles
```

```
nano sniffles.qsh
```
```
#!/bin/bash
#SBATCH -J flye
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --output=log.txt
#SBATCH --mail-type=END
#SBATCH --mail-user=julmer@vols.utk.edu

sniffles --input CherBrave_Run1.bam --vcf CherBrave_Run1.sniffles.vcf
```

Now we will view the stats using `survivor`. This program is really fast, so we don't have to use a slurm script.
```
mkdir 2_survivor
cd 2_survivor


```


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