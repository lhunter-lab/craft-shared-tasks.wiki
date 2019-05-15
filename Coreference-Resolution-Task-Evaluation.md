## Expected Input Format


## Expected Directory Structure


## Running an Evaluation via Docker (Recommended)


## Running an Evaluation using a Local Installation


CR Task evaluation requires files in the CoNLL-Coref 2011/12 annotation format. Assuming files for the all documents in the CRAFT corpus are in the following directory: `/local/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> docker run --rm -v /local/path/to/system/output:/files-to-evaluate ccp/craft-eval:3.1.1_0 sh -c 'cd /home/craft/evaluation && boot eval-coreference