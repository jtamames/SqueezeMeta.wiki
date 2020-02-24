You have just run SqueezeMeta and now you are ready to analyze the results.
But... there are too many useful tables!
How can you face them? Try SQMtools package to explore easily your results with R!  

![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/workflow_SQMtools.png)
*Basic workflow of SQMtools package.*  

All the functions and options are fully explained in the manual of this package, but for simplicity we provide some examples here.  

All the functions and options are fully explained in the manual of this package, but for simplicity we provide some examples here.  

We have used 16 samples from Hadza hunter-gatherer (8) and italians (8) gut microbiomes (Schnorr, S. L., Candela, M., Rampelli, S., Centanni, M., Consolandi, C., Basaglia, G., ... & Fiori, J. (**2014**). Gut microbiome of the Hadza hunter-gatherers. *Nature communications, 5*, 3654).

**NOTE:**   
**You should change paths, depending on your own directory structure**    

***
# 1: Load your data 
First of all, load the SQMtools R package and your data:

```R 
library('SQMtools')
Hadza = loadSQM('/media/disk6/natalia/Hadza16')
```

This function creates an object with all the information gathered, without opening and reading at least three different tables! The structure of the object is shown down below. 

![SQM_object.png](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/SQM_object.png)
 
*SQM Object structure*  

In order to access any data, use the next syntax:  
data_analysed = [object]\$lvl1 \$lvl2\$lvl3  
where lvl1, lvl2 and lvl3 must be replaced by the chosen options (look the previous figure).

Some examples to help you:  
Eg:  
```R
# Matrix with genus vs. abundances
genus_tax=Hadza$taxa$genus$abund
genus_tax[1:5,1:5]
```

```
                                        H1 H10 H11 H12 H13
Unclassified Candidatus Aenigmarchaeota 46  13   5   1   0
Unclassified Candidatus Altiarchaeota    0   0   0   0   2
Unclassified Candidatus Bathyarchaeota  10 238  74  34  17
Unclassified Candidatus Korarchaeota     8   0   0   0   0
Unclassified Candidatus Lokiarchaeota    4  30   8   5  24
```
```R
# Matrix with COGs vs. abundances
COG_table=Hadza$functions$COG$abund
COG_table[1:5,1:5]
```
```
         H1   H10  H11  H12  H13
COG0001 2560  9376 2613 1382 2306
COG0002 7475 14024 3281 2022 6014
COG0003   48    95   22    3    4
COG0004 1446  4754 1111  652 1670
COG0005 3724 10696 2625 1592 5021
```
```R
# Raw table from SQM: orftable
orf_table=Hadza$orfs$table
orf_table[1:5,1:5]
```
```
                  Contig ID Molecule   Method Length NT Length AA
megahit_1_116-250 megahit_1      CDS Prodigal       136        46
megahit_2_3-284   megahit_2      CDS Prodigal       283        95
megahit_3_2-268   megahit_3      CDS Prodigal       268        90
megahit_4_1-261   megahit_4      CDS Prodigal       262        88
megahit_5_3-620   megahit_5      CDS Prodigal       619       207
```

Then, it is good to make a summary of the project to discard occasional problems. Eg:  

```R
sum_Hadza = summary(Hadza)
```
```R
sum_Hadza$project_name
```
```
[1] "Hadza16"
```
```R
sum_Hadza$samples
```
```
[1] "H1"   "H10"  "H11"  "H12"  "H13"  "H15"  "H14"  "H16"  "IT1"  "IT11"
[11] "IT13" "IT14" "IT2"  "IT3"  "IT4"  "IT5"
```
```R
sum_Hadza$reads_in_orfs
```
```
      H1      H10      H11      H12      H13      H15      H14      H16      IT1     IT11     IT13     IT14      IT2      IT3      IT4      IT5 
23847271 52692441 13718056  7833832 23807939 16412877 61547031 25641150  3191223  7090403  3415890  2472831 15259976 12563001  4362936 29855475
```
**NOTE:**  
**If you feel comfortable using R, please feel free to load the data and explore it on your way.**  
**If not, we provide you with some functions that could facilitate the analysis:**  

