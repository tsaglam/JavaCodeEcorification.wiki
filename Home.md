_The Ecorification of Java code was originally developed as a part of a bachelor's thesis. The thesis is accessible at [KITopen](https://publikationen.bibliothek.kit.edu/1000070341)._

## Ecorification of Java Code

This project is a proof of concept for the automatic integration of Ecore functionality into Java code. The resulting code can be used exactly as before, but it also uses the modeling infrastructure and implements all interfaces for Ecore-based tooling. To achieve this, the original Java code will be interlaced with the generated model code of an Ecore metamodel that was automatically extracted from the original Java code (see [0. Concept](https://github.com/tsaglam/JavaCodeEcorification/wiki/0.-Concept)).
For the extraction of Ecore metamodels from Java code, an automated approach was developed (see the [EcoreMetamodelExtraction project](https://github.com/tsaglam/EcoreMetamodelExtraction) and its [wiki](https://github.com/tsaglam/EcoreMetamodelExtraction/wiki)).

**IMPORTANT: This first implementation is prototypical and is opposed to the Ecore metamodel extraction currently limited to the ecorification of few selected features.** 

### Ecorification Process
The Ecorification process currently consists out of the following steps:

* Extracting an Ecore metamodel from the project (see [EcoreMetamodelExtraction](https://github.com/tsaglam/EcoreMetamodelExtraction)) and retrieving the output project.
* Generating a GenModel for the Ecore metamodel using it to generate the model code ([see 1.](https://github.com/tsaglam/JavaCodeEcorification/wiki/1.-Ecore-Model-CodeGen)).
* Renaming the original Ecore factories and generating custom factories in their original place ([see 2.](https://github.com/tsaglam/JavaCodeEcorification/wiki/2.-Custom-Ecore-Factories)).
* Preparing the Origin Code: Creating default constructor stubs and exposing non-public classes ([see 3.](https://github.com/tsaglam/JavaCodeEcorification/wiki/3.-Origin-Code-Preparation)).
* Generating the wrapper classes and adding the necessary Xtend dependencies ([see 4.](https://github.com/tsaglam/JavaCodeEcorification/wiki/4.-Wrapper-Generation))
* Adapting the Ecore code to use the original Java types instead of the Ecore types ([see 5.](https://github.com/tsaglam/JavaCodeEcorification/wiki/5.-Ecore-Code-Adaption)).
* Editing the realization and specialization relations of the original classes ([see 6.](https://github.com/tsaglam/JavaCodeEcorification/wiki/6.--Super-Relation-Adaption)).
* Encapsulating the fields of the original classes before removing them and their access methods from the origin classes to replace them by their Ecore counterparts ([see 7.](https://github.com/tsaglam/JavaCodeEcorification/wiki/7.-Member-Removal)).

These steps are visualized in the following diagram:

<p align="center"> 
<img alt="Diagram of the Ecorification Workflow" src="https://www.lucidchart.com/publicSegments/view/9104c8e6-1b2e-41bd-99dc-ea1d6d75dcf7/image.png" width="550">
</p>