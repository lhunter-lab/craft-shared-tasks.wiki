## Expected Input Format


## Expected Directory Structure


## Running an Evaluation via Docker (Recommended)


## Running an Evaluation using a Local Installation

SA Task evaluation requires files in the CoNLL-X annotation format. Assuming files for the all documents in the CRAFT corpus are in the following directory: `/local/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> docker run --rm -v /local/path/to/system/output:/files-to-evaluate ccp/craft-eval:3.1.1_0 sh -c 'boot eval-dependency-parses'




> boot eval-dependency -b /Users/bill/Dropbox/work/projects/craft-shared-task-2019/craft-st-eval-platform.git/evaluation -i /Users/bill/Dropbox/work/projects/craft-shared-task-2019/sample-test-data/dependency -g /Users/bill/Dropbox/work/projects/craft-shared-task-2019/CRAFT.bill.git/structural-annotation/dependency/conllx -s /Users/bill/Dropbox/work/projects/craft-shared-task-2019/sa-task/malt-eval/dist-20141005