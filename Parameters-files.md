# Parameters files

## Main parameters file: configfile
It is the main parameters file that contains non-optionnal settings to run the pipeline.

Be careful: in a yaml file, the indentation is important.

This file is organized in 2 parts:

1. steps: choose the steps to run

| Name  | Description | Example | Default value | Possible values |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| steps  | steps to run  | ["Alignment_countTable_GE","Droplets_QC_GE","Filtering_GE"] | No default value | "Alignment_countTable_GE","Alignment_countTable_ADT","Alignment_annotations_TCR_BCR","Droplets_QC_GE","Filtering_GE","Norm_DimRed_Eval_GE","Clust_Markers_Annot_GE","Adding_ADT","Adding_TCR","Adding_BCR","Cerebro"  |

2. parameters for each step

* Alignment_countTable_GE:

| Name  | Description | Example | Default value | Possible values |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| sample.name.ge  | list of samples names  | ["sample1", "sample2"] | No default value | NA |
| input.dir.ge  | absolute path to fastq files  | "/mnt/beegfs/userdata/m_aglave/fastq/" | No default value | NA
| output.dir.ge  | pabsolute ath to output folder  | "/mnt/beegfs/userdata/m_aglave/pipeline/output/" | No default value | NA |
| sctech  | technology of 10X used to generate fastq files  | "10xv2" | "10xv3" | "10xv2","10xv3" |
| kindex.ge  | absolute path to index file for aligment  | "/mnt/beegfs/database/bioinfo/single-cell/INDEX/KB-python_KALLISTO/0.24.4_0.46.2/homo_sapiens/GRCh38/Ensembl/r99/cDNA_LINCs_MIRs/GRCH38_r99_cDNA_linc_mir.kidx" | "/mnt/beegfs/database/bioinfo/single-cell/INDEX/KB-python_KALLISTO/0.24.4_0.46.2/homo_sapiens/GRCh38/Ensembl/r99/cDNA_LINCs_MIRs/GRCH38_r99_cDNA_linc_mir.kidx" | NA |
| tr2g.file.ge  | absolute path to tr2g file for aligment  | "/mnt/beegfs/database/bioinfo/single-cell/INDEX/KB-python_KALLISTO/0.24.4_0.46.2/homo_sapiens/GRCh38/Ensembl/r99/cDNA_LINCs_MIRs/GRCH38_r99_cDNA_linc_mir_tr2gs.txt" | "/mnt/beegfs/database/bioinfo/single-cell/INDEX/KB-python_KALLISTO/0.24.4_0.46.2/homo_sapiens/GRCh38/Ensembl/r99/cDNA_LINCs_MIRs/GRCH38_r99_cDNA_linc_mir_tr2gs.txt" | NA |
| reference.txt  | text for Materials and Methods  | "Ensembl reference transcriptome v99 corresponding to the homo sapiens GRCH38 build" | "<insert_you_reference_here>" | NA |
| fastqscreen_index  | absolute path to the configuration file of references for fastq-screen alignment  | "/mnt/beegfs/database/bioinfo/single-cell/INDEX/FASTQ_SCREEN/0.14.0/fastq_screen.conf" | "/mnt/beegfs/database/bioinfo/single-cell/INDEX/FASTQ_SCREEN/0.14.0/fastq_screen.conf" | NA |

* Droplets_QC_GE:

