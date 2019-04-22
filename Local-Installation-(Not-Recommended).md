The local installation and execution of the evaluation scripts is not recommended since the evaluation tools have been tested in the Docker containers. The [recommended method for evaluation](https://github.com/UCDenver-ccp/craft-shared-tasks/wiki/Evaluation-via-Docker-(Recommended-Method)) is to use a pre-built Docker container instead of your local environment. However, if you wish to install the required dependencies and to attempt to run the evaluation scripts in your local environment, please see instructions for doing so below.

## System Requirements

## Evaluation of the Concept Annotation Task

## Evaluation of the Structural Annotation Task

## Evaluation of the Coreference Resolution Task
CR Task evaluation requires files in the CoNLL-Coref 2011/12 annotation format. Prior to evaluating your system, the CoNLL-Coref 2011/12 formatted gold standard files must be generated. Use the following command to generate the files into a directory of your choosing (`/path/to/gold/standard/conll/` is used as a placeholder for the output directory).

> cd /path/to/CRAFT/repository/installation

> boot part-of-speech coreference convert -i -o /path/to/gold/standard/conll

Assuming files for the all documents in the CRAFT corpus are in the following directory: `/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> cd /path/to/repository/download/evaluation &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  (_Note, this is the directory containing the build.boot file._)

> boot eval-coreference -b /path/to/repository/download -i /path/to/system/output -g /path/to/gold/standard/conll -s /path/to/reference-coreference-scorers/installation
