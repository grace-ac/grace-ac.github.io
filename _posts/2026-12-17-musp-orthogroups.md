---
layout: post
title: Multispeces - Orthogroups Updates
date: '2026-12-17'
categories: [MultiSpecies]
---
Re-ran code to make orthogroup venn diagram and get orthogroup lists unique between each species and shared in pairs. 

Code: [27-orthofinder.Rmd](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/code/27-orthofinder.Rmd)


Result Files:    

All orthogroups found (18383) [here](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/27-orthofinder/Orthogroups.tsv)    

Shared orthogroups across all three species (12547) [here](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/27-orthofinder/shared_orthogroups_all_species-wide.tsv)       

Orthogroups unique to each species:    
- _D. imbricata_ ([896](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/27-orthofinder/derm_unique_orthogroups.csv))    
- _P. ochraceus_ ([1183](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/27-orthofinder/pisaster_unique_orthogroups.csv))       
- _P. helianthoides_ ([552](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/27-orthofinder/pycno_unique_orthogroups.csv))      


Orthogroups shared between two species:      
- Shared between _P. ochraceus_ and _D. imbricata_ ([816](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/27-orthofinder/uniquely_shared_orthogroups_pisa_derm.csv))      
- Shared between _P. ochraceus_ and _P. helianthoides_ ([1957](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/27-orthofinder/uniquely_shared_orthogroups_pyc_pisa.csv))     
- Shared between _P. helianthoides_ and _D. imbricata_ ([432](https://github.com/grace-ac/project-pycno-multispecies-2023/blob/main/output/27-orthofinder/uniquely_shared_orthogroups_pyc_derm.csv))        

The Venn Diagram that I made a like 6 months ago hasn't changed in terms of numbers. I just saved it as a .png and adjusted the height and width to make it more readable. 

![img](../notebook-images/2026-12-17/orthogroup-venndiagram.png)





