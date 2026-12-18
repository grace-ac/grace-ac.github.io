---
layout: post
title: Multispeces - Day 12 New Enrichment Plots
date: '2026-12-17'
categories: [MultiSpecies]
---
New plots - see details in post. 

I made some updated/better plots today of the significantly (Benjamini-Hochberg p-value <0.05) enriched biological processes from each species from their respected Day 12 DEG lists (comparing SSWD-exposed to control individuals at time point Day 12). The background for each was the GO IDs associated with each respective species' gene count matrix.  

Pycno code: [here](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/43-pycno-D12-DESeq2-topGO.Rmd)    

Pisaster code: [here](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/44-pisaster-D12-DESeq2-topGO.Rmd)   

Dermasterias code: [here](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/45-derm-D12-DESeq2-topGO.Rmd)     

Making a combined plot - code: [here](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/51-results-tables-and-figs.Rmd) 

Plots: 

_For each plot, the y-axis is the significantly (BH-corrected p-value < 0.05) enriched biological process relative to the species' gene count matrix GO IDs. The x-axis is the Gene Ratio, which was calculated by dividing the number of DEGs in that species for the Day 12 control-vs-exposed analysis by the total number of genes in that species' gene count matrix annotated by that same GO ID/term. The color of the lollipop point corresponds to the BH-corrected pvalue level_ 

_P. helianthoides_    

![img](../notebook-images/2026-12-17/pycD12_enrichment_terms-BH_allsigenrich-2.png)

_P. ochraceus_     

![img](../notebook-images/2026-12-17/pisaD12_enrichment_terms-BH_allsigenrich-2.png)

_D. imbricata_     

![img](../notebook-images/2026-12-17/derD12_enrichment_terms-BH_allsigenrich-3.png)

I also made a plot that combines the three plots into one (figure below). I'm not sure if this one is "legal" or whatever, because the enrichment is unique to each species' gene count matrix... so it might not make sense to include it all on one plot. 

![img](../notebook-images/2026-12-17/allspeciesD12_enrichment_terms-BH_allsigenrich.png)




