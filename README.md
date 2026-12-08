# RNA-seq Differential Expression Analysis with DESeq2

## Research Question
What genes are differentially expressed in human airway smooth muscle cells treated with dexamethasone vs untreated?

## Dataset
- Data: `airway` dataset (human airway smooth muscle cells, 8 samples: 4 treated, 4 untreated)
- Method: DESeq2 in R

## Pipeline
Counts -> DESeq2 -> Volcano / PCA / Heatmap -> clusterProfiler GO Enrichment

## Key Results
- **Total significant genes (padj < 0.05, |log2FC| > 1): 1011**
- Top gene: ENSG00000152583 (log2FC = -4.57)
- Top GO Biological Processes:
    - Extracellular matrix organization
    - Muscle system process
    - Response to oxygen levels

## Files
- `scripts/02_deseq2_analysis.R` - Full analysis code
- `results/tables/significant_genes.csv` - 1011 DEGs
- `results/tables/GO_enrichment.csv` - GO results

## How to Reproduce
1. Clone repo
2. Open project in RStudio
3. Source `scripts/02_deseq2_analysis.R`