Now, start exploring!  

***
# 1: Who is there?

Plot taxonomy at phylum and family levels:

```R
plotTaxonomy(Hadza, rank='phylum', count='percent')
```

![Fig1_Hadza16_phylum.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig1_Hadza16_phylum.svg)

*Taxonomy at phylum level*

```R
plotTaxonomy(Hadza, rank='family', count='percent')
```

![Fig2_Hadza16_family.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig2_Hadza16_family.svg)

**Note: you can save the plot using R functions. Check their documentation for more options!**
```R
# Option A
#Save a svg/png file
svg('Fig1.svg') # To save a png, it would be png('Fig1.png')
plotTaxonomy(Hadza, rank='family', count='percent') #Plot
dev.off()

# Option B
#Use ggplot2
library(ggplot2)
image = plotTaxonomy(Hadza, rank='family', count='percent')
ggsave(file='Fig1.svg', plot = image, width=10, height=8) #svg, maybe you need 'svglite' library
ggsave(file='Fig1.png', plot = image, width=10, height=8) #png
```

*Taxonomy at family level*

As it can be observed, there are some differences:  
- *Firmicutes*: are present in both, but they are more abundant in the microbiome of italians  
- *Bacteroidetes*: are present in both with different abundances 
- *Proteobacteria & Spirochaetes*: are more abundant in the microbiome of Hadza people although there are variations among samples  
- *Actinobacteria*: are more abundant in italian microbiomes.  

But don't settle for this! We provide you with some extra features such as customizing colors, scaling percentages, choosing the most abundant or your most favourite taxa, plotting or not the 'Unclassified' or grouping the less abundant taxa in the category 'Other'.  


```R
# Choosing taxa without rescaling and without 'Other'
plotTaxonomy(Hadza, rank='phylum', count='percent', tax = c('Proteobacteria','Actinobacteria','Spirochaetes'), rescale = F, color = c('yellowgreen','tan3','cornflowerblue'), others = F)
```
![Fig4_Hadza16_tax.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig4_Hadza16_tax.svg)

*Proteobacteria, Actinobacteria and Spirochaetes percentages without rescaling and regarding the rest of taxa*

```R
# Choosing taxa rescaling and without 'Other'
plotTaxonomy(Hadza, rank='phylum', count='percent', tax=c('Proteobacteria','Actinobacteria','Spirochaetes'), rescale = T, color = c('yellowgreen','tan3','cornflowerblue'), others = F)
```

![Fig5_Hadza16_taxrescale.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig5_Hadza16_taxrescale.svg)

*Proteobacteria, Actinobacteria and Spirochaetes percentages rescaling and without regarding the rest of taxa*

***
# 2: What are they doing?

Now, we know something about the microbial diversity in the samples, but what are they doing? We need a functional view of the metagenomes (KEGG, COG and PFAM annotations), here we show you how to visualize it:  

```R
plotFunctions(Hadza, fun_level = 'KEGG', count = 'tpm', N = 15)
```
![Fig6_Hadza16_KEGG_TPM.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig6_Hadza16_KEGG_TPM.svg)

*KEGG functional profile*

Maybe now you realize that it's something useful that you want to analyze with more detail. We observed that KEGG 'K07133', which is an 'Uncharacterised protein', has a higher abundance in Hadza samples. Which is the protein sequence annotated with this KEGG?  

```R
# Extract the orf annotated with that KEGG
orf = Hadza$orfs$table[Hadza$orfs$table$`KEGG ID` == 'K07133', 1:15] # see COGs, PFAM...
# Extract the sequence
sequence=Hadza$orfs$seqs[rownames(orf)]
```
```
megahit_1163508_371-1111 
"MVEKSNIDMLNRKIYSYLRDFFETEKKALLVSGARQVGKTFAIRKVGAECFADVVEFNFLNNPKYREAFKSPSDAKEILLRLSALAEKKLIPGTTLVFFDEVQECPEMVTAIKFLVEEGSYRYVMSGSLLGVELKDIRSVPVGYMAERDENYKVEGYEKGMQRFYAYLSLFTMSMLGLVVATNIFQMYLFWELVGVCSYLLIGFYYPKHAAVHASKKAFKKLELDPPSHLATRCAMGTSHSYRHHR*" 
```
Now, you can do whatever you want with the sequence: run a BLAST, try to find out more about its domains, make a multiple alignment with other proteins ...

