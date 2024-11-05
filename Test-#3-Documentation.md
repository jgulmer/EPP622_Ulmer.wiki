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
Our first step is to assemble the _Microcitrus australiasica_ using flye. Let's make a flye directory, move into it, and secure copy the _Microcitrus australasica_ nanopore reads. 
```
mkdir 1_flye
cd 1_flye
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq .
```
We can count the number of input reads using the `grep` function.
```
grep -c '@' microcitrus_australasica_nanopore.4.fastq 
```
**506824 input reads!**

We will create a new `conda` environment and install the `flye` package from the `bioconda` channel. When prompted to install the package, type `y` to proceed. Then activate `flye`.
```
conda create -n flye bioconda::flye
conda activate flye
```

Next we can make an sbatch script for flye to assemble the genome using `nano`.
```
nano flye.qsh
```
```
#!/bin/bash
#SBATCH -J flye
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --output=log.txt
#SBATCH --mail-type=END
#SBATCH --mail-user=julmer@vols.utk.edu

flye \
--nano-raw microcitrus_australasica_nanopore.4.fastq \
--out-dir flye_results
```
When we submit the job, we can make sure that it is running using the `squeue` command along with the username flag (`-u`) followed by our username. WARNING: This job took about fifteen hrs for me!
```
sbatch flye.qsh
squeue -u julmer
```
Once this is finished running, it will give you a directory with a few different files including the `assembly.fasta` which is the final assembly containing contigs and possibly scaffolds, `assembly_graph.gfa` and `assembly_graph.gv` files, `assembly_info.txt` which contains extra information about contigs, and a few other files. 
```
ls flye_results
```
We are interested in the `assembly.fasta` for our next step.

## BBMap
Next we will calculate statistics with bbmap. Let's install and run BBMap on our fasta file.
```
conda create -n bbmap bioconda::bbmap
conda activate bbmap
stats.sh in=assembly.fasta > assembly.stats
```
Now we can view the `stats` file using `cat`.
```
cat assembly.stats
```
**There are 639 scaffolds/contigs!**

## Compleasm
Compleasm will be used to find BUSCO scores for our genome. Let's make a new directory for compleasm within the `citrus` directory and name it `2_compleasm`.
```
cd ../../
mkdir 2_compleasm
cd 2_compleasm
```
Now we will install and activate compleasm and link our fasta file.
```
conda create -n compleasm bioconda::compleasm
conda activate compleasm
ln -s ../1_flye/flye_results/assembly.fasta .
```
To run `compleasm`, we will need to make an `sbatch` script. We will download the `embryophyta` (land plant) database to compare our `fasta` file to.
```
nano compleasm.qsh
```
```
#!/bin/bash
#SBATCH -J compleasm
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=julmer@utk.vols.edu

eval "$(conda shell.bash hook)"
conda activate compleasm
compleasm download embryophyta
compleasm \
                run \
                -a assembly.fasta \
                -o assembly.compleasm \
                -t 10 \
                -l embryophyta
```
Now we will submit our job and make sure it is running. This took about ten minutes for me.
```
sbatch compleasm.qsh
squeue -u julmer
```
This creates an output directory named `assembly.compleasm` that we can `cd` into to view our results. 
```
cd assembly.compleasm
cat summary.txt
```
**These are our compleasm results!**
| Gene Description | Percentage | Actual |
| :--- | :---: | :---: |
| Single Copy Complete | 11.65% | 188 |
| Duplicated Complete | 0.81% | 13 |
| Fragmented (subclass 1) | 0.50% | 8 |
| Fragmented (subclass 2) | 0.00% | 0 |
| Missing | 87.05% | 1405 |
| Total | 100% | 1614 |


***

# Structural Variants and VCF Files

