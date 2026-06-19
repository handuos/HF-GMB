## About this repository
* This repository contains custom code for Gut microbiome shifts in chronic systolic heart failure are associated with disease severity and clinical improvement

## System requirements
* R version: 4.5.0
* Platform: RStudio recommended
* Memory: Minimum 8GB RAM recommended for large dataset analyses

## Data access 
All datasets are publicly available on Figshare: https://doi.org/10.6084/m9.figshare.30422413.


## Code organization
The code is organized sequentially to match the manuscript presentation. Details of each code section are provided below

### Setup and data loading 

1. Install and load required packaged (included)
2. Download datasets from Figshare
3. Import and combine datasets
4. Variable type conversion and cleaning
5. Create subset datasets (e.g., HF only, limited microbiome)

###	HF vs healthy gut microbiome comparisons
1. Indices for different taxonomic levels, pathways, metabolites (predicted and measured) are provided
2. Linear mixed model code to create result tables. Note: Execute separately for each taxonomic level/pathway/metabolite data
3. Beta diversity analysis using Bray-Curtis, unweighted and weighted UniFrac (Includes code for generating figures)
4. GSEA analysis on pathway data (Includes code for generating figures)

### HF vs healthy cytokine comparisons (linear mixed model)

###	Cytokine-gut microbiome correlations by cohort
1.	Shown for pathway level data; for genus level data, colun indices for genera (above) should be used
2.	Includes code for hierarchical clustering and heatmaps

### Multi-omic classification model
1. Includes data cleaning, dataset splitting into training and validation, model training and validation
2. Includes code for generating AUC and feature prominence figures

### HF severity and gut microbiome
1.	Using dataset that includes HF patients only and limited gut microbiome dataset
2.	Nested linear mixed models that iterate through individual HF severity metrics for each taxonomic or pathway level
3.	Note: Execute separately for each taxonomic/pathway level
###	 HF medications and gut microbiome
1.	Linear mixed model focused on digoxin, diuretics, and mineralocorticoid receptor antagonist (Note: Execute separately for each taxonomic/pathway level against each of the medications)

### HF severity and multi-omic analysis
1.	Linear mixed model that iterates through individual HF severity metrics with each multi-omic dataset (cytokines, untargeted metabolomic and targeted lipidomics data)

###	 HF severity and bile acids
1.	Generation of combined and ratio variables
2.	Linear mixed model analyzing bile acids and their composite/ratio variables against HF severity metrics

###	 Longitudinal change in the gut microbiome and multiomics
1.	Data filtering to only patients who have follow-up visits (n=26)
2.	Analysis of each taxonomic and pathway level dataset, cytokines, metabolomics and lipidomics dataset

###	 HF improvement and gut microbiome
1.	Clinical improvement variables are shown
2.	Linear mixed model analysis between gut microbial features and individual improvement variables

### Bifidobacterium multiomic associations
1.	Linear mixed model analysis of associations between Bifidobacterium relative abundance and different multi-omic datasets (cytokines, metabolites, lipids)

##Authors and contact
â€¢	Petra Mamic (mamic@stanford.edu)
â€¢	Handuo Shi (handuo@stanford.edu)
