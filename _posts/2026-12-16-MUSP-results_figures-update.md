---
layout: post
title: Multispeces - GOSlim and Orthogroup Figures Updates
date: '2026-12-16'
categories: [MultiSpecies]
---
Updated results figures for the multi-species paper - see details in post. 

# GOSlim Assignments

Re-ran old code specifically for Day 12 DEG lists to update GOSlim tables and figures

## Step 1: [23-deglists-GOSlim.Rmd](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/23-deglists-GOSlim.Rmd) --> get GOSlim categories for each DEG list (see yesterday's post [here](https://grace-ac.github.io/updated_MUSP-results/))     

### Results: 

[_P. helianthoides_ Day 12 DEG list GOSlim terms](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/23-deglists-GOSlim/GOSlim-DEGlist_pycno_controlVexposed_annot_DAY12.tab)      

[_P. ochraceus_ Day 12 DEG list GOSlim terms](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/23-deglists-GOSlim/GOSlim-DEGlist_pisaster_controlVexposed_annot_DAY12.tab) 

[_D. imbricata_ Day 12 DEG list GOSlim terms](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/23-deglists-GOSlim/GOSlim-DEGlist_pycno_controlVexposed_annot_DAY12.tab)


## Step 2: [24-degs-orthologs.Rmd](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/24-degs-orthologs.Rmd) -- > get orthogroups assigned to lists of DEGs     

### Results: 

[project-pycno-multispecies-2023/output/24-degs-orthologs](https://github.com/grace-ac/project-pycno-multispecies-2023/tree/main/output/24-degs-orthologs) contains all DEG lists with an added column of the orthogroups. 

## Step 3: [25-degs-orth-GOSlim.Rmd](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/25-degs-orth-GOSlim.Rmd) --> get GOSlims for the DEGs that are associated with orthogroups that are shared: across all three species; across two species and not the other; unique to each species. 

### Results: 

[project-pycno-multispecies-2023/output/25-degs-orth-GOSlim](https://github.com/grace-ac/project-pycno-multispecies-2023/tree/main/output/25-degs-orth-GOSlim) contains GOSlim lists for all the different DEG lists and those that are shared across all three species, unique to each species, and shared by two species. 

## Step 4: [26-figures.Rmd](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/26-figures.Rmd) --> update GOSlim proportion figures  

### Results: 

I assigned GOSlim terms to the lists of orthogroups for each species DEG lists at Day 12. I also assigned GOSlim terms to the list of shared orthogroups. 

Figures below are GOSlims from orthogroups from Day 12 DEG lists for unique each species, proportional to 12547 shared orthogroups across all three species. 

For each of the three figures below, the proportions were calculated by taking the number of DEGs associated orthogroups unique to the species and associated with the GOSlim term, divided by 12547 (the total number of shared orthogroups across all three species). 

![img](../notebook-images/2026-12-16/Top10_Day12DEGspycno_orthogroups-proportion-plot.png)     

![img](../notebook-images/2026-12-16/Top10_Day12DEGspisaster_orthogroups-proportion-plot.png)      

![img](../notebook-images/2026-12-16/Top10_Day12DEGspycno_orthogroups-proportion-plot.png)

#### Up Next for those figures:

Improve the text size and formatting; add inset photos of each species; maybe add them all into one multi-panel figure. 