***
# 3: Subset data

At this point, is important to mention that it is possible to subset all the results related to a specific taxon/function/bin. The result is an object with the same structure described previously, but only with the information related to the selected feature. The best of it: you can make the same plots than before, but just with the information that you really want.

## 3.1  Explore a specific taxon

We select the taxon 'Proteobacteria' at the phylum level and plot the taxonomy at the genus level and the most abundant functions:  

```R  
proteo=subsetTax(Hadza, 'phylum',tax='Proteobacteria', rescale_copy_number = F)
plotTaxonomy(proteo, 'genus','percent', N=10, rescale = T, others = T)
```

![Fig12_Hadza16_proteo_Tax.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig12_Hadza16_proteo_Tax.svg)

*Taxonomy at genus level from the Proteobacteria subset*

```R  
plotFunctions(proteo, fun_level = 'KEGG',count = 'copy_number')
```

![Fig9_Hadza16_proteo_Fun.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig9_Hadza16_proteo_Fun.svg)
*KEGG functional profile using copy number*


## 3.2: Study specific functions

In this case, we do a subset of all the functions that contains the word 'antibiotic' and plot taxa involve with them:

```R
antibiotic = subsetFun(Hadza, fun = 'antibiotic', rescale_copy_number = F) 
plotTaxonomy(antibiotic, 'genus','percent', N = 10, rescale = T, others = T)
```

![Fig11_Hadza16_antiobiotic_Tax.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig11_Hadza16_antiobiotic_Tax.svg)

*Taxonomy based on antibiotic subset*

```R
plotFunctions(proteo, fun_level = 'KEGG',count = 'tpm')
```
![Fig15_Hadza16_antibiotic_Fun.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig15_Hadza16_antibiotic_Fun.svg)

*Plot TPM of most abundant KEGGs from antibiotic subset*  

***
## 3.3: Combine different subsets!  

Eg: Subset contigs with genes from carbohydrates metabolism of *Bacteroidetes* and genes related with Amino acid metabolism of *Proteobacteria*  

```R
bacteroidetes = subsetTax(Hadza, 'phylum','Bacteroidetes')
bacteroidetes_carbohydrates = subsetFun(bacteroidetes, 'Carbohydrate metabolism')
proteobacterias = subsetTax(Hadza, 'phylum','Proteobacteria')
proteobacterias_aminoacids = subsetFun(proteobacterias, 'Amino acid metabolism')
bact_carbo_proteo_amino = combineSQM(bacteroidetes_carbohydrates, proteobacterias_aminoacids, rescale_copy_number = F, tax_source = "contigs")
bact_carbo_proteo_amino = combineSQM(bacteroidetes_carbohydrates, proteobacterias_aminoacids, rescale_copy_number = F)
```
```R
plotTaxonomy(bact_carbo_proteo_amino, 'phylum','percent', N = 10, rescale = T, others = T)
```
![Fig16_Hadza16_combine_Tax_ProteoBacteroidetes.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig16_Hadza16_combine_Tax_ProteoBacteroidetes.svg)

*Taxonomy at phylum level from Carbohydrates metabolism of Bacteroidetes and Amino acid metabolism of Proteobacteria subset*  

```R
plotFunctions(bact_carbo_proteo_amino, fun_level = 'KEGG', count = 'tpm')
```
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig17_Hadza16_combine_Fun_CarboAmino.svg) 

*TPM of most abundant KEGGs from from Carbohydrates metabolism of Bacteroidetes and Amino acid metabolism of Proteobacteria subset*  

***
# 4: Export results  

## 4.1 Export table  
If you don't feel comfortable using R, you can export your tables and open them with *Excel* or *LibreOffice Calc*:    

