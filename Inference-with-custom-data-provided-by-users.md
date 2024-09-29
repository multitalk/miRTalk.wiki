We have made all data used in miRTalk inference as the system data, in order to allow that users can use their own data for the inference.Step-by-step procedures are shown below:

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

[2] create miRTalk object using single-cell transcriptomics data. Users can use their own `evbiog` and `risc`. See [`/data` page]() for detailed information. __Keep the data type and colnames consistent with the system data.frame when using your own `evbiog_custom` and `risc_custom`__
```
> colnames(evbiog)
[1] "species" "gene"
> colnames(risc)
[1] "species" "gene"

> obj <- create_miRTalk(sc_data = sc_data,
                        sc_celltype = sc_celltype,
                        species = "Human",
                        condition = rep("condition",length(sc_celltype)),
                        evbiog = evbiog_custom,
                        risc = risc_custom)
```
[3] Find highly variable target genes with DEGs and HVGs with `find_hvtg`. Users can replace these genes stored in `obj@data[["var_genes"]]` with other genes, for example, `var_genes_custom`, a character containing genes. __Please run `find_hvtg` before replacing__
```
> obj <- find_hvtg(object = obj)
> str(obj@data[["var_genes"]])
 chr [1:3029] "MGP" "LUM" "DCD" "DCN" "IGKV2D-28" "IGKV3-11" "SPINK1" ...

> obj@data[["var_genes"]] <- var_genes_custom
```
[4] Find expressed miRNAs among all cells and generate background distribution for permutation test with `find_miRNA`. __Set the parameter `regulation` as `negative` for the inference of negatively regulated miRNA-target interactions__
```
> obj <- find_miRNA(object = obj,
                    mir_info = mir_info,
                    mir2tar = mir2tar,
                    regulation = "negative")
```

[5] Infer cell-cell communication mediated by EV-derived miRNAs from senders to receivers
```
> obj <- find_miRTalk(obj, if_doParallel = F)
[condition] 
[++++++++++++++++++++++++++++++] Finished:100% time:00:04:57

> obj
An object of class miRTalk 
460 EV-derived miRNA-target interactions
```