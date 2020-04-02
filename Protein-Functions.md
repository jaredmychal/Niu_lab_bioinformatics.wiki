# Predicting protein functions using bioinformatic applications

When annotating bacteriophage genomes, there are certain characteristics we want to identify and screen for so that we can better understand the phage we are studying.

## Virulence and AMR Genes

Identifying potential genes in our bacteriophage genome that encode for virulence or antimicrobial resistance factors is an important step in determining if these phages can be used in a phage therapy application. Thankfully there are many fantastic tools available to do this. We use the following two tools, with plans to implement a third.

1. **Abricate** is developed by the creator of prokka and uses a collection of databases that contain known virulence and AMR genes. Once we have predicted the proteins for our organism, we can use abricate to determine if the proteins encoded by our phage match any known virulence or AMR genes in the provided databases. This uses a process very similar to BLAST called Hammer. 