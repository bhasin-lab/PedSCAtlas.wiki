<img src="https://github.com/bhasin-lab/PedSCAtlas/blob/3f58e7eae6fc138d5beb5030e4a6adf58d619146/github_files/PedSCAtlas_logo.png" width="200"> <img src="https://github.com/bhasin-lab/PedSCAtlas/blob/3f58e7eae6fc138d5beb5030e4a6adf58d619146/github_files/dev_logo.png" width="270">
***
## Visiting PedSCAtlas

You can start your analysis at https://bhasinlab.bmi.emory.edu/PediatricSC/.

## Choosing a Dataset

When first visiting the **PedSCAtlas** site, a pop-up will appear allowing the user to choose a pediatric cancer dataset to analyze from those currently available. 

<img src="https://github.com/bhasin-lab/PedSCAtlas/blob/71c74604ee4fc0e36aa6c1682ebc5ee5195c66ba/github_files/choosing_dataset.png" width="400">

Once the user presses **Start Analysis**, the chosen cancer type's corresponding datasets (sc/snRNA-seq, bulkRNA-seq) will load and the pop-up will disappear after the datasets are finished loading. In order to choose a different cancer type to analyze, the user must refresh the page to restart their session. The user can begin their analysis by expanding any of the module tabs located on the left side of the page.

<img src="https://github.com/bhasin-lab/PedSCAtlas/blob/3f79e946791f7d2465976c84f57a2f06c1a24622/github_files/module_tabs.png" width="300">

## PedSCAtlas Page Layout

Once a dataset is chosen, the **PedSCAtlas** main page appears. The user adjusts the parameters and inputs information in the modules on the left sidebar, and the corresponding plots and information is presented in the *Plots* and *Messages* boxes.

<img src="https://github.com/bhasin-lab/PedSCAtlas/blob/dee5d390977d217175870978282e7cc99b7b10a0/github_files/github_screenshot.png" width="800">

## SingleCell Module

The **SingleCell** module offers users a way to visualize and interact with the sc- snRNA-seq data of their chosen pediatric cancer type. The user can filter the disease subtypes they want to analyze by checking and unchecking the subtype boxes in the *Choose Disease Type to Show:* section of the module. With every module, the user must click the *Press to Update Plot* button to generate a plot with their selected options.

<img src="https://github.com/bhasin-lab/PedSCAtlas/blob/0edb81128c68e65b46bdc2002978cca0574d4fc3/github_files/singlecell.png" width="300">

Then, they can choose a method to analyze or visualize the dataset using the *Viewing Format* section. If the "UMAP with Groups" option is chosen, the user has the option to color the cells on the UMAP plot by assigned cluster, cell type, disease type, and more. If one of the "Gene Expression" viewing formats is chosen, the user can enter a gene of their choice and the gene expression will be plotted in a violin plot, grouped by the "data aspect" chosen on the x-axis.

<img src="https://github.com/bhasin-lab/PedSCAtlas/blob/4a53ac5120bcb227266a69a0ad8f32005fc1a5cd/github_files/singlecell_gene.png" width="300">

The user can also filter the cells based on gene expression when "UMAP with Gene Expression" is chosen, using the slider at the bottom. If the user wants to only view cells with high expression, they can increase the slider closer to 100. The "Pathway Enrichment" viewing options allow the user to plot enrichment of pre-determined HALLMARK and BIOCARTA pathways.

## ImmuneCell Module

The **ImmuneCell* module allows users to plot gene expression in the adult healthy bone marrow dataset. The user inputs a gene and a feature plot is generated, showing gene expression on a UMAP. This is useful for examining if a potential biomarker is malignant cell specific in blood cancers, or if there is some expression in non-malignant immune and hematopoietic stem cells. 

<img src="https://github.com/bhasin-lab/PedSCAtlas/blob/1d45f8018f7db0065708d5efb258ffac725f9017/github_files/immunecell.png" width="300">

## Biomarkers Module

The **Biomarkers** module allows users to plot enrichment of pre-determined disease subtype biomarker sets for their chosen pediatric cancer type. The enrichment can be plotted on a UMAP or plotted on a violin plot, grouped by the same "Data Aspects" choices available in the **SingleCell** module. 

<img src="https://github.com/bhasin-lab/PedSCAtlas/blob/dee5d390977d217175870978282e7cc99b7b10a0/github_files/biomarkers.png" width="300">

When the user chooses a disease subtype in the *Biomarker Set* section, the genes for that biomarker set are printed in the *Messages* box on the main page. For example, the B-MPAL biomarker set consists of *S100A16, ATF3, GALNT2, KCNK12, MTRN2L12, HBEGF, CDKN1A, IFRD1, PLIN2, CD81, NR4A1, DDIT3, RFLNB, CBX4,* and *UBE2S* genes.

## BulkExpression Module

