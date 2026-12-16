---
layout: post
title: Multispeces - Result Updates for each Species
date: '2026-12-15'
categories: [MultiSpecies]
---
I re-ran and ran for each species 6 DEG analyses with low-count genes removed and enrichment with BH-corrected p-values. See post for details. 

# The 6 DEG Analyses: 

condition = treatment (control or SSWD-exposed)    
day = time points (day 6 or day 12)      

1. Comparing condition combining time points           
2. Controlling for day and comparing condition (design: ~ day + condition)     
3. Contrast on No. 2 (this is the same as design: ~ condition + day)      
4. Interaction between condition and day (design: ~ condition + day + condition:day)     
5. Day 6 samples: control vs. exposed    
6. Day 12 samples: control vs. exposed    

- For each DEG list, they were annotated with the respective species' BLAST output and uniprot/GO.         
- Then, each list was used in enrichment, with the background being the gene count matrix annotation and the list being the annotation for the DEG list.      
- Enriched terms were adjusted using the Benjamin-Hochberg correction, and any that were <0.05 were considered significantly enriched.    

# _Pycnopodia helianthoides_      
[Code](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/47-pycno-DESeq2-topGO-allothers.Rmd): for comparisons 1-5     

[Code](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/43-pycno-D12-DESeq2-topGO.Rmd): for comparison 6 (Day 12: control vs. exposed)     


## Results:      

### Comparison analyzed and the annotated DEG lists:       
1. 1988 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/47-pycno-DESeq2-topGO-allothers/DEGlist_pycno_controlVexposed_lowct-filtered_annot.tab))        
2. 2336 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/47-pycno-DESeq2-topGO-allothers/DEGlist_pycno_CvEwithDay-removed-lowcounts-annot.tab))        
3. 802 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/47-pycno-DESeq2-topGO-allothers/DEGlist_pycno_CvEwithDay-contrast-removed-lowcounts-annot.tab))        
4. 4058 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/47-pycno-DESeq2-topGO-allothers/DEGlist_pycno_interaction-removed-lowcounts-annot.tab))     
5. 59 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/47-pycno-DESeq2-topGO-allothers/DEGlist_pycno_Day6-remove-low-counts-annot.tab))      
6. 5224 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/43-pycno-D12-DESeq2-topGO/DEGlist_pycno_controlVexposed_D12-filtered_annot.tab))      

### Enrichment for each comparison:        
1. 1 enriched term with BH-correct p-value <0.05 ([enrichment](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/47-pycno-DESeq2-topGO-allothers/pycno-p05_BH_GO-lowcountgenes-removed_CvE.csv))      
2. 1 enriched term with BH-correct p-value <0.05  ([enrichment](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/47-pycno-DESeq2-topGO-allothers/pycno-controllingforday-p05_BH_enrichment-lowcountgenes-removed.csv))        
3. No significantly enriched terms     
4. 4 enriched terms with BH-corrected p-value < 0.05 ([enrichment](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/47-pycno-DESeq2-topGO-allothers/pycno-interaction-p05_BH_enrichment-lowcountgenes-removed.csv))     
5. No significantly enriched terms     
6. 4 enriched terms with BH-corrected p-value < 0.05 ([enrichment](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/43-pycno-D12-DESeq2-topGO/p05_BH_reduced_GO_and_parent-lowcountgenes-removed.csv))       

### Lists of DEGs associated with significantly enriched terms 

[Code](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/50-DEGs-for-enriched-terms.Rmd)

There is only significant enriched (BH-corrected p-value <0.05) for comparisons 1, 2, 4, and 6. 

1. 10 DEGs associated with the 1 enriched term ([list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/50-DEGs-for-enriched-terms/pycno_DEGs_associated_CvE.tab))     
2. 39 DEGs associated with the 1 enriched term ([list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/50-DEGs-for-enriched-terms/pycno_DEGs_associated_CvEwithDay.tab))    
4. 170 DEGs associated with the 4 enriched terms ([list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/50-DEGs-for-enriched-terms/pycno_DEGs_associated_interaction.tab))    
6. 177 DEGs associated with the 4 enriched terms ([list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/50-DEGs-for-enriched-terms/pycno_DEGs_associated_D12.tab))     


# _Pisaster ochraceus_     
[Code](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/48-pisaster-DESeq2-topGO-allothers.Rmd): for comparisons 1-5     

[Code](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/44-pisaster-D12-DESeq2-topGO.Rmd): for comparison 6 (Day 12: control vs. exposed)     


## Results: 

