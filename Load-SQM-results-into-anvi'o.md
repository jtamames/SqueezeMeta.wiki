You have run SqueezeMeta and now you want to explore easily your data. In this tutorial we explain the integration with the anvi'o analysis pipeline.  

![](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/SQManvio_schema.png)

*Schema to understand the integration of SQM in anvi'o. By Puente-Sánchez, F.*  

Anvi'o is an analysis and visualization platform for ‘omics data (http://merenlab.org/software/anvio/). Citation: Eren, A. M., Esen, Ö. C., Quince, C., Vineis, J. H., Morrison, H. G., Sogin, M. L., & Delmont, T. O. **(2015)**. Anvi'o: an advanced analysis and visualization platform for 'omics data. *PeerJ, 3*, e1319. doi:10.7717/peerj.1319

Now, we offer a set of instructions to visualize your results with anvi'o. However, we encourage you to check its webpage to learn more about its utilities.

We have used 16 samples from Hadza hunter-gatherer and italians gut microbiomes (Schnorr, S. L., Candela, M., Rampelli, S., Centanni, M., Consolandi, C., Basaglia, G., ... & Fiori, J. (**2014**). Gut microbiome of the Hadza hunter-gatherers. *Nature communications, 5*, 3654). 

**Note: You should change the path of the scripts and folders, depending on your own directory structure**

***
# 1: Make the summary tables:
First of all, you must condense the results of SQM into different tables with a specific format. This is done by the script *sqm2anvio.pl* which requires the directory of the SQM project and an output directory:
  
    ~/SqueezeMeta/utils/sqm2anvio.pl Hadza Hadza/results/sqm2anvio

***
# 2: Activate anvi'o environment:
This step will depend on how and where you have installed anvi'o:   

    source ~/opt/miniconda3/bin/activate  
    conda activate anvio5
  
***
# 3: Load SQM results into anvi'o:
Now it is time to convert your SQM results (the output of step 1) into anvi'o formatted databases.  

    ~/SqueezeMeta/utils/anvi-load-sqm.py -p Hadza/results/sqm2anvio/ -o Hadza/results/anvio --num-threads 6

***
# 4: Filter SQM results to visualize them:
If your metagenome is huge and you have lots of contigs, it would not be very useful to visualize all the data at the same time. For this reason, we provide a script to filter your contigs depending on the taxonomy, the functions or the coverage. The rules to write these queries are explained at the end of this tutorial as well as within the script.  

In this example, we have selected those contigs that contain genes annotated with the word 'antibiotic'.  

    ~/SqueezeMeta/utils/anvi-filter-sqm.py -c CONTIGS.db -p PROFILE.db -t Hadza_anvio_contig_taxonomy.txt -o antibiotic -q '(FUNH CONTAINS antibiotic)'

Even it is possible to inspect each contig to see its genes and run a BLAST with their sequences.  

![](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/antibiotic_view.png)  

If you wish it, you can export the figure into svg format to modify it later.  

![](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/antibiotic.png)  

***
# 5: Other examples
## Exploring other functions  

In this case, we are interested in visualizing those genes related with 'aromatic' pathways:    

    ~/SqueezeMeta/utils/anvi-filter-sqm.py -c CONTIGS.db -p PROFILE.db -t Hadza_anvio_contig_taxonomy.txt -q FUNH CONTAINS 'aromatic' -o aromatic

![](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/aromatic_view.png)
  
If we use the interactive interface and we search for some functions such as 'salicylate hydroxylase', we can see that it is only in contigs which are present in Hadza microbiomes.  

![](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/aromatic_highlight_salicylateHydroxylase.png)

## Making more complex queries:  
It is possible to make more complex queries with the *anvi-filter-sqm.py* script. For instance, now we select the genes related with 'aromatic' compounds in a particular taxon (*Ruminococcus*):  
  
    ~/SqueezeMeta/utils/anvi-filter-sqm.py -c CONTIGS.db -p PROFILE.db -t Hadza_anvio_contig_taxonomy.txt -q '(GENUS == Ruminococcus AND FUNH CONTAINS aromatic)' -o aromatic_Ruminococcus2

![](https://github.com/jtamames/SqueezeMeta/blob/images/anvio_figures/aromatic-rumino.png)

***
# 6: Open a previous filtered results: 
If you run the filter step and you want to visualize it again, the best way is to use directly the anvi'o command:  

    anvi-interactive -c antibiotic/SqueezeMeta/CONTIGS.db -p antibiotic/SqueezeMeta/PROFILE.db -t antibiotic/Taxonomy.nwk
  
**Note: Now we recall the rules to make queries with *anvi-filter-sqm.py*:**  
# *Rules queries:*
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
