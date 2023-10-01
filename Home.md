# Introduction
Welcome to the MOSAD_Os wiki!

MOSAD_Os stands for **Multi-objective Simulated Annealing based on Decomposition software**.

# Usage

For example, the use of the MOSA/D-O algorithm first is necessary to create the object in Main.cpp :

**Main.cpp**
```C++
#include "headers/MOSAD_O.h" //library for MOSA/D-=

int main()
{
 MOSAD_O* algo = new MOSAD_O(); //Instance
}
```
Next, the object must be initialized:

**Main.cpp**
```C++
#include "headers/MOSAD_O.h"

int main()
{
 MOSAD_O* algo = new MOSAD_O();
 Requirements* config = new Requirements("M_Config.txt");
 algo->initialize(config); //configuration of the algorithm
}
```
Calling the execute() function, the algorithm begins the run:

**Main.cpp**
```C++
#include "headers/MOSAD_O.h"

int main()
{
 MOSAD_O* algo = new MOSAD_O();
 Requirements* config = new Requirements("M_Config.txt");
 algo->initialize(config);
 algo->execute(); //To run the algorithm
}
```

To show the results, it is possible to print on the screen and save it in a file:

**Main.cpp**
```C++
#include "headers/MOSAD_O.h"

int main()
{
 MOSAD_O* algo = new MOSAD_O();
 Requirements* config = new Requirements("M_Config.txt");
 algo->initialize(config);
 algo->execute();
 P = algo->getSolutionSet();
 Output::showOnlyObjectives(P); //To print the results on screen
 Output::saveSolutionSet(P,"Population.txt"); //to save the results in a file
}
```
Results on the screen of applying the function `Output::showOnlyObjectives(P)`:
```
1) [ 3.53060763921936e-06 0.000599969645878189 0.499396499746483 ]
2) [ 0.000187641431096533 1.45717945383981e-06 0.49981090138945 ]
3) [ 0.0903543265239319 0.406577613179295 0.00306806029677353 ]
                              .
                              .
                              .
98) [ 0.00018470834190505 0.00016279734216731 0.499652494315928 ]
99) [ 0.00111766415648312 0.00141287610935218 0.497469459734165 ]
100) [ 0.00130392162467159 0.00159776070383249 0.497098317671496 ]
```
## Configuration Files
To run an experiment, it is necessary to supply the configuration files "M_Config.txt" and "M_Problem.txt"

Example: Configuration files to MOSA/D-O for the problem DTLZ1 with three objectives and one decision maker.

Configuration file:

**M_Config_File.txt**
```
//General parameters
#maxEvaluations 100100 
#N 100 //Population

//Simulated annealing parameters
#Ti 1
#Tf 0.0000001
#L 2
#alpha 0.98

//Problem file
#Problem-Instance M_Problem.txt 

//Decomposition parameters
#WeightVectorModel CAModel
#CAModel-NumberOfVectors 100
#CAModel-NumberOfObjectives 5

//Differential evolution parameters
#DEmutation RandOneDEMutation
#RandOneDEMutation-scaleFactor 0.5
#crossover BinomialCrossover
#BinomialCrossover-crossoverRate 0.2

//Preference model
#outranking-model FDEA_Outranking
#NUM-OBJS 05
#DM-ID DM01
#WEIGHTS 
 0.082 0.146 0.161 0.287 0.198 0.354 0.229 0.409 0.048 0.086
#VETOES 
 230.796 239.736 213.855 223.208 195.691 236.871 209.92 216.314 243.196 274.022

#ALPHA 0.66 0.66

#NUM-INITIAL-SOLS 0
```
Problem file:

**M_Problem.txt**
```
#Problem PDTLZ1  //problem DTLZ1
#NUM-OBJS 3      //number of objectives
#NUM-DEC-VARS 7 //number of decision variables
```
# Visualization Options

There are three options to see the results on screen:

- To see decision variables and the objectives
```C++
Output::showVarsAndObjs(SolutionSet population);
```
- To see only decision variables
```C++
Output::showOnlyVariables(SolutionSet population);
```
- To see only objectives
```C++
Output::showOnlyObjectives(SolutionSet population);
```
# Save option
it is possible to save the results with the option:
```C++
Output::saveSolutionSet(SolutionSet population, String path);
```