You have run SqueezeMeta and now you want to explore easily your data. In this tutorial we explain the integration with the anvi'o analysis pipeline.  

![](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/SQManvio_schema.png)

*Schema to understand the integration of SQM in anvi'o.*  

Anvi'o is an analysis and visualization platform for ‘omics data (http://merenlab.org/software/anvio/). Citation: Eren, A. M., Esen, Ö. C., Quince, C., Vineis, J. H., Morrison, H. G., Sogin, M. L., & Delmont, T. O. **(2015)**. Anvi'o: an advanced analysis and visualization platform for 'omics data. *PeerJ, 3*, e1319. doi:10.7717/peerj.1319

We offer a set of instructions to visualize your results with anvi'o. However, we encourage you to check their webpage to learn more about its utilities as well as cite anvi'o properly.

We have used 16 samples from Hadza hunter-gatherer and italians gut microbiomes (Rampelli, S., Schnorr, S. L., Consolandi, C., Turroni, S., Severgnini, M., Peano, C., ... & Candela, M. (2015). Metagenome sequencing of the Hadza hunter-gatherer gut microbiota. Current Biology, 25(13), 1682-1693.)

**Note: You should change the path of the scripts and folders, depending on your own directory structure**

***
# 1: Activate the anvio environment 
Look anvi'o webpage and find out how activate it. This step will depend on how and where you have installed it.  
http://merenlab.org/2016/06/26/installation-v2/  

    conda activate anvio-6.1
 
***
# 2: Load SQM results into anvio:  
Now it is time to convert your SQM results into anvi'o formatted databases.    
You need to run the script anvi-load-sqm.py, which is in SqueezeMeta/utils/anvio_utils. The different options will be shown by running:  

    python3 ~/SqueezeMeta/utils/anvio_utils/anvi-load-sqm.py -h

Run anvi-load-sqm.py with your options. Eg:  

    python3 ~/SqueezeMeta/utils/anvio_utils/anvi-load-sqm.py -p Hadza16 -o Hadza16/results/anvio --num-threads 12 --min-contig-length 2500 --run-scg-taxonomy --run-HMMS

where:  
-p: SQM project directory  
-o: Path of the directory where your anvio results will be created  
--run-HMMS: run anvi-run-hmms command from anvi'o for identifying single-copy core genes  
--run-scg-taxonomy: run anvi-run-scg-taxonomy command from anvi'o for affiliating single-copy core genes with taxonomic names  
--min-contig-length: Minimun length of the contigs that will be profiled by anvio  
--num-threads: number of threads  

***  
# 3: Filter SQM results to visualize them:
If your metagenome is huge and it has lots of contigs, it would not be very useful to visualize all at the same time. For this reason, we provide a script to filter your contigs depending on the taxonomy, the functions or the coverage. The rules to write these queries are explained at the end of this tutorial as well as within the script.  

## Example 1:  
In this example, we have selected those contigs that contain genes annotated with the word 'antibiotic'. 

    ~/SqueezeMeta/utils/anvio_utils/anvi-filter-sqm.py -c Hadza16/results/anvio/CONTIGS.db -p Hadza16/results/anvio/PROFILE.db -t Hadza16/results/anvio/Hadza16_anvio_contig_taxonomy.txt -o Hadza16/results/anvio/antibiotic -q '(FUN CONTAINS antibiotic)'

Now explore the anvi'o interactive interface.  
![Figure1_antibioticView.png](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/Figure1_antibioticView.png)

*Fig. 1: View of anvi-interactive mode. The right panel allows the user control some features of the view such as splits' order, colors and sizes. The left panel indicates the values of abundances and taxonomy for the chosen contig. The graph contains items with information of items (eg. splits) and layers (eg. samples). Throughout this tutorial, we show the relative abundance of each split. Look http://merenlab.org/2016/02/27/the-anvio-interactive-interface/ for more information.*  

Make a zoom to analyse your results better:

![](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/Figure1_zoom_antibioticView.png)

