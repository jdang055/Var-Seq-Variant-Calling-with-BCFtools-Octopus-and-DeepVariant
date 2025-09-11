# 🔎🧬 Var-Seq-Variant-Calling-with-BCFtools-Octopus-and-DeepVariant
Project report running variant workflows and comparing the performance of variant callers BCFtools, Octopus, and DeepVariant. Completed with collaborators Charles Warden and Weiyang Zhao in GEN242.

## 📈 Report
Contains [full report](/report/VARSeq_Variant_Calling.html) of the VAR-Seq workflow, visualization (Venn diagrams, UpSet plots, etc.), and analysis for variant callers DeepVariant, Octopus, and BCFtools, comparing their performances within various parameters (PPV, sensitivity, jaccard index, etc.)

## VAR-Seq Workflow 
 0. Download Reads and Prepare Reference Materials
 1. Read Preprocessing (Filtering, Quality Trimming)
 2. Read Mapping with BWA-MEM
 3. Alignment Statistics (and BAM URLs)
 4. GATK (+ BCFtools) Variant Calling
 5. Variant Filtration
 6. Variant Annotation 
 7. Creation of Combined Non-Synonymous Variant List
 8. Variant Annotation Summary Statistics

## 👨🏻‍🏫 Presentation
[Presentation](/presentation/VAR-Seq%20(BCFtools,%20Octopus,%20DeepVariant)-v0.pdf) of the methods and progress made in the VAR-Seq Project for DeepVariant, BCFtools, and Octopus.

## 💻 DeepVariant 
Contains the DeepVariant paper source, my DeepVariant paper presentation, the bash scripts for the DeepVariant calling pipeline, and my visualizations generated. 

## 💾 Dataset
[Dataset](/dataset/Fulgione%20et%20al.%202018.pdf) which the samples for the project analysis was selected. 
https://www.nature.com/articles/s41467-022-28800-z
