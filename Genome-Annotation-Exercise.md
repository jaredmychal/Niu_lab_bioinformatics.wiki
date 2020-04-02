# Getting Started

1. [Install miniconda](https://docs.conda.io/en/latest/miniconda.html) on your workstation. Miniconda is a program that allows you to set up modular environments that can be quickly changed, added, or removed without directly changing your workstation configuration.
Follow the directions to get miniconda installed and working.

## Create an environment with conda

We will now create the environment in which the majority of programs we need for genome annotation will be added.
Once you have installed conda, do the following:

1. Open a terminal or command line prompt and type the following command:
> conda create -n annotation prokka abricate ncbi-amrfinderplus infernal transtermhp

Now lets review what the command above is doing. "conda create -n annotation" is telling miniconda (which we just installed) to create a new environment called 'annotation'. Then we are saying we want our annotation environment to include the programs listed (prokka abricate ncbi-amrfinderplus infernal transtermhp). Programs can be added or removed at any time, but this lets us get started with some useful programs.

2. Activate your conda environment with the following command:
> conda activate annotation

You should now be in your conda environment! This won't seem very different than how things looked before, but this is essentially a "virtual" environment that will exist separate from your operating system in a sense.

3. Get a copy of an assembled genome. You can use this one to try out.