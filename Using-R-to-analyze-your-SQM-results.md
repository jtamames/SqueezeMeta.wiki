You have just run SqueezeMeta and now you are ready to analyse the results.
But... there are too many useful tables!
How can you face them? Try SQMtools package to explore easily your results with R!

![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/workflow_SQMtools.png)
*Basic workflow of SQMtools package.*  

All the functions and options are fully explained in the manual of this package, but for simplicity we provide some examples here.  

We have used 16 samples from Hadza hunter-gatherer (8) and italians (8) gut microbiomes (Schnorr, S. L., Candela, M., Rampelli, S., Centanni, M., Consolandi, C., Basaglia, G., ... & Fiori, J. (**2014**). Gut microbiome of the Hadza hunter-gatherers. *Nature communications, 5*, 3654).

**NOTE:**   
**Make sure you have run the script sqm2tables.py to generate the necessary tables in your project directory**  
For more information, please see the SqueezeMeta manual.  
(In this case, the project directory is *~/SqueezeMeta/test/Hadza_16* ; and the output directory is *~/SqueezeMeta/test/Hadza_16/results/tables*) 
```
sqm2tables.py  ~/SqueezeMeta/test/Hadza_16 ~/SqueezeMeta/test/Hadza_16/results/tables
```
***
# First step: load your data 
Load the library
```R
    library('SQMtools')
```
Set the working directory
```R
    setwd('~/SqueezeMeta/test/Hadza_16')
```
**NOTE:**   
**You should change the path, depending on your own directory structure**    

- Load your data: the loadSQM(project path) function
```R
    Hadza = loadSQM('~/SqueezeMeta/test/Hadza_16/Hadza')
```

Now, all the information is condensed in one R object with the following structure:   

![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/SQM_object.png)
*Structure of the SQM R object.*

So, you can access to any dataframe/matrix/vector using the syntax:
data_analysed = [object]\$lvl1 \$lvl2\$lvl3
where lvl1, lvl2 and lvl3 must be replaced by the chosen options (look the previous figure).
Examples:  

- Matrix with genus vs. abundances   
```R
    genus_tax = Hadza$taxa$genus$abund  
    genus_tax[1:5,1:5]  
```
```R
    ##                                    H1  H10  H11  H12  H13
    ## Methanobrevibacter               5865 8009 3076 1499 2698
    ## Unclassified Methanobacteriaceae   12   19    8    2    0
    ## Unclassified Methanobacteriales     4  218   50   18    2
    ## Methanoculleus                     52  307   67   31   14
    ## Unclassified Methanomicrobiales  2015 3716  956  450  122
```
- Matrix with COGs vs. abundances    
```R
     COG_table = Hadza$functions$COG$abund
     COG_table[1:5,1:5]
```
```R
    ##           H1   H10  H11  H12  H13
    ## COG0001 2132  8366 2310 1228 2004
    ## COG0002 6825 12732 2910 1771 5605
    ## COG0003   17    58    7    2    2
    ## COG0004 1192  4066  923  568 1458
    ## COG0005 3305  9352 2236 1408 4718
```    
- Raw table from SQM: orftable  
```R
    orf_table = Hadza$orfs$table
    orf_table[1:5,1:5]
```
```R
    ##                    Contig ID Molecule   Method Length NT Length AA
    ## Merged_1_1-210      Merged_1      CDS Prodigal       211        71
    ## Merged_1_630-1955   Merged_1      CDS Prodigal      1327       443
    ## Merged_1_2437-3258  Merged_1      CDS Prodigal       823       275
    ## Merged_10_304-855  Merged_10      CDS Prodigal       553       185
    ## Merged_10_807-3116 Merged_10      CDS Prodigal      2311       771
```
- Make a summary of the object   
```R
    sum_Hadza = summary(Hadza)
```
```R
    sum_Hadza$project_name
```
```R
    ## [1] "Hadza"
```
```R   
    sum_Hadza$samples
```
```R   
    ##  [1] "H1"   "H10"  "H11"  "H12"  "H13"  "H15"  "H14"  "H16"  "IT1"  "IT11"
    ## [11] "IT13" "IT14" "IT2"  "IT3"  "IT4"  "IT5"
```
```R
    sum_Hadza$reads_in_orfs
```
```R    
    ##       H1      H10      H11      H12      H13      H15      H14      H16 
    ## 21199099 45550133 11599756  6713607 21470435 13890797 55213197 23139967 
    ##      IT1     IT11     IT13     IT14      IT2      IT3      IT4      IT5 
    ##  2633265  6128511  2838603  1923635 13131590 11294172  3461692 27749023
```
***
**NOTE:**  
**If you feel comfortable using R, please feel free to load the data and explore it on your way.**  
**If not, we provide you with some functions that could facilitate the analysis:**  
  