First we will make a `dogwood` directory inside of our personal Test #3 analysis directory at `/lustre/isaac/proj/UTK0318/test3/analysis/julmer`. While we're at it, let's make a `minimap2` directory.
```
cd /lustre/isaac/proj/UTK0318/test3/analysis/julmer
mkdir dogwood
cd dogwood
mkdir 1_minimap2
cd 1_minimap2
```
Once in the our `1_minimap2` directory, we can install and activate `minimap2`.
```
conda create -n minimap2 bioconda::minimap2
conda activate minimap2
```
Then we need to link the Cherokee Brave dogwood fastq file and Appalachian Spring (Chromosome 11) reference genome.
```
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run1_m64310e_211208_183918.fastq.gz
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11* .
```
Next we will write a script to run `minimap2`.
```
nano minimap2.qsh
```
```
#!/bin/bash
#SBATCH -J minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=julmer@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate minimap2
minimap2 -ax map-hifi -t 47 AppSpring_1.0.0_Hap1.Chr11.mmi CherBrave_Run1_m64310e_211208_183918.fastq.gz > CherBrave_Run1.sam
```
Let's submit our script and make sure it is running. This took about 45 minutes for me.
```
sbatch minimap2.qsh
squeue -u julmer
```
Now we need to convert the `sam` output file into `bam` format. We can do this using a `sbatch` script. This takes about 10 minutes.
```
nano samtools.qsh
```
```
#!/bin/bash
#SBATCH -J samtools
#SBATCH --nodes=1
#SBATCH --cpus-per-task=7
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:30:00
#SBATCH --mem=28G
#SBATCH --mail-type=END
#SBATCH --mail-user=julmer@utk.edu

module load samtools
samtools sort -m 4G -@ 6 -o CherBrave_Run1.bam CherBrave_Run1.sam
samtools flagstat CherBrave_Run1.bam > CherBrave_Run1.stats
samtools index -@ 6 CherBrave_Run1.bam     
```
Now we can make sure our output file has content using the `ls -lh` command.
```
ls -lh *bam
```
Mine has about 23G of data! 

## CuteSV

For our assignment, we need to compare calling structural variants with CuteSV and Sniffles. Let's start by making a new CuteSV directory.
```
cd ../
mkdir 2_cutesv
cd 2_cutesv
```
We need to link the `bam` files we just made along with the Chromosome 11 reference genome `fasta` file.
```
ln -s ../1_minimap2/*bam .
ln -s ../1_minimap2/*bai .
ln -s ../1_minimap2/*fasta .
```
If you haven't already, now you need to download the `CuteSV` package and activate it.
```
conda create -n cutesv bioconda::cutesv
conda activate cutesv
```
Now we can create a `sbatch` script to run CuteSV. This is super quick and only takes about a minute!
```
nano cutesv.qsh
```
```
#!/bin/bash
#SBATCH -J cutesv 
#SBATCH --nodes=1
#SBATCH --cpus-per-task=11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=julmer@utk.edu

eval "$(conda shell.bash hook)"
conda activate cutesv 
# Create output directory if it doesn't exist
mkdir -p cuteSV_tmp

cuteSV \
--max_cluster_bias_INS 1000 \
--diff_ratio_merging_INS 0.9 \
--max_cluster_bias_DEL 1000 \
--diff_ratio_merging_DEL 0.5 \
--threads 10 \
--genotype \
CherBrave_Run1.bam \
AppSpring_1.0.0_Hap1.Chr11.fasta \
CherBrave_Run1.gt.vcf \
./cuteSV_tmp
```
We will use `SURVIVOR` to get stats on the output file.
```
conda create -n survivor bioconda::survivor
conda activate survivor
SURVIVOR stats CherBrave_Run1.gt.vcf -1 -1 -1 CherBrave_Run1.gt.vcf.stats
```
And there are our stats!
```
Tot     DEL     DUP     INS     INV     TRA
38139   19912   389     17676   162     0
```

## Sniffles

Now let's make a `sniffles` directory.
```
cd ../
mkdir 3_sniffles
cd 3_sniffles
```
We also need to install the `sniffles` package. When prompted to install the package, type `y` to proceed. Activate sniffles.
```
conda create -n sniffles bioconda::sniffles
conda activate sniffles
```
Just like for CuteSV, we need to link our `bam` files and the reference `fasta`.
```
ln -s ../1_minimap2/*bam .
ln -s ../1_minimap2/*bai .
ln -s ../1_minimap2/*fasta .
```
Now we need to make a script to run `sniffles`. This took about 8 minutes.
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
Now we can see our results using `SURVIVOR` again!
```
conda activate survivor
SURVIVOR stats CherBrave_Run1.sniffles.vcf -1 -1 -1 CherBrave_Run1.sniffles.vcf.stats
```
These our stats!
```
Tot     DEL     DUP     INS     INV     TRA
44367   17554   470     24575   1768    0
```
If we wanted to compare the number of detected SVs between CuteSV and Sniffles, we can make a table. 
| Type of SV | CuteSV | Sniffles |
| :--- | :---: | :---: |
| Deletion (DEL) | 19912 | 17554 |
| Duplication (DUP) | 389 | 470 |
| Insertion (INS) | 17676 | 24575 |
| Inversion (INV) | 162 | 1768 |
| Translocation (TRA) | 0 | 0 |
| Unknown (UNK) | ~ | ~ |
| Total SVs | 38139 | 44367 |