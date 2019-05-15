## Expected Input Format
The Structural Annotation evaluation takes dependency parse files in the CoNLL-X file format as input. The file format is described in detail in [Buchholz and Marsi, 2006](https://dl.acm.org/citation.cfm?id=1596305), and is the same format used to represent dependency parses in the CRAFT distribution. See examples [here](https://github.com/UCDenver-ccp/CRAFT/tree/master/structural-annotation/dependency/conllx).

## Expected Directory Structure
The evaluation platform expects a single directory containing one CoNLL-X file per document. Files must use the same identifier as used by the source text file. For example, the dependency parse file derived from 11532192.txt should be named 11532192.conll.

## Running an Evaluation via Docker (Recommended)
Assuming files for the all documents in the CRAFT corpus are in the following directory: `/local/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> docker run --rm -v /local/path/to/system/output:/files-to-evaluate ccp/craft-eval:3.1.1_0 sh -c 'cd /home/craft/evaluation && boot eval-dependency'

## Running an Evaluation using a Local Installation
Assuming all required dependencies are installed on your local system as described [here](https://github.com/UCDenver-ccp/craft-shared-tasks/wiki/Evaluation-via-Local-Installation), the following command will evaluation your system output against CRAFT (when run from the base directory of the the project available in this GitHub repository):

> boot eval-dependency -b /path/to/evaluation/directory -i /path/to/system/output -g /path/to/CRAFT/structural-annotation/dependency/conllx -s /path/to/MaltEval/dist-20141005

where:
* `/path/to/evaluation/directory` is the local path to the `evaluation/` directory of the project in this very repository
* `/path/to/CRAFT` is the path to the CRAFT distribution base directory
* `/path/to/system/output` is the path to the directory containing dependency parse files (one for each document) in the CoNLL-X file format that were produced by the system being evaluated.
* `/path/to/MaltEval/dist-20141005` is the path to the distribution directory of the MaltEval tool. The directory is named `dist-20141005`.