# Differentially Expressed Genes in Male and Female Bovine Blastocysts

## Background

In a previous UTIA heterosis study, researchers collected, cleaned, trimmed, and aligned RNA-seq data for over three hundred seven-day post fertilization beef cattle blastocysts. In that study, embryo sex was found to be a larger driver of gene expression differences than breed composition, which led our lab to reexamine the previous data and dive deeper into differentially expressed genes among male and female bovine blastocysts.

## Methods
### Set Up Your Environment 
First, we need to launch RStudio and create a new file. We can save this file into a working directory and use a descriptive name, like `julmerFinalProject.qmd`, to be able to find it later. 

### Load Packages
For this code I used multiple previously installed R packages. You can install these packages using the `install.packages()` function and then load them using the `library()` function.
```
library(data.table)
library(readxl)
library(dplyr)
library(tibble)
library(DESeq2)
library(EnhancedVolcano)
library(ggplot2)
library(gprofiler2)
```

### Load Count Data and Metadata
We can use `fread` to read in our CSV file of count data into a data frame. This code also assigns a name the first column of gene names and then removes it to eliminate redundancy.
```
cts <- fread("~/Desktop/Research/VytelleData/vytelle_countData.csv", data.table = FALSE)
rownames(cts) <- cts$V1
genes = cts$V1
cts = cts[,-1]
```
We will use `read_excel` to load our metadata and convert it into a useable format for DESeq to analyze.
```
coldata <- read_excel("~/Desktop/Research/VytelleData/Vytelle_sexed_meta.xlsx") %>% 
  # dplyr::select(-sire_Type) %>% 
  mutate(iid = individual_id) %>% 
  column_to_rownames("iid") %>% 
  mutate(embryo_collection_date = as.factor(embryo_collection_date),
         stage = as.factor(stage),
         grade = as.factor(grade),
         # type = as.factor(type),
         sire_breed = as.factor(sire_breed), 
         breed_type = case_when(sire_breed == "Angus" & embryo_collection_date == "12062023" ~ "PB_Angus",
                                sire_breed == "Brahman" & embryo_collection_date == "12062023" ~ "F1_BR_AN",
                                sire_breed == "Angus" & embryo_collection_date == "100623" ~ "F1_AN_BR",
                                sire_breed == "Brahman" & embryo_collection_date == "100623" ~ "PB_Brahman"),
         sire = as.factor(sire),
         embryo_sex = as.factor(embryo_sex), 
         breed_type = as.factor(breed_type), 
         type = as.factor(type))
```
### Synchronize Data
DESeq will only work for count data and metadata that are aligned in a specific format. Count data must have individuals as columns and genes as rows, while metadata must have individuals as rows and descriptive factors as columns. The individuals must also be in the same order, so we should reorder the column names of `cts` to match row names of `coldata`.
```
coldata <- coldata[match(colnames(cts), rownames(coldata)), ]
```
### DESeq2 Analysis
We will need to create a DESeq2 dataset with count and metadata inputs before running the DESeq2 program. We also have to specify that `embryo_sex` will be our variable of interest and other variables should be controlled for.
```
dds <- DESeqDataSetFromMatrix(countData = cts,
                              colData = coldata,
                              design= ~ embryo_sex + embryo_collection_date + sire + stage + grade + type)
```
Now that we have created a dataset, we can run DESeq2 to detect DEGs!
```
dds <- DESeq(dds)
resultsNames(dds)
```
Once this runs, we can retrieve the normalized results which will be easier to interpret.
```
res_shrunk <- lfcShrink(dds, coef="embryo_sex_male_vs_female", type="apeglm")
```
### Identify Significant Genes
We determined that genes with p-values <0.05 and log2 fold changes >1 or <-1 would be significant for this study. We can use the following code to save the significant genes into a new object and see how many genes meet our criteria.
```
res_sig <- res_shrunk[which(res_shrunk$padj < 0.05 & 
  (res_shrunk$log2FoldChange > 1 | res_shrunk$log2FoldChange < -1)), ]
nrow(res_sig)
```
### Visualize Results
To see the DEGs, we can create an enhanced volcano plot. This code will make a graph of all of our genes with lines to represent our threshold significance values. Genes farther to the right of this diagram are over expressed in males when compared to females while the opposite will be true of genes farther to the left.
```
EnhancedVolcano(res_shrunk,
                lab = rownames(res_shrunk),
                x = 'log2FoldChange',
                xlab = bquote('Log'['2'] ~ 'fold change'),
                y = 'padj',
                ylab = bquote('-Log'['10'] ~ 'adjusted p-value'),
                title = "Volcano Plot",
                subtitle = "Females v. Males")
```
We can adjust the dimensions of this volcano plot to make it more readable.
```
ggsave("volcanoplot.png", height = 10, width = 10)
```
### Enrichment Analysis
We used Gprofiler2 to perform functional enrichment analysis. We need to make a new list of significant genes that meet the formatting requirements to be able to utilize Gprofiler2.
```
sig_genes <- rownames(res_sig)
```
Now we can actually perform the Enrichment analysis. We have to specify we want to use the _Bos taurus_ genome and all of the ontology sources available for our species. This code will also create an interactive plot that allows us to see gene names, p-values, and brief descriptions of their functions.
```
gost_res_bt <- gost(query = sig_genes,
                    organism = "btaurus",
                    sources = c("GO:MF","GO:CC","GO:BP","HP","KEGG","REAC","MIRNA","CORUM","WP"))
gostplot(gost_res_bt, capped = TRUE, interactive = TRUE)
```
To make more sense of the graph, we can also create a table of the results.
```
gost_res_bt$result %>%
  View()
```
## Conclusion
From the above data analysis, we saw wide scale differences in gene expression and detected ontologies for GABA-A receptor activity and receptor complex, response to stimulus, and X-linked inheritance in male and female 7-day blastocysts. In the near future we plan to dive deeper into the functional biologies of each of these ontologies to develop downstream knowledge of how male and female mammals prioritize specific functions.