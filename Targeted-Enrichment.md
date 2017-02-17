# MPprimer for Targeted Enrichment followed by NGS

Multiplex PCR primer design is not an easy task. Primers in the tube should be compatible: 1) no non-specific amplicons; 2) no dimers; 3) no hairpins. Besides the quality of primers, the easy-of-use and running time also are key for the program design.

For example, for a 1000 SNPs test project, we need to design 1000 primer pairs in *ONE* tube. That's 2000 primers in total. We need to calculate:

1. >= 2000 hairpin analysis;
2. >= C(2000, 2) = 1,999,000 dimer analysis;
3. >= C(2000, 2) = 1,999,000 genome-wide specificity analysis.

If the candidate primer is not compatible with the primers exists in the tube, we need to redesign and check again. So the number of above are the minimum count. 

## Good news

The new program is available for test. I designed 1063 primer pairs in ONE tube and spend <= 3 days (56 hours). Only one primer pair need to redesign (dosen't work), all other 1062 primer pairs work efficiently and with good uniformity.

The features of the new software:

1. implement the new MFEprimer-3.0 for genome-wide specificity evaluation;
2. new algorithm for dimers and hairpins, they are fast and reliable;
3. SNP avoiding at the 3'end of primer;
4. written by Go-lang, which is fast as C-lang and parallel in nature.

## Send me your target region

If you have primer design request for target enrichment, just send me your target region in *BED format" (genome coordination with genome version, eg., hg19).

## My Email Address

quwubin@gmail.com