# Introduction

This code runs a simulation of cortical spreading depression. The model we use is a 2D electrodiffusion model. We simulate 4 main variables: ionic concentrations, voltages, cellular volume fractions, and gating variables. The model breaks up different cell types into "compartments" and models them differently using physiological parameters as well as ion channels. By default we have 3 compartments: neuronal, glial, and extracellular. We also model different ions separately. Currently we model: Sodium, Potassium, and Chloride ions. It is possible to add more with somewhat ease. But that would require an understanding of how the biology is implemented in the code.

All of the numerical analysis heavy-lifting is done using Petsc. So you must have an installation of it to run any variation of this code.

# Installation
Should be simple.
1. Clone/download this repo.
2. Install Petsc.
3. Modify the Makefile. Changing the Petsc_dir path at the top will do.
4. Run "make csd" or "make debug" to build the "csd" executable. 
5. ./csd and it's good to go. The run can be modified with any Petsc options menu things and will be taken into account. 

