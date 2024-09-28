For scRNA-seq datasets with different conditions, we allow users to infer the cell-cell communication mediated by the miRNA-target interactions with the parameter `condition` in the function `create_miRTalk`. __Also, users can perform the inference for each condition, seperately. Given the different highly varible genes with `find_hvtg` between the inference of different conditions together and seperately, the results might be slightly different__. Step-by-step procedures are shown below:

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
                        condition = c(rep("Control", 250), rep("Disease", 265)),
                        evbiog = evbiog,
                        risc = risc)
Warning: The following features are not present in the object: AGO2, not searching for symbol synonyms
```
[3] Find highly variable target genes with DEGs and HVGs with `find_hvtg`
```
> obj <- find_hvtg(object = obj)
```
[4] Find expressed miRNAs among all cells and generate background distribution for permutation test with `find_miRNA`.
```
> obj <- find_miRNA(object = obj,
                    mir_info = mir_info,
                    mir2tar = mir2tar)
```

[5] __Infer cell-cell communication mediated by EV-derived miRNAs from senders to receivers under different conditions__
```
> obj <- find_miRTalk(obj, if_doParallel = F)
[condition] 
[++++++++++++++++++++++++++++++] Finished:100% time:00:04:57

> str(obj@cci)

```
