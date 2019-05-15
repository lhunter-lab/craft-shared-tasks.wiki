Evaluating your system output using the pre-built Docker container is the recommended approach as the Docker container has all dependencies installed, including the CRAFT corpus. 

**For those of you using a Windows system, use of the Docker container is highly encouraged as the evaluation tools have not been tested on Windows.**

## System requirements
* [Install Docker](https://www.docker.com/get-started)

Once Docker is installed, you can evaluate your system output using the commands detailed below. The Docker container installed with the evaluation tools will be downloaded from [DockerHub]() the first time any of those commands are invoked.

## Evaluation of the Concept Annotation Task
### Expected Input Format
CA Task evaluation requires files in the BioNLP stand-off annotation format. The evaluation code assumes that ontology concepts are stated as the annotation type, and are not connected to an annotation using the 'Normalization' N lines. e.g. an annotation for the CL concept for 'rod photoreceptors' should look like the following:
> T3      CL:0000604 30862 30865;30875 30889      rod ... photoreceptors

Note, that the example above is a discontinuous annotation comprised of two separate spans.

### Expected Directory Structure
For this task, annotations will be evaluated on a per-ontology basis, and files should be organized in directories named by the ontology for which they use. For example, submitting the following directory structure (rooted in the `concept_system_output/` directory) to the evaluation platform would result in evaluations of annotations for the CL, CL_EXT, and UBERON ontologies:

> concept_system_output/

> concept_system_output/cl

> concept_system_output/cl_ext

> concept_system_output/UBERON

The ontology keys, i.e. the names of the directories, must use one of the following:
`CHEBI, CHEBI_EXT, CL, CL_EXT, GO_BP, GO_BP_EXT, GO_CC, GO_CC_EXT, GO_MF, GO_MF_EXT, MOP, MOP_EXT, NCBITAXON, NCBITAXON_EXT, PR, PR_EXT, SO, SO_EXT, UBERON, UBERON_EXT`
Note that the code treats the directory names case-insensitively, so `cl` and `CL` are both valid directory names for storing annotations to be evaluated against the CRAFT CL gold standard.

Assuming directories for the all document sets to be evaluated are in the following directory: `/local/path/to/system/output/`, the following command will evaluate your system output against CRAFT:

> docker run --rm -v /local/path/to/system/output:/files-to-evaluate ccp/craft-eval:3.1.1_0 sh -c '(cd /home/craft/evaluation && boot javac eval-concept-annotations)'

Evaluation results will be written to a file in each of the system output directories.

## Evaluation of the Structural Annotation Task
SA Task evaluation requires files in the CoNLL annotation format. Assuming files for the all documents in the CRAFT corpus are in the following directory: `/local/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> docker run --rm -v /local/path/to/system/output:/files-to-evaluate ccp/craft-eval:3.1.1_0 sh -c 'boot eval-dependency-parses'

## Evaluation of the Coreference Resolution Task
CR Task evaluation requires files in the CoNLL-Coref 2011/12 annotation format. Assuming files for the all documents in the CRAFT corpus are in the following directory: `/local/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> docker run --rm -v /local/path/to/system/output:/files-to-evaluate ccp/craft-eval:3.1.1_0 sh -c 'cd /home/craft/evaluation && boot eval-coreference