***

# Who is there?

## General View of Taxonomy at custom level
```R
    plotTaxonomy(Hadza, rank = 'phylum', count = 'percent')
```  
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_tax_phylum.png)
```R
    plotTaxonomy(Hadza, rank = 'family', count = 'percent')
``` 
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_tax_family.png)
 
As it can be observed, there are some differences:  
- *Firmicutes*: are present in both, but they are more abundant in the microbiome of italians  
- *Bacteroidetes*: are present in both with different abundances 
- *Proteobacteria & Spirochaetes*: are more abundant in the microbiome of Hadza people although there are variations among samples  
- *Actinobacteria*: are more abundant in italian microbiomes.  

## General View of Taxonomy: exploring more options
 
As you have seen, it is possible to choose any rank to be plotted, or even specific taxa to be shown. By default, you'll see the most abundant taxa with 'Unclassified' data and with a group called 'Other' with the rest of the taxa. Moreover, there are more options, explained in the manual, to customize your plot: pick your own colors, remove 'Unclassified' from the plot, rescale the abundances of the data ...

```R    
    plotTaxonomy(Hadza, rank = 'phylum', count = 'percent', tax = 
    c('Proteobacteria','Actinobacteria','Spirochaetes'), rescale = F, color = 
    c('yellowgreen','tan3','cornflowerblue'), others = F)
```
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_tax_select_noscale.png)
```R     
    plotTaxonomy(Hadza, rank = 'phylum', count = 'percent', tax = 
    c('Proteobacteria','Actinobacteria','Spirochaetes'), rescale = T, color = 
    c('yellowgreen','tan3','cornflowerblue'), others = F)
```
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_tax_select_scale.png)

***

# What are they doing?
## General View of Functions: KEGG, COG and PFAMs

Now, we know something about the microbial diversity in the samples, but what are they doing? We need a functional view of the metagenomes: 
```R
    plotFunctions(Hadza, fun_level = 'KEGG', count = 'tpm', N = 15)
```
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_KEGG.png)

Maybe after visualizing this plot you realize that it's something useful that you want to analyse with more detail. For instance, you may be interested in analysing an specific KEGG.  

### How to extract a protein sequence annotated as a specific KEGG  

We observed that KEGG 'K07133', which is an 'Uncharacterised protein', has a higher abundance in Hadza samples. Which is the protein sequence annotated with this KEGG?  
```R
    # Extract the orf annotated with that KEGG
    orf=Hadza$orfs$table[grepl('K07133', Hadza$orfs$table$`KEGG ID`) ,1:15] # see COGs, PFAM...
    # Extract the sequence
    sequence=Hadza$orfs$seqs[rownames(orf)]
    sequence
```
```R
    ##k141_24807_H15_653-1093                                                                                         
    ## "TDVLNSLLHIRNADVYVTGSNSKFLSKDVVTELRKMVDEQGMSLLISSHQLNEIEKIADRIIYIENGKIKEVEKQEQTITYQIRVNKIITDHRFRKLSDFLYEFSIQNPNELSVYLRKLERECIQLLDITNTSDDLENMYTRIYGE*"
```  
Now, you can do whatever you want with the sequence: run a BLAST, try to find out more about its domains, making multiple alignments with other proteins ...

