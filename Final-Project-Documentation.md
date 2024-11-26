# Differentially Expressed Genes in Male and Female Bovine Blastocysts

## Background

## Methods

Loading count data
```
cts <- fread("~/Desktop/Research/VytelleData/vytelle_countData.csv", data.table = FALSE)
rownames(cts) <- cts$V1
genes = cts$V1
cts = cts[,-1]
```
Loading metadata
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
Reordering column names of cts to match row names of coldata
```
coldata <- coldata[match(colnames(cts), rownames(coldata)), ]
```
Creating DESeq2 dataset
```
dds <- DESeqDataSetFromMatrix(countData = cts,
                              colData = coldata,
                              design= ~ embryo_sex + embryo_collection_date + sire + stage + grade + type)
```
Running DE analysis
```
dds <- DESeq(dds)
resultsNames(dds)
```
Get normalized reults of dds
```
res_shrunk <- lfcShrink(dds, coef="embryo_sex_male_vs_female", type="apeglm")
```
Identifies significant genes (p-values <0.05 and log2 fold changes >1 or <-1)
```
res_sig <- res_shrunk[which(res_shrunk$padj < 0.05 & 
  (res_shrunk$log2FoldChange > 1 | res_shrunk$log2FoldChange < -1)), ]
nrow(res_sig)
```

Enhanced Volcano plot
```
library(EnhancedVolcano)
EnhancedVolcano(res_shrunk,
                lab = rownames(res_shrunk),
                x = 'log2FoldChange',
                xlab = bquote('Log'['2'] ~ 'fold change'),
                y = 'padj',
                ylab = bquote('-Log'['10'] ~ 'adjusted p-value'),
                title = "Volcano Plot",
                subtitle = "Females v. Males")
```
Gprofiler2
```
library(gprofiler2)
```
Make a list of significant genes
```
sig_genes <- rownames(res_sig)
```
Enrichment analysis (Bos taurus) and plot with all data sources and plot
```
gost_res_bt <- gost(query = sig_genes,
                    organism = "btaurus",
                    sources = c("GO:MF","GO:CC","GO:BP","HP","KEGG","REAC","MIRNA","CORUM","WP"))
gostplot(gost_res_bt, capped = TRUE, interactive = TRUE)
```

## Conclusion
