# Rare variant analysis of 25 candidate genes associated with attention-deficit hyperactivity disorder 
Matthew Durrant, Rahul K. Das, Anita Thapar, and Bonnie Rothberg
 
Introduction
Attention-deficit/hyperactivity disorder (ADHD) is a common childhood disorder that is known to be highly heritable (1, Faraone 2005; 2, Stergiakouli 2010). Both common and rare genetic variants have been shown to play a role in the development of ADHD (3, Stergiakouli 2012), but very few SNPs have been shown to be significantly associated with the disorder. This suggests that ADHD should be understood in terms of genetic load as a highly polygenic disorder that is associated with multiple genetic risk factors (4, Hamshere 2013; 5, Martin 2015). The fact that little of the heritability of ADHD can so far be attributed to common variants suggests that other factors such as rare variants are likely contributing role in overall heritability of ADHD. The rare variants that have so far been implicated in the development of ADHD are typically large copy number variants (CNVs) spanning thousands of base pairs.

Analyzing candidate genes for rare variants associated with disease has been successfully performed previously in investigations of LDL cholesterol levels and the gene PCSK9 (6, Cohen 2005; 7, Cohen 2006). In this study, we analyze 25 candidate genes to identify missense mutations associated with this ADHD.
The Introduction should be succinct, with no subheadings, and should present the background information necessary to provide a biological context for the results.

Materials and Methods
	The weighted statistic rank sum test (Madsen and Browning, 2009) was used to identify genes with significant deviations in rare, non-synonymous variant distributions between cases and controls. This test was performed using the VariantTools (v2.6.1) next-generation sequencing analysis toolkit and software application. Annotations were performed by the ANNOVAR annotate_variation.pl script (Version Date: 2014-07-14 03:13:01) using the hg19 reference genome. Results are shown in Table 1. Variants with greater than 10% missingness were removed from analyses.
	The weighted statistic rank sum test was first introduced in 2009 by Madsen and Browning (http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2633048/). P-values that meet a significance threshold of P= 0.05 / 26 genes = 0.0019 (As used by Madsen and Browning in their method paper) are highlighted in bold. The same test was employed using the Polyphen2 HDIV, Polyphen2 HVAR, and inverse SIFT scores as the weights rather than the rareness of a variant.
Final Quality Control Steps
	Unique variants produced by our quality control pipeline were further filtered to produce our final variants that fell into our three observable classes: silent (S), missense (M), and disruptive (D). If more than 10% of genotypes were missing in either the cases or the controls, the variants were discarded. Only rare variants with an overall minor allele frequency of less than 1% were considered. This resulted in 661 total variants. 228 were discarded as UTR3, UTR5, upstream, ncRNA exonic, ncRNA exonic, non-frameshift deletions, non-frameshift insertions, and non-splice site intronic variants. 189 silent mutations, 234 missense mutations, and 10 disruptive mutations remained after all filtering.

