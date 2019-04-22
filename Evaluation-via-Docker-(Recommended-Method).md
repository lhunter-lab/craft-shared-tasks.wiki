Evaluating your system output using the pre-built Docker container is the recommended approach as the Docker container has all dependencies installed, including the CRAFT corpus. 

**For those of you using a Windows system, use of the Docker container is highly encouraged as the evaluation tools have not been tested on Windows.**

## System requirements
* [Install Docker](https://www.docker.com/get-started)

Once Docker is installed, you can evaluate your system output using the commands detailed below. The Docker container installed with the evaluation tools will be downloaded from [DockerHub]() the first time any of those commands are invoked.

## Evaluation of the Concept Annotation Task
CA Task evaluation requires files in the BioNLP stand-off annotation format. Assuming files for the all documents in the CRAFT corpus are in the following directory: `/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> docker run --rm -v /path/to/system/output:/test-data-files ccp/craft-eval:3.1.0_0 sh -c 'boot eval-concept-annotations'

## Evaluation of the Structural Annotation Task
SA Task evaluation requires files in the CoNLL annotation format. Assuming files for the all documents in the CRAFT corpus are in the following directory: `/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> docker run --rm -v /path/to/system/output:/test-data-files ccp/craft-eval:3.1.0_0 sh -c 'boot eval-dependency-parses'

## Evaluation of the Coreference Resolution Task
CR Task evaluation requires files in the CoNLL-Coref 2011/12 annotation format. Assuming files for the all documents in the CRAFT corpus are in the following directory: `/path/to/system/output/`, use the following command to evaluate your system against CRAFT:

> docker run --rm -v /path/to/system/output:/files-to-evaluate ccp/craft-eval:3.1.0_0 sh -c 'cd /home/craft/evaluation && boot eval-coreference'

**Note, due to the time required for the Blanc metric computation, it is possible to run the coreference evaluation while excluding the Blanc metric, thus providing faster execution of the evaluation results. Add the `-x` flag to exclude the Blanc metric, e.g.**

> docker run --rm -v /path/to/system/output:/files-to-evaluate ccp/craft-eval:3.1.0_0 sh -c 'cd /home/craft/evaluation && boot eval-coreference -x'