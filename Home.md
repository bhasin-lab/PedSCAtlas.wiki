<img src="https://github.com/bhasin-lab/PedSCAtlas/blob/a57553f1627754653f8447d93788ba4e7a2c3132/PedSCAtlas_logo.png" width="200"> <img src="https://github.com/bhasin-lab/PedSCAtlas/blob/cc2744405a40247f95fee6bd8ed81c62d7379b33/dev_logo.png" width="270">
***
## About
The **Ped**iatric **S**ingle **C**ell Cancer **Atlas** (**PedSCAtlas**) was developed by the [Bhasin Systems Biomedicine Lab at Emory University](http://www.bhasinlab.org/) in collaboration with the [Aflac Cancer & Blood Disorders Center at Children's Healthcare of Atlanta](https://www.choa.org/medical-services/cancer-and-blood-disorders). The atlas is located at https://bhasinlab.bmi.emory.edu/PediatricSC/. You can learn more about the methods used to develop the atlas in our 2021 *blood* [asbtract](https://ashpublications.org/blood/article/138/Supplement%201/3488/479636/Pediatric-Single-Cell-Cancer-Atlas-An-Integrative) presented at the ASH conference, *Pediatric Single Cell Cancer Atlas: An Integrative Web-Based Resource for Single Cell Transcriptome Data from Pediatric Leukemias*.

## Purpose

The **PedSCAtlas** allows for quick exploration, visualization of gene expression, and survival analysis of different pediatric solid and blood cancers without requiring extensive and time-consuming bioinformatics analysis and computational support.

## Datasets

There are currently two pediatric cancer datasets available on the atlas, Acute Leukemias and Wilms Tumor. In addition to the pediatric cancer single cell and single nucleus datasets, the atlas also contains healthy (H) young adult scRNA-seq bone marrow data combined with the acute leukemias data, and a separate adult H bone marrow scRNA-seq dataset accessible via the *ImmuneCell* module. For each cancer type, there is an accompanying bulkRNA-seq dataset accessible via the *BulkExpression* module. The modules will be explained in detail later. The table below lists the RNA sequencing type, data source, disease type, number of samples, and number of cells associated with each **PedSCAtlas** dataset available currently.

| **PedSCAtlas Dataset** | **Source** | **RNA sequencing type** | **Disease Types** | **N Samples** | **N Cells** |
| :----: | :----: | :----: | :----: | :----: | :----: |
| Acute Leukemia |Bhasin Lab| Single Cell (SC) | AML, <br> B/Myeloid MPAL, <br> T/Myeloid MPAL, <br> T-ALL, <br>  B-ALL, <br>| 20, <br> 3, <br> 2, <br> 10, <br> 4, <br>| 65k, <br> 11k, <br> 5k, <br> 28k, <br> 8k, <br>|
| Acute Leukemia | [GSE154109](https://pubmed.ncbi.nlm.nih.gov/32692727/) | SC | AML, <br> B-ALL, <br> Young Adult H | 8, <br> 7, <br> 4| 12k, <br> 10k, <br> 6k |
| Acute Leukemia | [ScPCA](https://scpca.alexslemonade.org/) | SC | AML, <br> Young Adult H, <br> T/Myeloid MPAL | 20, <br> 2, <br> 2 | 86k, <br> 13k, <br> 12k | Acute Leukemia | [TARGET](https://ocg.cancer.gov/programs/target) | Bulk | AML, <br> B-ALL, <br> T-ALL, <br> B/Myeloid MPAL, <br> T/Myeloid MPAL | 274, <br> 11, <br> 264, <br> 23, <br> 29 |
