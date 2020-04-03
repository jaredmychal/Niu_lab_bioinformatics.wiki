# Getting Started

[Install miniconda](https://docs.conda.io/en/latest/miniconda.html) on your workstation. Miniconda is a program that allows you to set up modular environments that can be quickly changed, added, or removed without directly changing your workstation configuration. \
Follow the directions to get miniconda installed and working.

## Create an environment with conda

We will now create the environment in which the majority of programs we need for genome annotation will be added.
Once you have installed conda, do the following:

1. Open a terminal or command line prompt and type the following command:
> conda create -n annotation prokka abricate

Now lets review what the command above is doing. "conda create -n annotation" is telling miniconda (which we just installed) to create a new environment called 'annotation'. Then we are saying we want our annotation environment to include the programs listed (prokka abricate ncbi-amrfinderplus infernal transtermhp). Programs can be added or removed at any time, but this lets us get started with some useful programs.


2. Activate your conda environment with the following command:
> conda activate annotation \
conda config --add channels defaults \
conda config --add channels bioconda \
conda config --add channels conda-forge 

You should now be in your conda environment! This won't seem very different than how things looked before, but this is essentially a "virtual" environment that will exist separate from your operating system in a sense.

## Annotate a genome with Prokka

1. Get a copy of an assembled genome. You can use this one to try out. [X12K](https://raw.githubusercontent.com/jaredmychal/Niu_lab_bioinformatics/master/Escherichia_phage_VB_EcoS_X12K.fasta)

Make sure you save this file to your machine as a fasta file, like 'X12K.fasta'.

\
2. Use prokka to predict the ORFs, tRNA, ncRNA, and signal peptides for X12K using the following command:
> prokka --kingdom Viruses --gcode 11 --prefix X12K --locustag X12K --addgene --addmrna --rfam --force --outdir annotation_results X12K.fasta 

This should run and output a collection of files under X12K_results. 
To see what each command above is doing, type the following:
> prokka --help

Now we should look at the files produced by prokka. Specifically we want to look at the file that ends with the extension .gbk. This is a GenBank file and contains the genome, the predicted ORFs, the translated proteins, and any additional information from prokka. This file format is the same as what you might download from NCBI when you are interested in a specific organism's genome.


***

# Identify any virulence or AMR genes/proteins present in our organism

We can continue to use the command line to search our organism to see if there are potential virulence or AMR systems present. 
Prokka has predicted proteins for us and provided them in FASTA format under the file "X12K.faa". We can also provide a file to abricate and ncbi-amrfinderplus to have them scan different databases of proteins. For Abricate we will use the GenBank file we looked at previously. This is because Abricate uses DNA sequences not AA sequences for identifying virulence and AMR factors.

### Abricate

Let's start with abricate. We are going to have it scan 4 different databases, and then combine all the results into one summary table.
First we need to tell it to build our databases to be scanned.
> abricate --setupdb


Now we can have it scan the select databases of interest:

> abricate -db ncbi annotation_results/X12K.gbf > annotation_results/X12K_ncbiamr.tbl \
abricate -db resfinder annotation_results/X12K.gbf > annotation_results/X12K_resfinder.tbl \
abricate -db argannot annotation_results/X12K.gbf > annotation_results/X12K_argannot.tbl \
abricate -db vfdb annotation_results/X12K.gbf > annotation_results/X12K_vfdb.tbl \
abricate --summary annotation_results/X12K_ncbiamr.tbl annotation_results/X12K_resfinder.tbl annotation_results/X12K_argannot.tbl annotation_results/X12K_vfdb.tbl > annotation_results/X12K_abricate_summary.tbl


### NCBI AMR-Finder

> conda install -y -c bioconda ncbi-amrfinderplus

