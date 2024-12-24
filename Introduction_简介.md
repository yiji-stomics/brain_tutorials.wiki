## Background_背景

Sleep is crucial for brain homeostasis, emotion regulation, memory consolidation, and spatial orientation. Inadequate sleep can lead to severe physiological disorders, potentially indicating the onset of neurodegenerative diseases. Previous studies have demonstrated that sleep deprivation (SD) results in memory deficits and increased foraging behavior in mice. However, the molecular changes across different brain regions remain to be elucidated due to technical limitations.Toinvestigate the region-specific gene expression and cellular interactions following acute SD, this study utilized six 9-week-old male C57BL/6J mice, with three undergoing 5 hours of SD and three serving as controls. The brains were cryo-embedded and analyzed using the updated Spatially enhanced-resolution omics-sequencing V1.3 (Stereo-seq V1.3) technology.

## Methods_方法
<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_fig1.png" alt="描述" width="500"/>
</div>

Figure 1. Sleep Deprivation. Six 9-week-old male C57BL/6J mice were maintained on a stable 12-hour light/dark cycle. The experimental group (EP) of three mice underwent 5 hours of sleep deprivation through gentle cage tapping, while the control group (CT) had 5 hours of normal sleep. All mice were subsequently euthanized and dissected. The brains were cryo-embedded using OCT.

<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_fig2.png" alt="描述" width="600"/>
</div>


Figure 2. Workflow of Stereo-seq V1.3.The whole workflow includes samplepreparation, stain and image, mRNA captureand cDNA synthesis, library construction,Sequencing, and Data analysis andvisualization.


## Results_结果

<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_fig3.png" alt="描述" width="500"/>
</div>
Figure 3. Brain cell clustering and annotation. a. Over 100 million cells persample were segmented, and 87 subclasses were annotated using the Allen Brain Atlas single-cell dataset. b. Dot plot of marker genes for DG, CA1, CA2, and CA3 in the Allen Brain dataset. c. Dot plot of marker genes for DG, CA1, CA2, and CA3 in CT2. d. Clustering plot of the hippocampus. e. UMAP projection of the hippocampus by clustering. f. Detail of the CA2 subclusters.


Table 1. Cell numbers and gene numbers after segmentation with an image-facilitated pipeline.
<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_tab1.png" alt="描述" width="500"/>
</div>

<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_fig4.png" alt="描述" width="500"/>
</div>
Figure 4. Differential gene expression after sleep deprivation. a. Main brain areas. The brain was divided into isocortex, hippocampus, thalamus, hypothalamus, and OLF_CTXs_CUN (olfactory areas, cortical subplate, and cerebral nuclei). b. Bar graph of enriched GO terms across differentially expressed genes (DEGs) in the hippocampus. c. Bar graph of enriched GO terms across DEGs in the thalamus. d. Bar graph of enriched GO terms across DEGs in the isocortex. e. Enrichment network for hippocampus with DEGs after sleep deprivation.


<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_fig5.png" alt="描述" width="500"/>
</div>
Figure 5. Changes in cell-to-cell interactions after sleep deprivation. a. Cell types in the isocortex. b. Distribution of the subcluster “334 Microglia NN” in the isocortex. c. Autocrine and paracrine cell interactions between “021 L4 RSP-ACA Glut” and other cell types on the SLIT pathway in CT1. d. Autocrine and paracrine cell interactions between “021 L4 RSP-ACA Glut” and other cell types on the SLIT pathway in EP1. e. Cell contact interactions between “334 Microglia NN” and other cell types on the ApoE pathway in CT1. f. Cell contact interactions between “334 Microglia NN” and other cell types on the ApoEpathway in EP1.

## Conclusion_结论
These findings indicate that sleep deprivation affects brain functions, providing insights into the molecular mechanisms underlying the effects of sleep deprivation and offering a high-resolution transcriptomics profiling database and potential directions for future research on related diseases.