```R
exportTable(bact_carbo_proteo_amino$functions$COG$tpm, 'Hadza_COG.tsv')  
```

## 4.2 Export Krona  

If you prefer exploring your results with Krona charts, now, you can!:  
    
```R
exportKrona(Hadza)
```
![Krona.png](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Krona.png) 
*Snapshot of Hadza Krona chart*  

## 4.3 Export Pathways  

Other useful feature is the option of analyzing KEGG pathways, by this way, you can check if a KEGG pathway is complete or not in a specific sample or all of them: 

Eg: KEGG PATHWAY: ko00626 'Naphthalene degradation'  

```R
exportPathway(Hadza, "00626", output_suffix = "naphtalene.degradation")
```

![ko00626.naphtalene.degradation.multi.png](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/ko00626.naphtalene.degradation.multi.png)

*Naphthalene degradation pathway for all samples. Red coloured enzymes are present in the data. The area coloured depend on the number of samples*  

```R
exportPathway(Hadza, "00626", output_suffix = "H15.naphtalene.degradation", samples = 'H15')
```

![ko00626.H15.naphtalene.degradation.png](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/ko00626.H15.naphtalene.degradation.png) 
*Nahpthalene degradation pathway in sample 'H15'. Red coloured enzymes are present in this sample.*  

```R
exportPathway(Hadza, "00626", output_suffix = "IT5.naphtalene.degradation", samples = 'IT5')
```

![ko00626.IT5.naphtalene.degradation.png](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/ko00626.IT5.naphtalene.degradation.png)

*Naphthalene degradation pathway for sample 'IT5'. Red coloured enzymes are present in this sample.*    

***
# 5: Use other R packages  

Are you wondering how to use SQM Object with other packages? Keep on reading!

## 5.1: Running frequent statistical tests. Eg: Welch's t-test  

```R
H_UnclassifiedBacteria = Hadza$taxa$phylum$percent['Unclassified Bacteria',grep('H',colnames(Hadza$taxa$phylum$percent))]
I_UnclassifiedBacteria = Hadza$taxa$phylum$percent['Unclassified Bacteria',grep('I',colnames(Hadza$taxa$phylum$percent))]
boxplot(H_UnclassifiedBacteria, I_UnclassifiedBacteria, names = c('Hadza','Italy'), col = 'cornflowerblue')
t.test(H_UnclassifiedBacteria, I_UnclassifiedBacteria)
```
```
	Welch Two Sample t-test

data:  H_UnclassifiedBacteria and I_UnclassifiedBacteria
t = 12.587, df = 8.7739, p-value = 6.486e-07
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
 4.847650 6.982123
sample estimates:
mean of x mean of y 
 7.477973  1.563086 
```

![Fig3_ttest.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig3_ttest.svg)
*Welch Two Sample t-test*  

## 5.2: Diferencial abundances with DESeq2  

What functions are more abundant in Hadza? We use DESeq2 package to analyse which functions are significantly more abundant in Hadza or Italians samples. All you have to do is select the matrix with your data from the SQM object and make a metadata table:

```R
# Tutorial based on http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html
# Load the package
library('DESeq2')
# Required: matrix with the raw abundances, colData (metadata file)
metadata=as.data.frame(c(rep('H',8), rep('I',8)))
rownames(metadata)=colnames(Hadza$functions$KEGG$abund)
colnames(metadata)='condition'
# Verify sample order
all(rownames(metadata)==colnames(Hadza$functions$KEGG$abund))
# Convert your data to the format required by DESeq2
dds = DESeqDataSetFromMatrix(countData = Hadza$functions$KEGG$abund, colData = metadata, design = ~ condition)
# Remove low abundant KEGGs:
keep = rowSums(counts(dds)) >= 10
dds = dds[keep,]
# Choose factor levels
dds$condition=factor(dds$condition, levels=c('H','I'))
# Run DESeq2
dds2=DESeq(dds)
results=results(dds2, name='condition_I_vs_H')
results[1:5,1:5]
```
```
    log2 fold change (MLE): condition I vs H 
Wald test p-value: condition I vs H 
DataFrame with 5 rows and 5 columns
               baseMean    log2FoldChange             lfcSE              stat               pvalue
              <numeric>         <numeric>         <numeric>         <numeric>            <numeric>
K00001 1291.23985741725 0.607909570804815 0.174959389468554  3.47457528659287 0.000511662759798177
K00002  438.09286254096 0.428245565866492 0.324981571370765  1.31775338540017     0.18758621704758
K00003 2998.97560834527 0.724482191630482 0.132633790762336  5.46227463956501 4.70072086587592e-08
K00004 162.595228653983 0.289371994908989 0.636193096156962 0.454849316437088    0.649217647981264
K00005  1108.8180367457 0.713301028333766  0.28072279365329  2.54094446357903   0.0110553478455059
```
Is there a differential abundance in KEGG: K02027, K10118, K10119 that are related to the use of raffinose/melibiose/stachyose and other sugars? (For example, we set the adjusted p value cutoff to 0.01, but other values can be set)
 
