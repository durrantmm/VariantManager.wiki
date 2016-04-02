# Rare variant analysis of 25 candidate genes associated with attention-deficit hyperactivity disorder 
Matthew Durrant, Rahul K. Das, Anita Thapar, and Bonnie Rothberg

## Introduction
Attention-deficit/hyperactivity disorder (ADHD) is a common childhood disorder that is known to be highly heritable (1, Faraone 2005; 2, Stergiakouli 2010). Both common and rare genetic variants have been shown to play a role in the development of ADHD (3, Stergiakouli 2012), but very few SNPs have been shown to be significantly associated with the disorder. This suggests that ADHD should be understood in terms of genetic load as a highly polygenic disorder that is associated with multiple genetic risk factors (4, Hamshere 2013; 5, Martin 2015). The fact that little of the heritability of ADHD can so far be attributed to common variants suggests that other factors such as rare variants are likely contributing role in overall heritability of ADHD. The rare variants that have so far been implicated in the development of ADHD are typically large copy number variants (CNVs) spanning thousands of base pairs.

Analyzing candidate genes for rare variants associated with disease has been successfully performed previously in investigations of LDL cholesterol levels and the gene PCSK9 (6, Cohen 2005; 7, Cohen 2006). In this study, we analyze 25 candidate genes to identify missense mutations associated with this ADHD.
The Introduction should be succinct, with no subheadings, and should present the background information necessary to provide a biological context for the results.

## Materials and Methods
The weighted statistic rank sum test (Madsen and Browning, 2009) was used to identify genes with significant deviations in rare, non-synonymous variant distributions between cases and controls. This test was performed using the VariantTools (v2.6.1) next-generation sequencing analysis toolkit and software application. Annotations were performed by the ANNOVAR annotate_variation.pl script (Version Date: 2014-07-14 03:13:01) using the hg19 reference genome. Results are shown in Table 1. Variants with greater than 10% missingness were removed from analyses.

The weighted statistic rank sum test was first introduced in 2009 by Madsen and Browning (http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2633048/). P-values that meet a significance threshold of P= 0.05 / 26 genes = 0.0019 (As used by Madsen and Browning in their method paper) are highlighted in bold. The same test was employed using the Polyphen2 HDIV, Polyphen2 HVAR, and inverse SIFT scores as the weights rather than the rareness of a variant.
Final Quality Control Steps

Unique variants produced by our quality control pipeline were further filtered to produce our final variants that fell into our three observable classes: silent (S), missense (M), and disruptive (D). If more than 10% of genotypes were missing in either the cases or the controls, the variants were discarded. Only rare variants with an overall minor allele frequency of less than 1% were considered. This resulted in 661 total variants. 228 were discarded as UTR3, UTR5, upstream, ncRNA exonic, ncRNA exonic, non-frameshift deletions, non-frameshift insertions, and non-splice site intronic variants. 189 silent mutations, 234 missense mutations, and 10 disruptive mutations remained after all filtering.

## Preliminary Results