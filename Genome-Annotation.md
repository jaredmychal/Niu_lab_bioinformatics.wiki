# Genome Annotation Introduction

Genome annotation is an important step in characterizing an organism based on the predicted function of their protein products.
How it works:
1. The assembled genome is processed by an application that predicts open reading frames. This can be done by a number of different programs. In our phage annotation pipeline, we use a program called [prokka](https://github.com/tseemann/prokka).
Open reading frames are predicted by a program called [prodigal](https://github.com/hyattpd/Prodigal) which is built into prokka. Prodigal scans the entire genome looking for start codons (ATG, GTG, TTG) and then identifies all possible open reading frames (ORFs). Each ORF is then reviewed using a complex assortment of scoring and tests to determine the most likely ORF. If you want to learn more, take a look at the [paper published describing prodigal from 2010](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2848648/).

> >Escherichia_phage_VB_EcoS_X12K
TTAAAGCATATCAAGAATGCTGTTTACTGCCTCTTTCATTGCATCCTCAGTAGTGGCGAC
TACTGTCGATGCGGAAGCTGACGAGTTTTCGATATTGATTGAGGCTGGTTTATCGATTCC
CAAATCCTTACCGATAAAGGAGGCGTTAATCACACCGTTGGCAGCAAGCTGGAATTTTTG
CTCGTTGATTACAGATTCCACGAACTCCATAACCTCACTGTATTCTTCCTCGCGTTTCCA
TTTAATGATTGCGGCCTCGCTTGCTCCTATGAATAGTCGGTATCCGGTCCAAGTGAAGAC

2. Once open reading frames are predicted, protein function prediction is next. Prokka does this by using different databases of representative proteins from major taxonomic groups (Bacteria, Eukaryotes, Viruses). Prokka then uses BLAST to determine the most likely protein based on the best match from the available databases. To improve this function, we have added a local copy of the NCBI Refseq_protein database for all viral proteins.
3.