*Fig. 2: Zoom of the anvi-interactive mode. Detail of splits and their abundances in the different samples.*   

If you wish it, you can export the figure into svg format and customize it.  

![Figure2_antibioticExport.svg](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/Figure2_antibioticExport.svg)

*Fig. 3: SVG file from the anvi-interactive view.*  
 
## Example 2:     

In this case, we are interested in visualizing those genes related with 'aromatic' pathways:  

    ~/SqueezeMeta/utils/anvio_utils/anvi-filter-sqm.py -c Hadza16/results/anvio/CONTIGS.db -p Hadza16/results/anvio/PROFILE.db -t Hadza16/results/anvio/Hadza16_anvio_contig_taxonomy.txt -q FUNH CONTAINS 'aromatic' -o Hadza16/results/anvio/aromatic  

![Figure3_aromaticView.svg](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/Figure3_aromaticView.svg)

*Fig. 4: View of splits that have a gene with an annotation of 'aromatic'.*  

If we use the interactive interface and we search for some functions such as 'salicylate hydroxylase',  we observe that it is present in Hadza microbiome contigs. This enzyme is involved in the mineralization of naphthalene (PMC93652).

![Figure4_aromaticSalicylateHydroxylase.svg](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/Figure4_aromaticSalicylateHydroxylase.svg)

*Fig. 5: Splits that contain at least one gene annotated with an 'salicylate hydroxylase' function are marked in red at the bottom of the figure.*  

Even it is possible to inspect each contig to see its genes and run a BLAST with their sequences.   

![Figure5_splitsView.png](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/Figure5_splitsView.png)

*Fig. 6: Splits view mode allows the user to identify genes in their contigs, see their annotation and even make a blast of their sequence.*  

## Example 3:      

Another option is analyzed the genus *'Ruminococcus'*, select it and then explore the results. Even you can take advantage of anvio's splits clustering:  

    ~/SqueezeMeta/utils/anvio_utils/anvi-filter-sqm.py -c Hadza16/results/anvio/CONTIGS.db -p Hadza16/results/anvio/PROFILE.db -t Hadza16/results/anvio/Hadza16_anvio_contig_taxonomy.txt -q '(GENUS == Ruminococcus)' -o Hadza16/results/anvio/Ruminococcus --enforce-clustering

![Figure6_Ruminococcus.svg](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/Figure6_Ruminococcus.svg)

*Fig. 7: View of splits that are annotated as 'Ruminococcus'.*  

You can make more complex queries with the anvi-filter-sqm.py script. For instance, we select the genes related with 'aromatic' compounds in a particular taxon (*Ruminococcus*):  

    ~/SqueezeMeta/utils/anvio_utils/anvi-filter-sqm.py -c Hadza16/results/anvio/CONTIGS.db -p Hadza16/results/anvio/PROFILE.db -t Hadza16/results/anvio/Hadza16_anvio_contig_taxonomy.txt -q '(GENUS == Ruminococcus AND FUNH CONTAINS aromatic)' -o Hadza16/results/anvio/aromatic_Ruminococcus2

![Figure7_aromaticRumino.svg](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/Figure7_aromaticRumino.svg)

*Fig. 8: View of splits that are annotated as 'Ruminococcus' and 'aromatic'.*  

***
# 4: Open a previous filtered results:    
If you run the filter step and you want to visualize it again, the best way is to use directly the anvi'o command:  

    anvi-interactive -c Hadza16/results/anvio/antibiotic/SqueezeMeta/CONTIGS.db -p Hadza16/results/anvio/antibiotic/SqueezeMeta/PROFILE.db -t Hadza16/results/anvio/antibiotic/Taxonomy.nwk

***
# 5: Explore bins using anvi'o:

Anvi'o is very useful to explore bins. Next, we provide you with some of their commands, but we recommend visiting their tutorials about binning. Eg:   
-http://merenlab.org/tutorials/infant-gut/#manual-identification-of-genomes-in-the-infant-gut-dataset  
-http://merenlab.org/tutorials/infant-gut/#manually-curating-automatic-binning-outputs  
-http://merenlab.org/2017/05/11/anvi-refine-by-veronika/  

