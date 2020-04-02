# Getting Started

1. [Install miniconda](https://docs.conda.io/en/latest/miniconda.html) on your workstation. Miniconda is a program that allows you to set up modular environments that can be quickly changed, added, or removed without directly changing your workstation configuration.
Follow the directions to get miniconda installed and working.

## Create an environment with conda

We will now create the environment in which the majority of programs we need for genome annotation will be added.
Once you have installed conda, do the following:

1. Open a terminal or command line prompt and type the following command:
> conda create -n annotation prokka abricate ncbi-amrfinderplus infernal transtermhp