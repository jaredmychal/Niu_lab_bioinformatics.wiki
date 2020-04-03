![](https://github.com/jaredmychal/Niu_lab_bioinformatics/blob/master/Genome%20Annotation.jpeg)

# Genome Annotation Introduction

Genome annotation is an important step in characterizing an organism based on the predicted function of their protein products.
How it works:

# Gene Prediction

1. The assembled genome is processed by an application that predicts open reading frames. This can be done by a number of different programs. In our phage annotation pipeline, we use a program called [prokka](https://github.com/tseemann/prokka).

Open reading frames are predicted by a program called [prodigal](https://github.com/hyattpd/Prodigal) which is built into prokka. Prodigal scans the entire genome looking for start codons (ATG, GTG, TTG) and then identifies all possible open reading frames (ORFs). Each ORF is then reviewed using a complex assortment of scoring and tests to determine the most likely ORF. 

If you want to learn more, take a look at the [paper published describing prodigal from 2010](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2848648/).
Below is an example of the start of an assembled genome. Afterwards, we see the predicted ORF has been identified by prokka. 

*PLEASE NOTE*  This gene is predicted to be transcribed in the reverse direction, so the bases will not match here.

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

## Coding and Non-coding RNA Prediction

RNA prediction is one of the final steps conducted by prokka. Using a collection of different tools, we can predict **tRNA**, **rRNA**, and **non-coding RNA** based on our assembled genome. To do these predictions, prokka incorporates three different tools: 
tRNA: Aragorn
rRNA: Barrnap or RNAmmer
ncRNA: Infernal

***

# Predicting protein functions using bioinformatic applications

When annotating bacteriophage genomes, there are certain characteristics we want to identify and screen for so that we can better understand the phage we are studying.

## Virulence and AMR Genes

Identifying potential genes in our bacteriophage genome that encode for virulence or antimicrobial resistance factors is an important step in determining if these phages can be used in a phage therapy application. Thankfully there are many fantastic tools available to do this. We use the following two tools, with plans to implement a third.

1. [Abricate](https://github.com/tseemann/abricate) is developed by the creator of prokka and uses a collection of databases that contain known virulence and AMR genes. Once we have predicted the proteins for our organism, we can use abricate to determine if the proteins encoded by our phage match any known virulence or AMR genes in the provided databases. This uses a process very similar to BLAST called Hammer.
Abricate can be used on any file containing protein sequences, including metagenomic data.

2. [NCBI-AMRFinder Plus](https://github.com/ncbi/amr/wiki/AMRFinder-database) is similar to Abricate as it uses a curated database of known AMR genes from NCBI. It also has the options to input your organism so that it can attempt to predict SNP that might have occurred in these AMR genes.

3. [CARD](https://card.mcmaster.ca/) (The Comprehensive Antibiotic Resistance Database) is a third tool that we will look to implement that is developed by a group out of McMaster. It uses the same concept as the previous two tools using a curated database to provide information on AMR genes.


## Signal Peptides and Transmembrane Domains

We want to predict any potential signal peptides or protein regions with transmembrane domains as these can be useful in identifying phage proteins that interact with the bacterial hosts membrane.

1. [SignalP 5.0](http://www.cbs.dtu.dk/services/SignalP/) is used to predict signalling peptides.
Signal peptides can help identify proteins which might be transported to the host cell membrane or other cellular locations. This can also be used to potentially identify peptides used in phage-phage communication or phage-host signalling.

2. Transmembrane domains are predicted by a program called [TMHMM](https://github.com/dansondergaard/tmhmm.py) which predicts the transmembrane domain helices of proteins embedded in the membrane. 


## Transcriptional Regulators

Being able to determine transcriptional regulators helps identify regions of phage genes that are encoded together. It is highly recommended that you review this [brief summary](http://www.bioinfo.org.cn/book/biochemistry/chapt27/bio6.htm) of phage gene regulation as a primer. Additional useful papers include:
* [Transcription regulation mechanisms of bacteriophages: Recent advances and future prospects](http://www.ncbi.nlm.nih.gov/pubmed/25482231)

Predicting transcriptional regulators (promoters and terminators) is an interesting challenge with bacteriophages, especially for promoters.
 
1. Some bacteriophages will utilize sigma70 recognized promoter regions to steal polymerase from the host, and then switch to a phage specific promoter once they have modified the host polymerase. We can use [bTSSfinder](https://www.cbrc.kaust.edu.sa/btssfinder/) to predict sigma70 promoter regions. 
Unfortunately, phage specific promoters are difficult to predict, and this is an on-going project.

2. Phage terminators are much easier to predict. Rho-independent terminators are common and have a characteristic hairpin loop that can easily be predicted by software. We use [TransTermHP](https://www.cbcb.umd.edu/software/transtermhp) for this prediction.


## Functional Annotation

Functional annotation is a useful way to study an organism and how it might function in the environment. This annotation uses established databases of conserved proteins, grouped into families, to predict what function our phage proteins might have. Some of these families of proteins you may have heard of, like KEGG, pfam, or COG. We use two different tools which both provide enrichment of our protein data so that we also can look at how these phage proteins relate to these much larger databases.

1. [InterProScan 5](https://www.ebi.ac.uk/interpro/search/sequence/) "is a database which integrates together predictive information about proteins' function from a number of partner resources, giving an overview of the families that a protein belongs to and the domains and sites it contains."

2. [Eggnog-Mapper](http://eggnog-mapper.embl.de/) "is a tool for functional annotation of large sets of sequences based on fast orthology assignments using precomputed eggNOG v5.0 clusters and phylogenies."


***

# Reviewing your annotation in Geneious

Once the annotation is completed, it is important to review the data in a genome browser like Geneious.
In Geneious, you can view the newly annotated genome to see proteins, transcriptional regulators, tRNA, etc. This also gives you a chance to look for any anomalies. 