First, look whether there are some bins collections loaded:  

    anvi-show-collections-and-bins -p  Hadza16/results/anvio/PROFILE.db

Given that we are working using SQM results, we just have one collection which is named 'DAS'.  

    anvi-interactive -c Hadza16/results/anvio/CONTIGS.db -p Hadza16/results/anvio/PROFILE.db -C DAS

Using this view, you can observe the number of bins, their completitude and redundancy (anvi'o redundancy and their criteria to define a good bin: http://merenlab.org/2016/06/09/assessing-completion-and-contamination-of-MAGs/) and the coverage/relative abundance of each bin in the samples.

![Figure8_DAS.svg](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/Figure8_DAS.svg)

*Fig. 9: View of all the bins of the project.*  

If you want to focusing on an specific bin. Eg: 'maxbin_005_fasta_contigs. You can use the anvi'o command:  

    anvi-refine -c Hadza16/results/anvio/CONTIGS.db -p Hadza16/results/anvio/PROFILE.db -C DAS -b maxbin_005_fasta_contigs

![Figure9_maxbin005.svg](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/Figure9_maxbin005.svg)

*Fig. 10: Refine a specific bin.*  

Interactive views of anvi'o are really powerful and you can customize your plots with the most relevant info. So the best thing you can do is trying it!  

***
# Bonus for anvi-filter.py: Rules queries:  
**QUERY SYNTAX:**

- Please enclose query strings within double brackets.

- Queries are combinations of relational operations in the form of
  <SUBJECT> <OPERATOR> <VALUE> (e.g. "PHYLUM == Bacteroidetes")
  joined by logical operators (AND, OR).

- Parentheses can be used to group operations together.

- The "AND" and "OR" logical operators can't appear together in the same
  expression. Parentheses must be used to separate them into different
  expressions. e.g:
   "GENUS == Escherichia OR GENUS == Prevotella AND FUN CONTAINS iron"
        would not be valid. Parentheses must be used to write either:
   "(GENUS == Escherichia OR GENUS == Prevotella)" AND FUN CONTAINS iron"
        -> splits from either Escherichia or Prevotella which contain
           ORFs related to iron.
   "GENUS == Escherichia OR (GENUS == Prevotella AND FUN CONTAINS iron)"
        -> all splits from Escherichia, and splits of Prevotella which
           contains ORFs related to iron.

- Another example query would be:
  "(PHYLUM == Bacteroidetes
    OR CLASS IN [Alphaproteobacteria, Gammaproteobacteria])
    AND FUN CONTAINS iron AND Sample1 > 1"
    - This would select all the anvi'o splits assigned to either the
      Bacteroidetes phylum or the Alphaproteobacteria or
      Gammaproteobacteria classes, that also contain the substring
      "iron" in the functional annotations of any of their ORFs, and
      whose anvi'o abundance (mean coverage of a split divided by
      overall sample mean coverage) in Sample1 is higher than 1.

- Possible subjects are:
    - FUN: search within all the combined databases used for functional
           annotation.
    - FUNH: search within the KEGG BRITE and COG functional hierarchies
         (e.g. "FUNH CONTAINS Carbohydrate metabolism" will select all
          the splits containing a gene associated with the broad
          "Carbohydrate metabolism" category)
    - SUPERKINGDOM, PHYLUM, CLASS, ORDER, FAMILY, GENUS, SPECIES:
          search within the taxonomic annotation at the requested
          taxonomic rank.
    - <SAMPLE_NAME>: search within the abundances in the
          sample named <SAMPLE_NAME>
        (e.g. if you have two samples named "Sample1" and "Sample2", 
         the query string "Sample1 > 0.5 AND Sample2 > 0.5" would
         return the anvi'o splits with an anvi'o abundance higher than
         0.5 in both samples)

- Posible relational operators are "==", "!=", ">=", "<=", ">", "<",
                      "IN", "NOT IN", "CONTAINS", "DOES NOT CONTAIN"
