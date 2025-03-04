Welcome to the brain_tutorials wiki!


This tutorial aims to provide a complete guide to the spatiotemporal workflow, covering everything from sample preparation to data analysis. By using a case study on sleep deprivation in mice, we hope to give you a thorough understanding of the application of Stereoseq V1.3 techniques, enabling you to more effectively design your research, prepare your experiments, and conduct your analyses.


本教程旨在提供一套完整的时空流程指导，包括从样本准备到数据分析的全过程。我们借用以下这个小鼠睡眠剥夺的案例，希望能够帮助大家系统地了解时空技术Stereoseq V1.3的应用全貌，从而更好地完成研究设计、实验准备以及分析过程。


## Background 背景

Sleep is crucial for brain homeostasis, emotion regulation, memory consolidation, and spatial orientation. Inadequate sleep can lead to severe physiological disorders, potentially indicating the onset of neuro degenerative diseases. Previous studies have demonstrated that sleep deprivation (SD) results in memory deficits and increased foraging behavior in mice. However, the molecular changes across different brain regions remain to be elucidated due to technical limitations.To investigate the region-specific gene expression and cellular interactions following acute SD, this study utilized six 9-week-old male C57BL/6J mice, with three undergoing 5 hours of SD and three serving as controls. The brains were cryo-embedded and analyzed using the updated Spatially enhanced-resolution omics-sequencing V1.3 (Stereo-seq V1.3) technology.

睡眠对于大脑稳态、情绪调节、记忆巩固和空间定向至关重要。睡眠不足可能导致严重的生理紊乱，甚至导致神经退行性疾病的发作。研究表明，睡眠剥夺（SD）会导致小鼠记忆缺陷和觅食行为增加。然而由于技术限制，睡眠剥夺后不同脑区的分子变化仍有待阐明。为了研究急性SD后特定脑区的基因表达和细胞相互作用，本研究使用了六只9周龄的雄性C57BL/6J小鼠，其中三只经历了5小时的SD，三只作为对照组。使用更新的空间增强分辨率组学测序V1.3（Stereo-seq V1.3）技术对冷冻包埋后的小鼠进行分析。

## Methods 方法
<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_fig1.png" alt="描述" width="500"/>
</div>

Figure 1. Sleep Deprivation. Six 9-week-old male C57BL/6J mice were maintained on a stable 12-hour light/dark cycle. The experimental group (EP) of three mice underwent 5 hours of sleep deprivation through gentle cage tapping, while the control group (CT) had 5 hours of normal sleep. All mice were subsequently euthanized and dissected. The brains were cryo-embedded using OCT.


图1. 睡眠剥夺
六只9周龄的雄性C57BL/6J小鼠被维持在稳定的12小时光/暗循环中。实验组（EP）的三只小鼠通过轻敲笼子经历了5小时的睡眠剥夺，而对照组（CT）的三只小鼠则有5小时的正常睡眠。所有的小鼠随后通过脱颈处理后，进行解剖，大脑进行OCT包埋。

<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_fig2.png" alt="描述" width="600"/>
</div>


Figure 2. Workflow of Stereo-seq V1.3.The whole workflow includes samplepreparation, stain and image, mRNA captureand cDNA synthesis, library construction,Sequencing, and Data analysis andvisualization.


图2. Stereo-seq V1.3的工作流程。
整个工作流程包括样本准备、染色和成像、mRNA捕获和cDNA合成、文库构建、测序以及数据分析和可视化。

## Results 结果

### 细胞聚类及注释

<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_fig3.png" alt="描述" width="500"/>
</div>

Figure 3. Brain cell clustering and annotation. a. Over 100 thousand cells persample were segmented, and 87 subclasses were annotated using the Allen Brain Atlas single-cell dataset. b. Dot plot of marker genes for DG, CA1, CA2, and CA3 in the Allen Brain dataset. c. Dot plot of marker genes for DG, CA1, CA2, and CA3 in CT2. d. Clustering plot of the hippocampus. e. UMAP projection of the hippocampus by clustering. f. Detail of the CA2 subclusters.  


