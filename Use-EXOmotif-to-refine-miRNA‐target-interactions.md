Considering that studies have demonstrated that sequence motifs within miRNAs can predict their secretion in EVs (https://doi.org/10.1038/s41586-021-04234-3), we add a parameter `EXOmotif` in the function `find_miRNA`, namely a sequence called EXOmotif to help miRNA secretion in EVs such as “CAUG”, “CGGGAG”. Step-by-step procedures are shown below:

[1] load the example data
```
> load(paste0(system.file(package = 'miRTalk'), "/extdata/example.rda"))

> dim(sc_data)
[1] 22898   515

> table(sc_celltype)
sc_celltype
  Bcell Myeloid Stromal   Tcell   Tumor 
     83      38      23      54     317 
```

[2] create miRTalk object using single-cell transcriptomics data
```
> obj <- create_miRTalk(sc_data = sc_data,
                        sc_celltype = sc_celltype,
                        species = "Human",
                        condition = rep("condition",length(sc_celltype)),
                        evbiog = evbiog,
                        risc = risc,
                        ritac = ritac)
Warning: The following features are not present in the object: AGO2, not searching for symbol synonyms
```
[3] Find highly variable target genes with DEGs and HVGs with `find_hvtg`
```
> obj <- find_hvtg(object = obj)
```
[4] Find expressed miRNAs among all cells and generate background distribution for permutation test with `find_miRNA`. __Set the parameter `EXOmotif` to refine EV-derived miRNAs and miRNA‐target interactions__
```
> obj <- find_miRNA(object = obj,
                    mir_info = mir_info,
                    mir2tar = mir2tar,
                    EXOmotif = "CAUG") # or "CGGGAG"
```

[5] Infer cell-cell communication mediated by EV-derived miRNAs from senders to receivers
```
> obj <- find_miRTalk(obj, if_doParallel = F)
[condition] 
[++++++++++++++++++++++++++++++] Finished:100% time:00:00:33

> obj
An object of class miRTalk 
52 EV-derived miRNA-target interactions

> obj_miR_EXOmotif <- obj@miR
> obj_miR_EXOmotif[,c("miRNA_mature","seq")]
       miRNA_mature                     seq
274 hsa-miR-146a-5p  UGAGAACUGAAUUCCAUGGGUU
408  hsa-miR-202-3p    AGAGGUAUAGGGCAUGGGAA
535 hsa-miR-302b-5p  ACUUUAACAUGGAAGUGCUUUC
536 hsa-miR-302b-3p UAAGUGCUUCCAUGUUUUAGUAG
```

![image](https://github.com/user-attachments/assets/e6a3854a-1c3e-4587-a60c-5c02ebdf439c)