***

# Diferencial abundances with DESeq2

What functions are more abundant in Hadza? We use DESeq2 package to analyse which functions are significantly more abundant in Hadza or Italians samples. All you have to do is select the matrix with your data from the SQM object and make a metadata table:
```R
    # Tutorial adapted from http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html (by Michael I. Love, Simon Anders, and Wolfgang Huber)

    library('DESeq2')
    # Required: matrix with the raw abundances, colData (metadata file)
    # metadata file with the origin of the samples
    metadata = as.data.frame(c(rep('H',8), rep('I',8)))
    rownames(metadata) = colnames(Hadza$functions$KEGG$abund)
    colnames(metadata) = 'condition'
    
    # Verify sample order
    all(rownames(metadata) == colnames(Hadza$functions$KEGG$abund))
```
```R
    ## [1] TRUE
```
```R
    # Convert your data to the format required by DESeq2
    dds = DESeqDataSetFromMatrix(countData = Hadza$functions$KEGG$abund, colData = metadata, design = ~ condition)
    # Remove low abundant KEGGs:
    keep = rowSums(counts(dds)) >= 10
    dds = dds[keep,]
    # Choose factor levels
    dds$condition = factor(dds$condition, levels = c('H','I'))
    # Run DESeq2
    dds2 = DESeq(dds)
    results = results(dds2, name = 'condition_I_vs_H')
    results[1:5,1:5]
```
```R
    ## log2 fold change (MLE): condition I vs H 
    ## Wald test p-value: condition I vs H 
    ## DataFrame with 5 rows and 5 columns
    ##          baseMean log2FoldChange     lfcSE      stat       pvalue
    ##         <numeric>      <numeric> <numeric> <numeric>    <numeric>
    ## K00001  951.54696      0.4666216 0.3042427  1.533715 1.250998e-01
    ## K00002  327.64415      0.5490122 0.3493412  1.571565 1.160516e-01
    ## K00003 2386.32167      0.7884980 0.1616490  4.877839 1.072542e-06
    ## K00004   53.06224     -1.3618243 0.6585688 -2.067854 3.865374e-02
    ## K00005  888.70193      0.7677171 0.3270560  2.347357 1.890714e-02
```

Is there a differential abundance in KEGG: K02027, K10118, K10119 that are related to the use of raffinose/melibiose/stachyose and other sugars? (For example, we set the adjusted p value cutoff to 0.01, but other values can be set)
```R
    results['K02027',] # No
```
```R
    ## log2 fold change (MLE): condition I vs H 
    ## Wald test p-value: condition I vs H 
    ## DataFrame with 1 row and 6 columns
    ##         baseMean log2FoldChange     lfcSE      stat      pvalue       padj
    ##        <numeric>      <numeric> <numeric> <numeric>   <numeric>  <numeric>
    ## K02027  5529.294      0.6368836  0.228474  2.787554 0.005310763 0.01274869
```
```R
    results['K10118',] # Yes
```
```R
    ## log2 fold change (MLE): condition I vs H 
    ## Wald test p-value: condition I vs H 
    ## DataFrame with 1 row and 6 columns
    ##         baseMean log2FoldChange     lfcSE      stat    pvalue         padj
    ##        <numeric>      <numeric> <numeric> <numeric> <numeric>    <numeric>
    ## K10118  3184.339        1.61537 0.2642823  6.112292 9.821e-10 1.624102e-08
```
```R
    results['K10119',] #Yes
```
```R
    ## log2 fold change (MLE): condition I vs H 
    ## Wald test p-value: condition I vs H 
    ## DataFrame with 1 row and 6 columns
    ##         baseMean log2FoldChange     lfcSE      stat       pvalue
    ##        <numeric>      <numeric> <numeric> <numeric>    <numeric>
    ## K10119  3129.757        1.59635 0.2580223   6.18687 6.137055e-10
    ##                padj
    ##           <numeric>
    ## K10119 1.051034e-08
```
```R
    # Order results according to their pval and their log2FoldChange
    resOrder = results[order(results$pvalue, results$log2FoldChange),]
    plotMA(results, ylim = c(-2,2))
```
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_KEGG_deseq2.png)
***

