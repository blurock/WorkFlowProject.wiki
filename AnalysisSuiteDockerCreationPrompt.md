** Goal

AnalysisDevelop, AnalysisStable and REACTION is a suite of software (which we will call AnalysisSuite from now on), mainly written in C++.

The first goal is to make an implementation plan for the AnalysisSuite and its relationship with WorkflowProject.


The suite itself is a machine learning package and data manipulation package. 
The results of the REACT system (in REACTCLOUD and REACTInterface) are used in as input to this suite to further analyse and produce final chemical mechanisms for simulation. 

This study is an initial analysis of the AnalysisDevelop, AnalysisStable and REACTION to decide what is the best way to proceed in relation to the current WorkFlowProject. 

AnalysisDevelop: https://github.com/blurock/AnalysisDevelop.git
REACTION: https://github.com/blurock/REACTION.git
AnalysisStable: https://github.com/blurock/AnalysisStable.git
AnalysisBinaries: https://github.com/blurock/AnalysisBinaries.git

The AnalysisSuite, as was the original REACT system, is written as an terminal command line program and uses input text files  and produces output text files. All files are found in the directory relative to the program is executed. This means the same set of transformations as was done with the REACT system will have to be done with the AnalysisSuite.

The executable is run at the command level with a (set of) commands. At the end the current system state is saved. This is then used in subsequent runs. This state, for example, would be stored in Firebase. 

*** Fundametal Design Questions:

1. Should the AnalysisDevelop, REACTION, and AnalysisStable and their related AnalysisBinaries be moved into WorkFlowProject?
2. Should the AnalysisSuite be have its own Docker container, or should it be compiled and installed on the host system where WorkFlowProject is running?
3. How much overlap is there with the REACTCLOUD/orchestrator methods. Many of the methods used with REACT would be valid for the AnalysisSuite
4. AnalysisSuite is designed to be very flexible, this means that one of the first set of commands to be given is to set up the necessary Goals and Algorithms. This system state should be stored, for example, in Firebase, so that subsequent runs can start from the current system state.. 

*** The make up of the AnalysisSuite

The git projects AnalysisDevelop and REACTION have the same structure. They both consist of a set of interdependent modules. These modules are directories under the AnalysisDevelop and REACTION project directories. 

The AnalysisSuite consists of a set of modules and each module has its own library. A module can be dependent on other modules, in which case the include file and the library file of the needed modules are used. 

The Makefiles in AnalysisDevelop/Makefile and REACTION/Makefile shows how all the modules are compiled. 

AnalysisStable has the same structure as a module. It contains all the 'stable' versions of the modules. The compilation is set up so that when a module is compiled, it uses the files in that modules directory structure. However, the include files and libraries of the dependent modules come from the AnalysisStable directory. So when a module is finihed debugged, its include files and libraries are copied over to AnalysisStable and used for the compilation. 

*** AnalysisBinaries

The AnalysisBinaries project has the scripts used to perform various tasks on the AnalysisSuite.

For example:
CompileC++ is used as the compile command (instead of g++, for example). It has the system information about which compiler should be used and al the necesary constants needed to correctly compile the AnalysisSuite.
MergePackage: This is used to merge the module into AnalysisStable

*** Compilation and Installation:
from the AnalysisDevelop/INSTALL.txt file

AnalysisDevelop and AnalysisStable

The AnalysisDevelop system has the sources of each module and AnalysisStable has
the 'stable' sources (and includes) and the libraries of each module.  The
compilation of a module that depends on other modules uses the sources and libraries
in AnalysisStable.

0. Stable System Setup
   In the AnalysisStable directory there are the libraries and modules
   that are considered stable.  Two environment variables must point
   to where this directory is.  In a bash shell this would be done with:
         export CodeBase=/usr/share/AnalysisStable
         export ANALYSIS_BASE=/usr/share/AnalysisStable

 1. AnalysisDevelop Setup
    Associated with the module developement part is an environment variable:
         export ANALYSIS_DEVBASE=/usr/share/AnalysisDevelop

the AnalysisDevelop/Makefile compiles alll the AnalysisDevelop modules, and places the libraries in AnalysisDevelop/lib

the REACTION/Makefile compiles alll the REACTION modules, and places the libraries in AnalysisStable/lib




Each module has the same structure:

doc: Texi format documentation
etc: A directory with the local  MakeDef and Makefile.obj which have the definitions needed by the Makefile
examples: This directory can contain a Makefile and main.cc which uses the current module and its dependencies. This Makefile creates and executable which use and test the module
include: These are the C++ include files. The ModuleName.hh include file is defines necessary constants and has the prototypes for the methods and includes all the include files of the necessary modules. It includes the ModuleNameType.hh which defines all the data structures needed for the module. 
lib: This has the Makefile for the Module which produces the library file for the module.
src: This is the source code for the module, defining global methods and methods for the data classes.
test: not really used.


*** AnalysisDevelop/Basis module 

This module is the core module and has all the external data structures that are needed.

*** AnalysisDevelop/Instance module

This is the base classes for storing data.

The basic procedure for every command execution is to start with the stored set of instances (which are read in), the command is applied and then resulting instance set is saved. 

InstanceSystemSave: This is the base class for storing the instances. Other classes of the type XXXSave, in other modules are derived from this. The core routines that store objects are the EncodeDecode routines. Every data type has a corresponding Encode and Decode function.



*** AnalysisDevelop/AlgorithmObjects

The AnalysisSuite system is a data driven system where a class defines the alogorithms to run. The key is BaseDataAlgorithmSummary. Each algorithm class has a set of standard methods to actually run the command. 

These are the base classes for running commands in the system.  In modules, the XXXRun class is derived from this. 

BaseDataAlgorithmSummary: Is the definition of a command
BaseDataAlgorithmRun: Is the base class for running commands.


*** running commands

The script 
DecisionTreeAlgorithms/examples/DecisionTreeAlgorithms/Test.sh
has an example of a set of commands being run.
Note that it is a consectutive set of runs. 
otest xxx Operate test 2 RunAlgorithm ReadInstancesAlg 0
otest: the executable
xxx: ignored
Operate: Determines the mode, Operate updates the instances in the local directory system state
test: The root name
2: This is the version of the save. 
RunAlgorithm: Indicates that we want to run an algorithm
ReadInstancesAlg: The name of the algorithm to run
0: extra parameter.

DecisionTreeAlgorithms/examples/DecisionTreeAlgorithms/main.cc 
the main file to produce the executable
The SystemCoreObjectTest class is the driving class of the execution,
The various (standard) setup methods fill the class with the necessary modules. 

DecisionTreeAlgorithms/examples/DecisionTreeAlgorithms/Makefile
This shows the setup of the module libraries that are necessary.