| Name  | Description | Example | Default value | Possible values |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| sample.name.ge  | list of samples names  | ["sample1", "sample2"] | determined from sample.name.ge of Alignment_countTable_GE if it exists | NA |
| input.dir.ge  | absolute path to the aligment results folder | ["/mnt/beegfs/userdata/m_aglave/pipeline/output/sample1/KALLISTOBUS/","/mnt/beegfs/userdata/m_aglave/pipeline/output/sample2/KALLISTOBUS/"] | determined from output.dir.ge of Alignment_countTable_GE if it exists | NA |
| output.dir.ge  | absolute path to output folder  | ["/mnt/beegfs/userdata/m_aglave/pipeline/output/sample1/","/mnt/beegfs/userdata/m_aglave/pipeline/output/sample2/"] | determined from output.dir.ge of Alignment_countTable_GE if it exists | NA |
| species  | species of data  | "homo_sapiens" | "homo_sapiens" | "homo_sapiens","mus_musculus" |
| author.name  | name of the analysis author | "marine_aglave" | No default value | NA |
| author.mail  | mail of the analysis author  | "monmail@gustaveroussy.fr" | No default value | NA |
| emptydrops.fdr  | FDR threshold for emptydrops tool | "5E-02" | "1E-03" | NA |
| droplets.limit  | "Number min of droplets to run emptydrops | "1E+04" | "1E+05" | NA |
| emptydrops.retain  | All droplets above this value is considered as a cell | 1000 | No default value | NA |
| translation  | Bool to translate ENSG into Gene Symbol | TRUE | TRUE | TRUE/FALSE |
| pcmito.min  | Threshold min for percentage of mitochondrial RNA (below this threshold the cells are eliminated) | 0 | 0 | NA |
| pcmito.max  | Threshold max for percentage of mitochondrial RNA (above this threshold the cells are eliminated) | 0.1 | 0.2 | NA |
| pcribo.min  | Threshold min for percentage of ribosomal RNA (below this threshold the cells are eliminated) | 0.1 | 0 | NA |
| pcribo.max  | Threshold max for percentage of ribosomal RNA (above this threshold the cells are eliminated) | 0.9 | 1 | NA |
| min.features  | Threshold min for number of genes (below this threshold the cells are eliminated) | 150 | 200 | NA |
| min.counts  | Threshold min for number of UMI (below this threshold the cells are eliminated) | 1500 | 1000 | NA |
| min.cells  | Include genes expressed in at least this many cells (minimum cells covering) | 10 | 5 | NA |
| mt.genes.file  | RDS file with list of mitochondrial genes | "/mnt/beegfs/pipelines/scRNAseq_10X/resources/GENELISTS/homo_sapiens_mito_symbols_20191001.rds" | determined from species of Droplets_QC_GE if it exists | NA |
| crb.genes.file  | RDS file with list of ribosomal genes | "/mnt/beegfs/pipelines/scRNAseq_10X/resources/GENELISTS/homo_sapiens_cribo_symbols_20191015.rds" | determined from species of Droplets_QC_GE if it exists | NA |
| str.genes.file  | RDS file with list of mecanic stress genes | "/mnt/beegfs/pipelines/scRNAseq_10X/resources/GENELISTS/homo_sapiens_stress_symbols_20200224.rds" | determined from species of Droplets_QC_GE if it exists | NA |
| translation.file  | file of translation between ENSG into Gene Symbol | "/mnt/beegfs/pipelines/scRNAseq_10X/resources/GENE_CONVERT/EnsemblToGeneSymbol_Homo_sapiens.GRCh38.txt" | determined from species of Droplets_QC_GE if it exists | NA |

* Filtering_GE:

| Name  | Description | Example | Default value | Possible values |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| sample.name.ge  | list of samples names  | ["sample1", "sample2"] | determined from sample.name.ge of Droplets_QC_GE if it exists | NA |
| input.rda.ge  | absolute path to the file.rda containing the seurat R object | ["/mnt/beegfs/userdata/m_aglave/pipeline/output/sample1/QC_droplets/sample1_QC_NON-NORMALIZED.rda","/mnt/beegfs/userdata/m_aglave/pipeline/output/sample2/QC_droplets/sample2_QC_NON-NORMALIZED.rda"] | determined from output.dir.ge of Droplets_QC_GE if it exists | NA |
| output.dir.ge  | absolute path to output folder  | ["/mnt/beegfs/userdata/m_aglave/pipeline/output/sample1/","/mnt/beegfs/userdata/m_aglave/pipeline/output/sample2/"] | determined from output.dir.ge of Droplets_QC_GE if it exists | NA |
| author.name  | name of the analysis author | "marine_aglave" | No default value | NA |
| author.mail  | mail of the analysis author  | "monmail@gustaveroussy.fr" | No default value | NA |
| pcmito.min  | Threshold min for percentage of mitochondrial RNA (below this threshold the cells are eliminated) | 0 | 0 | NA |
| pcmito.max  | Threshold max for percentage of mitochondrial RNA (above this threshold the cells are eliminated) | 0.1 | 0.2 | NA |
| pcribo.min  | Threshold min for percentage of ribosomal RNA (below this threshold the cells are eliminated) | 0.1 | 0 | NA |
| pcribo.max  | Threshold max for percentage of ribosomal RNA (above this threshold the cells are eliminated) | 0.9 | 1 | NA |
| min.features  | Threshold min for number of genes (below this threshold the cells are eliminated) | 150 | 200 | NA |
| min.counts  | Threshold min for number of UMI (below this threshold the cells are eliminated) | 1500 | 1000 | NA |
| min.cells  | Include genes expressed in at least this many cells (minimum cells covering) | 10 | 5 | NA |
| doublets.filter.method  | Method used to filter doublets. To not filter set this parameter to "none". | "all" | "all" | "all","scDblFinder","scds","none" |
| cc.seurat.file  | Description | "/mnt/beegfs/pipelines/scRNAseq_10X/resources/GENELISTS/homo_sapiens_cyclone_pairs_symbols_20191001.rds" | determined from species of Droplets_QC_GE if it exists | NA |
| cc.cyclone.file  | Description | "/mnt/beegfs/pipelines/scRNAseq_10X/resources/GENELISTS/homo_sapiens_cyclone_pairs_symbols_20191001.rds" | determined from species of Droplets_QC_GE if it exists | NA |

* Norm_DimRed_Eval_GE:

| Name  | Description | Example | Default value | Possible values |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| sample.name.ge  | list of samples names  | ["sample1", "sample2"] | determined from sample.name.ge of Filtering_GE if it exists | NA |
| input.rda.ge  | absolute path to the file.rda containing the seurat R object | ["/mnt/beegfs/userdata/m_aglave/pipeline/output/sample1/F200_C1000_M0-0.2_R0-1_G5/DOUBLETSFILTER_all/sample1_FILTERED_NON-NORMALIZED.rda","/mnt/beegfs/userdata/m_aglave/pipeline/output/sample2/F200_C1000_M0-0.2_R0-1_G5/DOUBLETSFILTER_all/sample2_FILTERED_NON-NORMALIZED.rda"] | determined from output.dir.ge of Droplets_QC_GE if it exists | NA |
| output.dir.ge  | absolute path to output folder  | ["/mnt/beegfs/userdata/m_aglave/pipeline/output/sample1/F200_C1000_M0-0.2_R0-1_G5/DOUBLETSFILTER_all/","/mnt/beegfs/userdata/m_aglave/pipeline/output/sample2/F200_C1000_M0-0.2_R0-1_G5/DOUBLETSFILTER_all/"] | determined from output.dir.ge of Droplets_QC_GE if it exists | NA |
| author.name  | name of the analysis author | "marine_aglave" | No default value | NA |
| author.mail  | mail of the analysis author  | "monmail@gustaveroussy.fr" | No default value | NA |
| eval.markers  | List of genes to evaluate normalization and dimension reduction | Example | No default value | Possible values |
| features.n  | Number of High Variable Genes to consider | 3000 | 2000 | NA |
| norm.method  | Name of normalization method | Example | "SCTransform" | "LogNormalize","SCTransform" |
| dimred.method  | Name of dimension reduction method | Example | "pca" | "scbfa","bpca","pca","ica","mds" |
| vtr  | List of biases to regress | "nFeature_RNA,percent_mt" | No default value | percent_mt, percent_rb, nFeature_RNA, percent_st, Cyclone.Phase, and all other column name in metadata |
| vtr.scale  | Bool to center biaises to regress (for scbfa and bpca only) | FALSE | FALSE | TRUE/FALSE |
| dims.max  | Number max of dimensions to compute | Example | 50 | NA |
| dims.min  | Number min of dimensions to compute | Example | 3 | NA |
| dims.steps  | Steps for dimensions to compute for evaluation | 3 | 2 | NA |
| res.max  | Number max of resolution to compute for evaluation | 3 | 1.2 | NA |
| res.min  | Number min of resolution to compute for evaluation | 0.1 | 0.1 | NA |
| res.steps  | Steps for resolution to compute for evaluation | 0.2 | 0.1 | NA |