```R  
results['K02027',] #no
```
``` 
    log2 fold change (MLE): condition I vs H 
Wald test p-value: condition I vs H 
DataFrame with 1 row and 6 columns
               baseMean    log2FoldChange             lfcSE             stat             pvalue               padj
              <numeric>         <numeric>         <numeric>        <numeric>          <numeric>          <numeric>
K02027 6932.65361062018 0.521539230808622 0.206597520473156 2.52442154007549 0.0115888870972568 0.0270043621500422
```

```R
results['K10118',] # yes
```
```
    log2 fold change (MLE): condition I vs H 
Wald test p-value: condition I vs H 
DataFrame with 1 row and 6 columns
               baseMean  log2FoldChange             lfcSE             stat               pvalue                 padj
              <numeric>       <numeric>         <numeric>        <numeric>            <numeric>            <numeric>
K10118 3716.44778889472 1.3285492725551 0.254716482929745 5.21579623459834 1.83029292769255e-07 2.21304473863021e-06
```
```R
results['K10119',] # yes
```
```
log2 fold change (MLE): condition I vs H 
Wald test p-value: condition I vs H 
DataFrame with 1 row and 6 columns
               baseMean   log2FoldChange             lfcSE             stat               pvalue                 padj
              <numeric>        <numeric>         <numeric>        <numeric>            <numeric>            <numeric>
K10119 3725.85752286899 1.33302746659778 0.253344763315841 5.26171312621888 1.42719326262688e-07 1.76004697371128e-06
```
```R
# Order results according to their pval and their log2FoldChange
resOrder = results[order(results$pvalue, results$log2FoldChange),]
plotMA(results, ylim=c(-2,2))
```

![Fig7_Hadza16_deseq.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Fig7_Hadza16_deseq.svg)

*DESeq2, plotMA: shows the log2 fold changes of KEGGs over the mean of normalized counts for all the samples in the data. Points will be colored red if the adjusted p value is less than 0.1. Points which fall out of the window are plotted as open triangles pointing either up or down.*  

  
## 5.3: Comparing samples using ordination methods with vegan R package  

Sometimes, it is useful to make an ordination plot or a cluster of your samples according to their similarity. If you use 'vegan' package, you only have to take into account that you need to transpose the data.  

```R
library('vegan')
ordination_data=t(Hadza$taxa$family$percent)
MDS=metaMDS(ordination_data)
with(metadata, levels(condition))
colvec=c('cornflowerblue','yellowgreen')
plot(MDS, display='sites')
with(metadata, points(MDS, display = 'sites', col = colvec[condition], pch = 19))
with(metadata, legend('topright', legend = levels(condition), col = colvec, pch = 21, pt.bg = colvec))
```

![NMDS.svg](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/NMDS.svg)

*Ordination methods (MDS) from SQMObject*  

# The end

This tutorial provides you with some examples. Now you have a tool to explore the basic information contained in your results, but this is just the beginning of the analysis. The next step is to continue examining your results, good luck!!

**Note: you can save your  R workspace**
```R
save.image('mySession.RData') #Save  R workspace
load('mySession.RData') #Load a previous  R workspace
```