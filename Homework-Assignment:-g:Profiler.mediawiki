==g:Profiler==

'''Objective:'''

To learn how to use g:Profiler for enrichment analysis on a list of genes.

'''Estimated Duration: 1 hour'''
'''Actual Duration: 1.5 hours'''

===Procedure===

*Navigate to the g:Profiler webpage at: https://biit.cs.ut.ee/gprofiler/gost
*Choose the sources and type of analysis you wish to do. In our case data sources of Reactome, GO: Biological Processes, Wiki Pathways and analysis done using Benjamini hochberg
*Run and analyze

===Results===
1. What is the top term returned in each data source?

::In GO: Biological Processes it is immune response, in reactome it is immune system,  in wiki pathways it is allograft rejection.

2. How many genes are in each of the above genesets returned?

::There are 2326 genes in immune response, 2116 genes in immune system, & 89 genes in allograft rejection.

3. How many genes from our query are found in the above genesets?

::283 genes in immune response, 222 genes in immune system, & 33 genes in allograft rejection.

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

::It heavily changed the results for GO: Biological Process and reactome, their top hits are now cellular response to interferon-gamma and Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell respectively.

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

::I believe it represents the immunoreactive expression subtype as the top hits generally relate to immune response and system.

6. The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

::TEFC is only found annotated in the GO:Biological Processes Source. It is associated with: Response to Stimulus, Response to Stress, & Cellular Response to Stimulus.




[[Category:BCH420-2021_Journal]]

