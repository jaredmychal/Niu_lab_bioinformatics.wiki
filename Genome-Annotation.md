# Genome Annotation Introduction

Genome annotation is an important step in characterizing an organism based on the predicted function of their protein products.
How it works:
1. The assembled genome is processed by an application that predicts open reading frames. This can be done by a number of different programs. In our phage annotation pipeline, we use a program called [prokka](https://github.com/tseemann/prokka).
Open reading frames are predicted by a program called [prodigal](https://github.com/hyattpd/Prodigal) which is built into prokka. Prodigal scans the entire genome looking for start codons (ATG, GTG, TTG) and then identifies all possible open reading frames (ORFs). Each ORF is then reviewed using a complex assortment of scoring and tests to determine the most likely ORF. If you want to learn more, take a look at the [paper published describing prodigal from 2010](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2848648/).
Below is an example of the start of an assembled genome. Afterwards, we see the predicted ORF has been identified by prokka. *PLEASE NOTE* This gene is predicted to be transcribed in the reverse direction, so the bases will not match here.

> >Escherichia_phage_VB_EcoS_X12K
TTAAAGCATATCAAGAATGCTGTTTACTGCCTCTTTCATTGCATCCTCAGTAGTGGCGACTACTGTCGATGCGGAAGCTGACGAGTTTTCGATATTGATTGAGGCTGGTTTATCGATTCCCAAATCCTTACCGATAAAGGAGGCGTTAATCACACCGTTGGCAGCAAGCTGGAATTTTTGCTCGTTGATTACAGATTCCACGAACTCCATAACCTCACTGTATTCTTCCTCGCGTTTCCATTTAATGATTGCGGCCTCGCTTGCTCCTATGAATAGTCGGTATCCGGTCCAAGTGAAGACGCGCGGCTTATGAACAAGTGACTCGTAAACGCCACCCTGGAAGCTGGCTGATTCTGACGCCTTGATCGCATTATCTTCGGCCCATTCAAAATACTTCACTGACAGATCGAATAATTGCTCAGGAGTCATTGCCCGATTCTTCGCAAGAACAGTGCCAAACTTTTTCTTGTATAGCTCTTTGAAATTACCTCCCTGAACTACAGGGGCGTTCTTAGGTTCACTCAT

> >Escherichia_phage_VB_EcoS_X12K_00001 hypothetical protein
ATGAGTGAACCTAAGAACGCCCCTGTAGTTCAGGGAGGTAATTTCAAAGAGCTATACAAG
AAAAAGTTTGGCACTGTTCTTGCGAAGAATCGGGCAATGACTCCTGAGCAATTATTCGAT
CTGTCAGTGAAGTATTTTGAATGGGCCGAAGATAATGCGATCAAGGCGTCAGAATCAGCC
AGCTTCCAGGGTGGCGTTTACGAGTCACTTGTTCATAAGCCGCGCGTCTTCACTTGGACC
GGATACCGACTATTCATAGGAGCAAGCGAGGCCGCAATCATTAAATGGAAACGCGAGGAA
GAATACAGTGAGGTTATGGAGTTCGTGGAATCTGTAATCAACGAGCAAAAATTCCAGCTT
GCTGCCAACGGTGTGATTAACGCCTCCTTTATCGGTAAGGATTTGGGAATCGATAAACCA
GCCTCAATCAATATCGAAAACTCGTCAGCTTCCGCATCGACAGTAGTCGCCACTACTGAG
GATGCAATGAAAGAGGCAGTAAACAGCATTCTTGATATGCTTTAA


2. Once open reading frames are predicted, protein function prediction is next. Prokka does this by using different databases of representative proteins from major taxonomic groups (Bacteria, Eukaryotes, Viruses). Prokka then uses BLAST to determine the most likely protein based on the best match from the available databases. To improve this function, we have added a local copy of the NCBI Refseq_protein database for all viral proteins.
The hypothetical protein above is shown as translated below. "Hypothetical protein" indicates the function of the most similar protein in the BLAST database has no known function as of yet.

> >Escherichia_phage_VB_EcoS_X12K_00001 hypothetical protein
MSEPKNAPVVQGGNFKELYKKKFGTVLAKNRAMTPEQLFDLSVKYFEWAEDNAIKASESA
SFQGGVYESLVHKPRVFTWTGYRLFIGASEAAIIKWKREEEYSEVMEFVESVINEQKFQL
AANGVINASFIGKDLGIDKPASINIENSSASASTVVATTEDAMKEAVNSILDML

Below is a protein with BLAST database match that has a known function. As you can see the protein name changes to reflect this.

> >Escherichia_phage_VB_EcoS_X12K_00042 SAR-endolysin
MSLKNNVIGASIGAALTLTPTLLERIEGIEYEVYYDIAGVPTVCSGITGPDVIPGKKYTK
RECDALLIKHIGVAQRYVDKKVKVEIPVTMRASLYSFTFNVGTSAFGSSTMLKLINQGKH
KEACNQLWRWVYYYNPKTKKREVSRGIKNRRAEEYAYCVKEL

3. Now that ORFs (or genes) have been predicted, and the protein they encode has also been predicted based on a conserved set of representative proteins, we can start to do more predictions based on this information. Perhaps we want to know if any of the proteins might be or contain a signal peptide region, or we would like to know if any of the proteins are expected to be toxins.
We can do this using a variety of tools. 

### In the next page I will outline what tools we use in our phage annotation and why.
[Protein Functions](https://github.com/jaredmychal/Niu_lab_bioinformatics/wiki/Protein-Functions)