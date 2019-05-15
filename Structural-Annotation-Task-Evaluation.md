## Expected Input Format
The Structural Annotation evaluation takes dependency parse files in the CoNLL-X file format as input. The file format is described in detail in [Buchholz and Marsi, 2006](https://dl.acm.org/citation.cfm?id=1596305), and is the same format used to represent dependency parses in the CRAFT distribution. See examples [here](https://github.com/UCDenver-ccp/CRAFT/tree/master/structural-annotation/dependency/conllx).

## Expected Directory Structure
The evaluation platform expects a single directory containing one CoNLL-X file per document. Files must use the same identifier as used by the source text file. For example, the dependency parse file derived from 11532192.txt should be named 11532192.conll.

## Running an Evaluation via Docker (Recommended)

SA Task evaluation requires files in the CoNLL-X annotation format. Assuming files for the all documents in the CRAFT corpus are in the following directory: `/local/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> docker run --rm -v /local/path/to/system/output:/files-to-evaluate ccp/craft-eval:3.1.1_0 sh -c 'boot eval-dependency-parses'


## Running an Evaluation using a Local Installation

Dependency parse evaluation requires files in the CoNLL-U annotation format. They should be named using the document id conjoined with the `.conllu` suffix, e.g. `1532192.conllu`. The gold standard files are available in the CRAFT v3.1 distribution in `structural-annotation/dependency/conllu`.

Assuming files to be evaluated (one for each document in the CRAFT corpus) are in the following directory: `/path/to/system/output/`, use the following command to evaluate your system's dependency parses against CRAFT:

> cd /path/to/repository/download/evaluation &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  (_Note, this is the directory containing the build.boot file._)

> boot eval-dependency -b /path/to/repository/download -i /path/to/system/output -g /path/to/CRAFT/download/structural-annotation/dependency/conllu -s /path/to/directory/containing/conll18_ud_eval.py





> boot eval-dependency -b /Users/bill/Dropbox/work/projects/craft-shared-task-2019/craft-st-eval-platform.git/evaluation -i /Users/bill/Dropbox/work/projects/craft-shared-task-2019/sample-test-data/dependency -g /Users/bill/Dropbox/work/projects/craft-shared-task-2019/CRAFT.bill.git/structural-annotation/dependency/conllx -s /Users/bill/Dropbox/work/projects/craft-shared-task-2019/sa-task/malt-eval/dist-20141005