The Material and Methods section needs to include sufficient detail so that readers can understand how the experiments were performed and so that all procedures can be repeated in conjunction with cited references. This section should also include a description of any statistical methods employed in the study.
Results
The Results section may be divided with subheadings.
Discussion
The Discussion should explain the significance of the results and place them into a broader context. It should not be redundant with the Results section. This section may contain subheadings.
Appendices
Detailed results of statistical analyses may be presented as an Appendix. Appendices may contain subheadings.
Description of Supplemental Data 
This section should be titled “Supplemental Data” and should briefly list what types of data are included in the Supplemental Data. For example, “Supplemental Data include four figures and two tables.” All Supplemental Data (aside from very large tables of data or Excel files) should be compiled into a PDF and uploaded as a single file.
Acknowledgements
The Acknowledgments section may acknowledge contributions from nonauthors and list funding sources, and it should include a statement of any conflicts of interest (although it is not necessary to declare no conflicts of interest). Alternatively, conflicts of interest may be provided in a separate Conflicts of Interest section, which will appear above the Acknowledgments. This section should be proofread carefully, as amendments or corrections are unlikely to be considered for publication as Corrections.
Accession Numbers
Please provide accession numbers for any new data (SNPs, gene sequences, protein sequences, CNVs, microarray data, or structures), which must be deposited in the appropriate genome- or locus-specific database (see Distribution of Materials and Data above for required databases), in a separate section entitled “Accession Numbers,” following the Web Resources section (or the Acknowledgments section if no online resources or appendices have been used), directly above the reference list. Please use the following format to list accession numbers: “The accession number(s) for the _______ sequence(s) reported in this paper is/are [database]: [accession number].”
References
1.	Faraone SV, Perlis RH, Doyle AE, Smoller JW, Goralnick JJ, Holm- gren MA, Sklar P: Molecular genetics of attention-deficit/hyper- activity disorder. Biol Psychiatry 2005; 57:1313–1323
2.	Stergiakouli E, Thapar A: Fitting the pieces together: current research on the genetic basis of attention-deficit/hyperactiv- ity disorder (ADHD). Neuropsychiatr Dis Treat 2010; 6:551–560
3.	Stergiakouli E, Hamshere M, Holmans P, Langley K, Zaharieva I, Hawi Z, et al. (2012): Investigating the contribution of common genetic variants to the risk and pathogenesis of ADHD. Am J Psychiatry 169: 186–194.  
4.	Hamshere ML1, Langley K, Martin J, Agha SS, Stergiakouli E, Anney RJ, Buitelaar J, Faraone SV, Lesch KP, Neale BM, Franke B, Sonuga-Barke E, Asherson P, Merwood A, Kuntsi J, Medland SE, Ripke S, Steinhausen HC, Freitag C, Reif A, Renner TJ, Romanos M, Romanos J, Warnke A, Meyer J, Palmason H, Vasquez AA, Lambregts-Rommelse N, Roeyers H, Biederman J, Doyle AE, Hakonarson H, Rothenberger A, Banaschewski T, Oades RD, McGough JJ, Kent L, Williams N, Owen MJ, Holmans P, O'Donovan MC, Thapar A. Am J Psychiatry. 2013 Aug;170(8):909-16. doi: 10.1176/appi.ajp.2013.12081129. High loading of polygenic risk for ADHD in children with comorbid aggression. 
5.	Martin J, Hamshere ML, Stergiakouli E, O'Donovan MC, Thapar A. Biol Psychiatry. 2014 Oct 15;76(8):664-71. doi: 10.1016/j.biopsych.2014.02.013. Epub 2014 Feb 25. Genetic risk for attention-deficit/hyperactivity disorder contributes to neurodevelopmental traits in the general population. 
6.	Cohen J, et al. (2005) Low LDL cholesterol in individuals of African descent resulting from frequent nonsense mutations in PCSK9. Nat Genet 37(2):161–165.
7.	Cohen JC, Boerwinkle E, Mosley TH, Jr., Hobbs HH (2006) Sequence variations in PCSK9, low LDL, and protection against coronary heart disease. N Engl J Med 354(12):1264–1272.
References should include only articles that are published. In the references list, "et al." should be used only after 10 authors. Please use the following styles for references:
Article in a periodical
1. Leach, N.T., Sun, Y.,Michaud, S., Zheng, Y., Ligon, K.L., Ligon, A.H., Sander, T., Korf, B.R., Lu, W., Harris, D.J., et al. (2007). Disruption of diacylglycerol kinase delta (DGKD) associated with seizures in humans and mice. Am. J. Hum. Genet. 80, 792–799.
Article in a book
2. King, S.M. (2003). Dynein motors: Structure, mechanochemistry and regulation. In Molecular Motors, M. Schliwa, ed. (Weinheim: Wiley-VCH Verlag GmbH), pp. 45–78.
Entire book
3. Cowan, W.M., Jessell, T.M., and Zipursky, S.L. (1997). Molecular and Cellular Approaches to Neural Development (New York: Oxford University Press).
Online reference
4. Rothwarf, D.M., and Karin, M. (1999). The NF-kB pathway: a paradigm in information transfer from membrane to nucleus. Science’s STKE, http://www.stke.org/cgi/content/full/OC_sigtrans;1999/5/rel
Computer program
5. Hubbard, S.J. and Thornton, J.M. (1993). NACCESS computer program (London, Department of Biochemistry and Molecular Biology, University College London).
▪ Software may also be cited in text; for an in-text citation, include the name of the manufacturer in parentheses.
Dissertation/Thesis
6. Smith, J.P. (1985). DNA sequences. PhD thesis (Cambridge: Massachusetts Institute of Technology).
The current AJHG reference format for Endnote users can be downloaded from http://www.endnote.com/support/enstyles.asp
The current AJHG reference format for RefMan users can be downloaded from http://www.refman.com/support/rmstyles.asp
In-Text Citations
Unpublished data, abstracts, and personal communications may be cited within the text only. Submitted articles that have not yet been accepted should be cited as data not shown, unpublished data, or a personal communication.
▪ Unpublished data may refer only to work from an author of the manuscript being submitted.
▪ A personal communication should be documented by a letter of permission (this may be in the form of an e-mail communication, letter, or other appropriate form of permission).
Please use the following style for such citations:
Figure Titles and Legends
Table Titles and Legends
Include tables in the submitted manuscript after the figure titles and legends. Tables should not be saved as figures, i.e., as .jpg or .tif files. All tables intended for print should be incorporated into the end of the manuscript Word file. Tables should not be uploaded individually. 
When creating a table, please use the Microsoft Word table function, and please do not place an Excel table into a Word document. Tables not created with the Microsoft Word table function will be sent back for revision. Do not submit a table in PDF format.
Word tables should not be tab or space delineated and should not include color. 
Do not use paragraph returns to separate data within a cell.
Tables should include a title, and footnotes and/or legends should be concise. 
Table titles may not contain parenthetical information, reference citations, or footnote citations.
Use superscripted lowercase letters (beginning with “a”) for footnotes in tables. Do not use numbers or symbols.
Tables must be numbered as Table 1, Table 2, Table 3, etc., rather than as Table 1a, Table 1b, Table 1c, etc.
If italic font is used within a table to indicate some feature of the data, an explanation of its meaning must be given in the table legend. Bold text may not be used in tables.
If a referenced paper or study is mentioned within a table, it must be included in the References list and must be followed by its appropriate citation number (e.g., “Author et al.1”) within the table.
All abbreviations within a table must be defined in the table legend or footnotes.
 
 
 
  
