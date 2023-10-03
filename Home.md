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

To show the results (using Output.h), it is possible to print on the screen and save it in a file:

**Main.cpp**
```C++
#include "headers/MOSAD_O.h"
#include "headers/Output.h"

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
1) [ 0 0 0 4.60319471342356e-06 0.499995382943895 ]
2) [ 0 0 0 6.30436070256732e-08 0.500064444510594 ]
3) [ 0 1.32631908015324e-08 0 7.29968705657428e-06 0.499993392574602 ]
                              ⁝
                              ⁝
98) [ 0 0 0 1.03992002550252e-06 0.499998956421252 ]
99) [ 1.3942424563447e-08 1.67467821838733e-08 0 2.35059305535215e-06 0.499997609971436 ]
100) [ 1.69908290736602e-08 0 0 8.7186559157397e-06 0.499991251878293 ]
```
## Configuration Files
To run an experiment, it is necessary to supply the configuration files "M_Config.txt" and "M_Problem.txt"

Example: Configuration files to MOSA/D-O for the problem DTLZ1 with five objectives and one decision maker.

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
#ALPHA 0.6 0.6

#NUM-INITIAL-SOLS 0
```
Problem file:

**M_Problem.txt**
```
#Problem PDTLZ1  //problem DTLZ1
#NUM-OBJS 5      //number of objectives
#NUM-DEC-VARS 9 //number of decision variables
```
# Visualization Options

There are three options in "Output.h" to see the results on screen:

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
It is possible to save the results using "Output.h" with the option:
```C++
Output::saveSolutionSet(SolutionSet population, String path);
```