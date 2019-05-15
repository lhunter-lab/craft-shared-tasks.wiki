## Expected Input Format


## Expected Directory Structure


## Running an Evaluation via Docker (Recommended)

CR Task evaluation requires files in the CoNLL-Coref 2011/12 annotation format. Assuming files for the all documents in the CRAFT corpus are in the following directory: `/local/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> docker run --rm -v /local/path/to/system/output:/files-to-evaluate ccp/craft-eval:3.1.1_0 sh -c 'cd /home/craft/evaluation && boot eval-coreference

## Running an Evaluation using a Local Installation





CR Task evaluation requires files in the CoNLL-Coref 2011/12 annotation format. They should be named using the document id conjoined with the `.conll` suffix, e.g. `1532192.conll`. Prior to evaluating your system, the CoNLL-Coref 2011/12 formatted gold standard files must be generated. Use the following command to generate the files into a directory of your choosing (`/path/to/gold/standard/conll/` is used as a placeholder for the output directory).

> cd /path/to/CRAFT/repository/installation

> boot part-of-speech coreference convert -i -o /path/to/gold/standard/conll

Assuming files to be evaluated (one for each document in the CRAFT corpus) are in the following directory:  `/path/to/system/output/`, use the following command to evaluate your system's coreference identity chains against CRAFT:

> cd /path/to/repository/download/evaluation &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  (_Note, this is the directory containing the build.boot file._)

> boot eval-coreference -b /path/to/repository/download -i /path/to/system/output -g /path/to/gold/standard/conll -s /path/to/reference-coreference-scorers/installation
