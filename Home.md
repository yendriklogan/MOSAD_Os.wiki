# Introduction
Welcome to the MOSAD_Os wiki!

MOSAD_Os stand for Multi-objective Simulated Annealing based on Decomposition software.

# Usage

For example, the use of the MOSA/D-O algorithm first is necessary to create the object:
```C++
#include "headers/MOSAD_O.h"

int main()
{
 MOSAD_O* algo1 = new MOSAD_O();
}
```
Next, the object must be initialized:
```C++
#include "headers/MOSAD_O.h"

int main()
{
 MOSAD_O* algo1 = new MOSAD_O();
 Requirements* config = new Requirements("M_Config.txt");
 algo->initialize(config);
}
```
Calling the execute() function the algorithm begins the run:
```C++
#include "headers/MOSAD_O.h"

int main()
{
 MOSAD_O* algo1 = new MOSAD_O();
 Requirements* config = new Requirements("M_Config.txt");
 algo->initialize(config);
 algo->execute();
}
```
To run an experiment, it is necesary to supply the configuration file M_config.txt:

* M_Problem.txt
* M_Config.txt

#### ------------------------------- M_Problem.txt -------------------------------

#Problem PDTLZ1

#NUM-OBJS 3

#NUM-DEC-VARS 7

#### ------------------------------------------------------------------------------

#### ------------------------------- M_Config_File -------------------------------
#maxEvaluations 100100

#N 100

#Ti 1

#Tf 0.0000001

#L 2

#alpha 0.98

#Problem-Instance M_Problem.txt //Problem file

#WeightVectorModel CAModel

#CAModel-NumberOfVectors 100

#CAModel-NumberOfObjectives 3

#DEmutation RandOneDEMutation

#RandOneDEMutation-scaleFactor 0.5

#crossover BinomialCrossover

#BinomialCrossover-crossoverRate 0.2

#outranking-model FDEA_Outranking

#NUM-OBJS 3

#DM-ID 1

#WEIGHTS

0.244	0.420	0.247	0.425	0.244	0.420

#VETOES

325.516	363.406	327.572	338.428	328.825	374.018

#ALPHA

0.510 0.750

#NUM-INITIAL-SOLS 0
#### ----------------------------------------------------------------------