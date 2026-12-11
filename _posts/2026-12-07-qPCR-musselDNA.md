---
layout: post
title: FHL 2026 Mussel DNA qPCR Results Part I
date: '2026-12-07'
categories: [FHL2026]
---
See post for updates on qPCR results from the first batch of mussel DNA. 

# Samples:

Notebook post from [mussel DNA extraction here](https://grace-ac.github.io/2026musselDNA-extraction/).     

# Plate map:  
[Plate Map Here](https://docs.google.com/spreadsheets/d/17brwjseraPlwvgartdvA2o8RSTF6M-PL/edit?gid=375170068#gid=375170068)   

| Ingredient      |              | per 20ul rxn |   72 |
|-----------------|--------------|--------------|-----:|
| Mix             |              |           10 |  792 |
| 10X Exo IPC Mix |              |            2 |  158 |
| 50 Exo IPC DNA  |              |          0.4 |   32 |
| VPT4-F (10 um)  |              |          0.2 |   16 |
| VpT4-R (10 um)  |              |          0.2 |   16 |
| Probe (10 um)   |              |          0.2 |   16 |
| H20             |              |          4.5 |  356 |
| BSA             |              |          0.5 |   40 |
| Template        |              |            2 |      |
| Total           |              |           20 | 1426 |
|                 | 18 ul of mix |              |      |


# qPCR run results: 

| Plate 11 |        |
|----------|--------|
| R^2      | 0.99   |
| y-int    | 40.371 |
| Slope    | -3.33  |
| E        | 99.7%% |

I filtered the results by shifting the threshold to 100 and removed any wells that had signals that were not a clear signal and were noise. 

Results folder with all files: [here](https://drive.google.com/drive/folders/1QKlN1JQ9UF1NH7cTFFi3ir_TeYUyt3DM) 

![img](../notebook-images/2026-12-07/plate11-cleaned.PNG)


## Results take-aways
1. My replicates for the 3-copy dilution (well G1-G3) are pretty bad... I think only 1/3 had a signal.     
2. I'm really tired and can't seem to make any guesses about if these results are results or just noise... Maybe I didn't extract DNA from enough of each sample? Maybe 20mg of soup is diluted by a bunch of seawater/goop? 

# Up Next
Think more about these results and see if they are anything... 

NEED to order more BSA (ask Steven if there is a budget I can do this with...?)     

1. Finish last batch of mussel DNA extractions (plan for this Wednesday)     
2. Finish qPCR       
- Mussel DNA (n=17 samples)    
- Mussel Shell Swab (n=29 samples)     

I run 16 samples/plate. Therefore, I have about 3 more plates to run. 

**Note**: I still need to go back to all my previous data and adjust the standard curves. For any samples that are around the lowest dilution, I'll re-run with the new standard curve... so that will be more qPCR I need to run to get accurate low counts for those samples, if any exist. 

# UPDATE: 2026-12-09: Qubit

Ran all DNA extracted in this batch on Qubit using the dsDNA High Sensitivity kit.

I let the reagents thaw from fridge to room temperature. I also let the DNA thaw to room temp.

I made the standards:       
10ul of standard 1 + 190ul of working solution    
10ul of standard 2 + 190ul of working solution      

I made the tubes for each sample:     
2ul of DNA + 198ul of working solution     

I vortexed each tube for 3 seconds and ran on the Qubit 3.0 for the dsDNA assay.

Results:      

Standard 1 = 83.17	     
Standard 2 = 18386.33        

| sample_id  | qubit_dsDNA_ng/ul |
|------------|-------------------|
| M_EM_01    |                34 |
| M_EM_02    |              25.2 |
| M_EM_04    |              36.4 |
| M_EM_08    |                36 |
| M_EMVP_02  |              25.8 |
| M_EMVP_03  |              19.6 |
| M_EMVP_05  |                25 |
| M_EMVP_06  |              24.9 |
| M_MVP_03   |                35 |
| M_MVP_04   |              19.5 |
| M_MVP_05   |              27.3 |
| M_MVP_07   |              20.5 |
| M_MSW_03   |              20.4 |
| M_MSW_04   |              38.3 |
| M_MSW_05   |              36.2 |
| M_MSW_06   |              36.3 |
| M_Blank_01 |                 0 |
| M_Blank_02 |                 0 |

There's DNA in every single sample! So, the qPCR results are either that there is no _V. pectenicida_ in the samples, or that there might be some PCR inhibition from the mussel body tissue DNA... 
