<h3>Source</h3>
Evans J., Hardin J., Stoebel D. Selecting between-sample RNA-Seq normalization methods from the perspective of their assumptions. 2017. doi: [10.1093/bib/bbx008]

<h3>Notes</h3>
*Normalization: raw data adjusted to account for factors that prevent direct comparison of expression measures, rely on assumptions
*Normalization is needed to account for factors (length, G-C content, sequencing depth) that affect the number of reads mapped to a gene
*Focus on between-sample normalization (sequencing depth), which targets technical and not biological effects
*This paper views expression and DE in terms of absolute quantities of mRNA/cell. Others might use mRNA/transcription.

'''Normalization by library size'''
*Assumes same mRNA/cell across all samples
*Normalized counts reflect proportion of total mRNA/cell taken up by each gene.

'''Normalization by distribution/testing'''
*Assumes technical effects are the same for DE and non-DE
*Assumes balanced expression (same number of up and down-regulated genes)
*Quantile normalization, forces the distribution of the normalized data to be the same by replacing each quantile with the average or that quantile across all samples
*DESeq: finds ratio of each count to the geometric mean of all read counts for that gene across all samples. Median of ratios used to sample
*TMM approach: choose a sample as reference sample, calculate fold changes and absolute expression levels relative to that sample, then trimmed 2 times
*want to normalize to equilibrate non-DE genes

'''Normalize by controls'''
*Assumes: existence of controls, controls behave like non-control genes
*Housekeeping genes (HG) are determined to be non-DE gene, need a set of HG genes
