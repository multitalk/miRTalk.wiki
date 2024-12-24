For the inference of miRNA-target interactions with bulk RNA-seq data, we provide a function `find_miRTalk_bulk` for paired miRNA-seq and mRNA-seq datasets, wherein the hypothesis and principle are bascially same as that for the inference with scRNA-seq data in miRTalk.

__`rna_data`__ RNA-seq data with rows containg genes and columns containing samples

__`mirna_data`__ miRNA-seq data with rows containg miRNA and columns containing samples

__`type`__ Which types of mirna_data, miRNA genes, precursor or mature miRNAs. Use 'gene', 'precursor' or 'mature'

__`resolution`__ Correct to precursor or mature miRNAs. Use 'precursor' or 'mature'. Default is 'mature'

__`species`__ A character meaning species of the single-cell transcriptomics data. "Human", "Mouse", and "Rat"

__`mir_info`__ A data.frame of the system data containing information of EV-derived miRNA of "Human", "Mouse", and "Rat".

__`mir2tar`__ A data.frame of the system data containing relationship of miRNA and its target genes for "Human", "Mouse", and "Rat". see \code{\link{demo_mir2tar}}

__`if_normalize`__ Normalize sc_data with Seurat LogNormalize. Set it \code{FLASE} when rna_data and mirna_data have been normalized

__`if_use_evbiog_risc`__ if considering module score of extracellular vesicle biogenesis genes and RNA-induced silencing complex related genes. Default is TRUE. Consider set it FALSE for the comparion of scores between various conditions

__`evbiog`__ A data.frame of the system data containing extracellular vesicle biogenesis genes of "Human", "Mouse", and "Rat"

__`risc`__ A data.frame of the system data containing RNA-induced silencing complex related genes of "Human", "Mouse", and "Rat"

__`rtasc`__ A data.frame of the system data containing RNA-induced transcriptional activation complex related genes of "Human", "Mouse", and "Rat".

__`score_scale_method`__ Methods for scale the Seurat scores of evbiog and risc signatures, "1" for min max scale used in scRNA-seq data by default, and "2" for rank scale. For small sample size, set it to "2" to reduce the zero scores

__`target_scale_method`__ Methods for scale the target gene expression, "1" for rank scale used in scRNA-seq data by default, "2" for the scale with values divided by the max value for each sample, "3" for min max scale. For bulk RNA-seq, consider set it to "2" (all values >= 0) or "3" to reduce the significant heterogeneity of samples, especially human samples

__`database`__ Which database of miRNA-target interactions to use, "miRTarBase" and/or "TarBase". Default is the "miRTarBase". It can also be "TarBase" or c("miRTarBase", "TarBase")

__`regulation`__ Inference of negative or positive regulation. Default is "negative". Set it as "positive" and set database as "TarBase" for inferring positive regulation

__`if_combine`__ Whether to use combined homologous mir_info and mir2tar when if_use_human_data is TRUE. Default is TRUE.

__`gene2gene`__ A data.frame of the system data containing the gene orthologs among human, mouse, and rat. If if_use_human_data is TRUE, please provide it, like "gene2gene = gene2gene"

```
> res <- find_miRTalk_bulk(rna_data,
                           mirna_data,
                           type,
                           resolution = "mature",
                           species,
                           mir_info,
                           mir2tar,
                           if_normalize = TRUE,
                           if_use_evbiog_risc = TRUE,
                           evbiog = NULL,
                           risc = NULL,
                           ritac = NULL,
                           score_scale_method = "1",
                           target_scale_method = "1",
                           database = "miRTarBase",
                           regulation = "negative",
                           if_use_human_data = FALSE,
                           if_combine = TRUE,
                           gene2gene = NULL)
```