### Comparison analyzed and the annotated DEG lists:       
1. 2151 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/48-pisaster-DESeq2-topGO-allothers/DEGlist_pisaster_controlVexposed_lowct-filtered_annot.tab))        
2. 2901 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/48-pisaster-DESeq2-topGO-allothers/DEGlist_pisaster_CvEwithDay-removed-lowcounts-annot.tab))        
3. 405 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/48-pisaster-DESeq2-topGO-allothers/DEGlist_pisaster_CvEwithDay-contrast-removed-lowcounts-annot.tab))        
4. 682 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/48-pisaster-DESeq2-topGO-allothers/DEGlist_pisaster_interaction-removed-lowcounts-annot.tab))     
5. 11 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/48-pisaster-DESeq2-topGO-allothers/DEGlist_pisaster_Day6-remove-low-counts-annot.tab))      
6. 3918 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/44-pisaster-D12-DESeq2-topGO/DEGlist_pisaster_controlVexposed_D12-filtered_annot.tab))      

### Enrichment for each comparison:        
1. 2 enriched terms with BH-correct p-value <0.05 ([enrichment](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/48-pisaster-DESeq2-topGO-allothers/pisaster-p05_BH_GO-lowcountgenes-removed_CvE.csv))      
2. 13 enriched terms with BH-correct p-value <0.05  ([enrichment](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/48-pisaster-DESeq2-topGO-allothers/pisaster-controllingforday-p05_BH_enrichment-lowcountgenes-removed.csv))        
3. 1 enriched term with BH-corrected p-value < 0.05 ([enrichment](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/48-pisaster-DESeq2-topGO-allothers/pisaster-p05_BH_GO-lowcountgenes-removed_contrast.csv))         
4. No significantly enriched terms           
5. No significantly enriched terms     
6. 3 enriched terms with BH-corrected p-value < 0.05 ([enrichment](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/44-pisaster-D12-DESeq2-topGO/p05_BH_reduced_GO_and_parent-lowcountgenes-removed.csv))      

### Lists of DEGs associated with significantly enriched terms 

[Code](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/50-DEGs-for-enriched-terms.Rmd)

There is only significantly enriched (BH-corrected p-value < 0.05) terms for comparisons 1, 2, 3, and 6

1. 47 DEGs associated with the 1 enriched term ([list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/50-DEGs-for-enriched-terms/pisaster_DEGs_associated_CvE.tab))      
2. 191 DEGs associated with the 13 enriched terms ([list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/50-DEGs-for-enriched-terms/pisaster_DEGs_associated_CvEday.tab))     
3. 26 DEGs associated with the 1 enriched term ([list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/50-DEGs-for-enriched-terms/pisaster_DEGs_associated_contrast.tab))     
6. 90 DEGs associated with the 3 enriched terms ([list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/50-DEGs-for-enriched-terms/pisaster_DEGs_associated_D12.tab))     

# _Dermasterias imbricata_     
[Code](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/49-derm-DESeq2-topGO-allothers.Rmd): for comparisons 1-5     

[Code](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/45-derm-D12-DESeq2-topGO.Rmd): for comparison 6 (Day 12: control vs. exposed)     


## Results: 

### Comparison analyzed and the annotated DEG lists:       
1. 338 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/49-derm-DESeq2-topGO-allothers/DEGlist_derm_controlVexposed_lowct-filtered_annot.tab))        
2. 706 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/49-derm-DESeq2-topGO-allothers/DEGlist_derm_CvEwithDay-removed-lowcounts-annot.tab))        
3. 1947 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/49-derm-DESeq2-topGO-allothers/DEGlist_derm_CvEwithDay-contrast-removed-lowcounts-annot.tab))        
4. 486 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/49-derm-DESeq2-topGO-allothers/DEGlist_derm_interaction-removed-lowcounts-annot.tab))     
5. 0 DEGs       
6. 2803 DEGs ([annotated DEG list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/45-derm-D12-DESeq2-topGO/DEGlist_dermasterias_controlVexposed_D12-filtered_annot.tab))      

### Enrichment for each comparison:        
1. No significantly enriched terms             
2. No significantly enriched terms               
3. 1 significantly enriched term with BH-corrected p-value < 0.05 ([enrichment](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/49-derm-DESeq2-topGO-allothers/derm-p05_BH_GO-lowcountgenes-removed_contrast.csv))           
4. No significantly enriched terms            
5. No significantly enriched terms      
6. 3 enriched terms with BH-corrected p-value < 0.05  ([enrichment](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/45-derm-D12-DESeq2-topGO/p05_BH_reduced_GO_and_parent-lowcountgenes-removed.csv))       

### Lists of DEGs associated with significantly enriched terms 

[Code](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/50-DEGs-for-enriched-terms.Rmd)

There are only significantly enriched (BH-corrected p-value < 0.05) for comparisons 3 and 6

3. 19 DEGs associated with the 1 enriched term ([list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/50-DEGs-for-enriched-terms/derm_DEGs_associated_contrast.tab))      
6. 55 DEGs associated with the 3 enriched terms ([list](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/50-DEGs-for-enriched-terms/derm_DEGs_associated_D12.tab)) 


# Multi-species Paper - Up Next: 

1. Fix figures in my paper (bigger text, etc.)    
2. Double-check all numbers for DEG lists, annoatations, etc. etc.     
3. Finish discussion 