图3. 脑细胞聚类和注释
a. 每个样本中超过10万个细胞被分割，并使用Allen Brain Atlas单细胞数据集对87个亚类进行了注释。b. Allen Brain数据集中DG、CA1、CA2和CA3的标记基因的点图。c. CT2中DG、CA1、CA2和CA3的标记基因的点图。d. 海马体的聚类图。e. 海马体的UMAP投影聚类图。f. CA2亚群的详细信息。

### 细胞分割及基因数

表格1.图像辅助流程分割后的细胞数量和基因数量。


Table 1. Cell numbers and gene numbers after segmentation with an image-facilitated pipeline.
<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_tab1.png" alt="描述" width="500"/>
</div>

### 差异基因分析及通路富集

<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_fig4.png" alt="描述" width="500"/>
</div>

Figure 4. Differential gene expression after sleep deprivation. a. Main brain areas. The brain was divided into isocortex, hippocampus, thalamus, hypothalamus, and OLF_CTXs_CUN (olfactory areas, cortical subplate, and cerebral nuclei). b. Bar graph of enriched GO terms across differentially expressed genes (DEGs) in the hippocampus. c. Bar graph of enriched GO terms across DEGs in the thalamus. d. Bar graph of enriched GO terms across DEGs in the isocortex. e. Enrichment network for hippocampus with DEGs after sleep deprivation.


图4. 睡眠剥夺后的差异基因表达。a.主要脑区。脑被分为等皮层、海马体、丘脑、下丘脑和OLF_CTXs_CUN（嗅觉区、皮层下板和脑核）。b.在海马体中富集的差异表达基因（DEGs）的GO术语条形图。c.在丘脑中富集的DEGs的GO术语条形图。d.在等皮层中富集的DEGs的GO术语条形图。e.睡眠剥夺后海马体中DEGs的富集网络。

### 细胞通讯

<div align="center">
<img src="https://github.com/yiji-stomics/brain_tutorials/blob/main/tutorials_figs/introduction/introduction_fig5.png" alt="描述" width="500"/>
</div>

Figure 5. Changes in cell-to-cell interactions after sleep deprivation. a. Cell types in the isocortex. b. Distribution of the subcluster “334 Microglia NN” in the isocortex. c. Autocrine and paracrine cell interactions between “021 L4 RSP-ACA Glut” and other cell types on the SLIT pathway in CT1. d. Autocrine and paracrine cell interactions between “021 L4 RSP-ACA Glut” and other cell types on the SLIT pathway in EP1. e. Cell contact interactions between “334 Microglia NN” and other cell types on the ApoE pathway in CT1. f. Cell contact interactions between “334 Microglia NN” and other cell types on the ApoEpathway in EP1.  


图5. 睡眠剥夺后细胞间相互作用的变化。a.等皮层中的细胞类型。b.等皮层中亚群“334 微胶质细胞 NN”的分布。c. CT1中“021 L4 RSP-ACA Glut”与SLIT通路上其他细胞类型之间的自分泌和旁分泌细胞相互作用。d. EP1中“021 L4 RSP-ACA Glut”与SLIT通路上其他细胞类型之间的自分泌和旁分泌细胞相互作用。e. CT1中“334 微胶质细胞 NN”与APOE通路上其他细胞类型的细胞接触相互作用。f. EP1中“334 微胶质细胞 NN”与APOE通路上其他细胞类型的细胞接触相互作用。

## Conclusion 结论
These findings indicate that sleep deprivation affects brain functions, providing insights into the molecular mechanisms underlying the effects of sleep deprivation and offering a high-resolution transcriptomics profiling database and potential directions for future research on related diseases.

这些发现表明睡眠剥夺会影响脑功能，为睡眠剥夺效应的分子机制提供了洞察，并提供了一个高分辨率的转录组学分析数据库和未来相关疾病研究的潜在方向。