#  Explore a subset of your data  

At this point, is important to mention that it is possible to subset all the results related to a specific taxon/function. The result is an object with the same structure described previously, but only with the information related to the selected feature. The best of it: you can make the same plots than before, but just with the information that you really want.  

## A specific taxon  

We select the taxon 'Proteobacteria' at the phylum level and plot the taxonomy at the genus level and the most abundant functions:  
```R
    proteo = subsetTax(Hadza, 'phylum',tax = 'Proteobacteria', rescale_copy_number = F)
    # Extract more abundant genus in this taxa (mostAbundant function will be your best ally):
    moreabundant_genus_proteo = mostAbundant(data = proteo$taxa$genus$percent, N = 30, rescale = T, others = T)
    # We can plot it with a heatmap or with the previous function plotTaxonomy
    # Bonus: If you have any data in a dataframe or matrix, with samples in columns and features in rows, you can plot it using our functions: plotHeatmap and plotBars.
    plotHeatmap(moreabundant_genus_proteo, label_x = 'Sample', label_y = 'Taxa', label_fill = 'percent')
```
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_proteo_tax.png)
```R
    plotFunctions(proteo, fun_level = 'KEGG',count = 'copy_number', N = 18)
```
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_proteo_functions.png)

## Study specific functions

In this case, we do a subset of all the functions that contains the word 'antibiotic' and plot the taxa involve with these functions:
```R
    antibiotic = subsetFun(Hadza, fun = 'antibiotic', rescale_copy_number = F) 
    plotTaxonomy(antibiotic, 'genus','percent', N = 10, rescale = T, others = T)
```
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_antibiotic_genus.png)

## Make a complex subset combining some of them!  

Other option is to make more complex subsets combining taxa and functions subsets:
```R
    bacteroidetes = subsetTax(Hadza, 'phylum','Bacteroidetes')
    bacteroidetes_carbohydrates = subsetFun(bacteroidetes, 'Carbohydrate metabolism')
    proteobacterias = subsetTax(Hadza, 'phylum','Proteobacteria')
    proteobacterias_aminoacids = subsetFun(proteobacterias, 'Amino acid metabolism')
    bact_carbo_proteo_amino = combineSQM(bacteroidetes_carbohydrates, proteobacterias_aminoacids, rescale_copy_number = F)
```
***

# Export results

If you don't feel comfortable using R, you can export your tables and open them with Excel.
```R
    exportTable(bact_carbo_proteo_amino$functions$COG$tpm, 'Hadza_COG.tsv')
```
***

# Compare your samples using ordination methods with vegan

Sometimes, it is useful to make an ordination plot or a cluster of your samples according to their similarity. If you use 'vegan' package, you only have to take into account that you need to transpose the data.  
```R
    library('vegan')
    ordination_data = t(Hadza$taxa$family$percent)

    MDS = metaMDS(ordination_data)
    plot(MDS,display = 'sites',type = 't')
```
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_KEGG_NMDS.png)
```R
    with(metadata, levels(condition))
    colvec = c('cornflowerblue','yellowgreen')
    plot(MDS, display = 'sites')
    with(metadata, points(MDS, display = 'sites', col = colvec[condition], pch = 19))
    with(metadata, legend('topright', legend = levels(condition), col = colvec, pch = 21, pt.bg = colvec))
```
![](https://github.com/jtamames/SqueezeMeta/blob/images/R_figures/Hadza_KEGG_NMDS_color.png)

# The end

This tutorial provides you with some examples. Now you have a tool to explore the basic information contained in your results, but this is just the beginning of the analysis. The next step is to continue examining your results, good luck!!