* Clust_Markers_Annot_GE:

| Name  | Description | Example | Default value | Possible values |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Name  | Description | Example | Default value | Possible values |


Norm_DimRed_Eval_GE



  # sample.name.ge : ["0732M_GE"]
  # input.rda.ge : ["/home/m_aglave/Bureau/0732M_GE/F250_C2000_M0-0.1_R0-1_G6/DOUBLETSFILTER_all/SCTransform/pca/0732M_GE_SCTransform_pca.rda"]
  # output.dir.ge : ["/home/m_aglave/Bureau/0732M_GE/F250_C2000_M0-0.1_R0-1_G6/DOUBLETSFILTER_all/SCTransform/pca"]
  # author.name :
  # author.mail :
  # markfile : "NULL"
  ## Analysis Parameters
  # Clustering
  keep.dims : 25
  keep.res : 0.5
  # Annotation
  # cfr.minscore : 0.20
  # sr.minscore : NULL


Notes:

    * If there is not default value, the parameter is obligatory.
    * sctech is a common parameter for GE and ADT
    * dimension and resolution parameters depend on sample complexity and number of cells.
```

# Cerebro:
  # input.rda :
  # ### Analysis Parameters
  # Cerebro
  # version : "v1.3"
  # groups: NULL
  # remove.other.reductions: TRUE
  # remove.other.idents : "TRUE"
  # remove.mt.genes: "FALSE"
  # remove.crb.genes: FALSE
  # remove.str.genes: NULL
  # only.pos.DE: "NULL"
  # remove.custom.DE: "NULL"
  # ### Databases
  # # Cerebro
  # gmt.file : "/home/m_aglave/Bureau/scRNAseq_10X_R4/resources/DATABASE/MSIGDB/7.1/msigdb_v7.1_GMTs/msigdb.v7.1.symbols.gmt"


############################################ ADT ############################################

Alignment_countTable_ADT:
  ### Project
  sample.name.adt : ["0732M_ADT"] #SAMPLENAME
  input.dir.adt : '/mnt/beegfs/userdata/m_aglave/fastq/'
  output.dir.adt : '/mnt/beegfs/userdata/m_aglave/pipeline/'
  ### Analysis parameters
  # sctech : '10xv2'
  kindex.adt : '/mnt/beegfs/userdata/m_aglave/ADT_FX/kallisto_index/P30_FXDA_CITEseq_kallisto_index'
  tr2g.file.adt : '/mnt/beegfs/userdata/m_aglave/ADT_FX/kallisto_index/P30_FXDA_CITEseq_tr2gs.txt'
  #fastqscreen_index : ''

#Adding_ADT:
#  # input.rda.ge:
#  # input.dir.adt:
#  # author.name:
#  # author.mail:
#  gene.names: "CD3G,CD4,CTLA4,IL2RA,PDCD1,DPP4,MS4A1,CD24,SDC1,CR2,CD38,CD19"


############################################ TCR/BCR ############################################

Alignment_annotations_TCR_BCR:
  ### Project
  sample.name.tcr : ["0732M_TCR"]
  input.dir.tcr : '/mnt/beegfs/userdata/m_aglave/fastq/'
  sample.name.bcr : ["0732M_BCR"]
  input.dir.bcr : '/mnt/beegfs/userdata/m_aglave/fastq/'
  output.dir.tcr_bcr : '/mnt/beegfs/userdata/m_aglave/pipeline/'
  ### Analysis parameters
  crindex.tcr_bcr : '/mnt/beegfs/database/bioinfo/single-cell/TCR_REFERENCES/refdata-cellranger-vdj-GRCh38-alts-ensembl-3.1.0'
  #fastqscreen_index : ''

# Adding_TCR:
  # input.rda :
  # vdj.input.file.tcr:
  # author.name:
  # author.mail:

# Adding_BCR:
  # input.rda :
  # output.dir :
  # vdj.input.file.bcr:
  # author.name:
  # author.mail:
```