# Introduction

For the concept annotation task, participants will attempt to automatically annotate full-length biomedical journal articles of the CRAFT Corpus with classes either explicitly represented in or defined in terms of classes represented in select ontologies from the library of Open Biomedical Ontologies (OBOs), a large collaborative effort at formally representing information and knowledge across the biomedical domain as well as overlapping and related ones.  Extensive documentation for this work can be found at http://obofoundry.org/.  (However, we do not believe it necessary for participants of this task to examine that source.)

All training and testing articles have been annotated by making use of 10 OBOs: Chemical Entities of Biological Interest (CHEBI), Cell Ontology (CL), Gene Ontology Biological Process (GO_BP), Gene Ontology Cellular Component (GO_CC), Gene Ontology Molecular Function (GO_MF), Molecular Process Ontology (MOP), NCBI Taxonomy (NCBITaxon), Protein Ontology (PR), Sequence Ontology (SO), and Uberon (UBERON).  Descriptions of the contents and usages of these ontologies as well as example classes used for annotation may be examined at https://github.com/UCDenver-ccp/CRAFT/tree/master/ontology-concepts/README.md.

Additionally, for each of these ten ontologies, two annotation sets have been created.  The first, called the core set, consists solely of annotations made with proper classes of the original given OBO.  The second, called the core+extensions set, consists of annotations made with these proper OBO classes as well as annotations made with what we refer to as extension classes, which are classes we have created as extensions of the ontologies but defined in terms of proper ontology classes.  These extension classes have been created for various reasons, including semantic unification of classes from different ontologies, unification of multiple classes that were difficult to reliably use for annotation, creation of semantic abstractions to annotate correspondingly abstract textual mentions, and representation of corresponding types of concepts that we found easier to use for annotation compared to their original forms.  An extension class is identifiable by its namespace prefix, which always ends in "_EXT".  More documentation about the extension classes may be found in the aforementioned README.

# Description of Data
### Training Data

The training data for this task consist of the already publicly released concept annotation sets for the 67 articles of the CRAFT Corpus v3, available at https://github.com/UCDenver-ccp/CRAFT/tree/master/ontology-concepts.

### Testing Data

The testing data for this task consist of the concept annotation sets for 30 articles of the corpus that have not yet been publicly released.  These articles have been annotated in exactly the same ways as the publicly released annotations.

# Additional Resources
### Ontology Files

Packaged along with the annotation sets for each ontology are the two OBO-format ontologies (.obo files) that were used for concept annotation of the corpus.  (Documentation for the latest version of the OBO format is available at https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html.) One is the ontology as distributed by its developers for the core annotation set (e.g., CHEBI.obo for the core CHEBI annotation set); the other is this ontology plus the OBO stanzas for that ontology’s extension classes that we have created, to be used for the core+extensions annotation set (e.g., CHEBI+extensions.obo for the CHEBI+extensions annotation set). (The ontologies provided for the GO_MF annotations are somewhat different; see the GO_MF-specific comments.) Both are valid OBO-format files. Note that obsolete classes have not been used for any of the concept annotations, so these should be ignored when parsing an ontology file to extract information for dictionary construction by looking for “is_obsolete: true” lines within the OBO stanzas of the classes. Additional filtering is recommended when parsing the ontology files for the GO_BP, GO_CC, MOP, NCBITaxon and PR annotation sets, detailed in their respective ontology-specific comment sections.

### Unused Class Files

For each core annotation set, there is a basic text file named unused_classes_for_X_annotations.txt, where X is the namespace prefix for the corresponding ontology.  This is simply a text file of IDs of certain classes of the given ontology that were not used at all in the corresponding core annotation set.  This is _not_ an exhaustive listing of every class of the ontology that was not used in these annotations; rather, it lists certain classes that were not used either because we thought they were difficult to reliably use for concept annotation and/or for which extension classes were alternately created and used.  For this task, since none of the classes in these files have been used for annotations within their corresponding core annotation sets, any annotations created with these classes (and kept) will count as false positives compared to the gold-standard set.  The participant can either not make any annotations with this file’s classes (e.g., by ignoring these classes within the ontology when constructing a dictionary) or delete any such annotations created prior to submitting results to be compared to the gold-standard set.

The corresponding file that is important to use when working with a core+extensions annotation set is named unused_classes_and_substitute_extension_classes_for_X+extensions_annotations.txt, where X is again one of the ontology namespace prefixes.  This tab-delimited file contains all of the classes of the corresponding unused_classes_for_X_annotations.txt file, and for the CHEBI, GO_MF, PR, and SO annotations, many more automatically generated extension classes as well (see comments in their corresponding subsections).  Like the corresponding files for core annotation sets, each of these files is a listing of certain OBO classes that were not used at all in the core+extensions annotations, and it is not an exhaustive listing of every OBO class that was not used.  In addition to this listing of unused classes, the overwhelming majority of these classes are mapped to extension classes that were used instead.  The very small number of these classes that have no mapping are simply OBO classes that were not used at all and for which no extension classes were used instead; the participant can either not make any annotations with such classes or delete any such annotations created prior to submission.  For the small number of OBO classes mapped to more than one extension class, the OBO class was not used but several different extension classes were instead used in different contexts; for such a class, the participant can attempt to determine which one of the mapped extension classes should be used to replace a given annotation made with the unused class, or he can simply delete any such annotation, thus at least guaranteeing the removal of a false positive.  However, the overwhelming majority of classes listed in these files are mapped to one and only one extension class; for such a class, the participant should check to replace the annotations made with this class with annotations made with its corresponding mapped extension class. Note that in some cases, an automatic annotator may match a piece of text both to an OBO class and to an extension class to which the OBO class is mapped.  In these cases, the participant should be careful not to duplicate the extension class annotation; that is, in such a case, the OBO class annotation should be deleted rather than replaced with an annotation with the extension class, as this would result in a duplicated annotation with the extension class.

### Ontology-Specific Notes and Recommendations

The participant is advised to read through the ontology-specific comments and recommendations compiled for the v3 version of the CRAFT concept annotations at https://github.com/UCDenver-ccp/CRAFT/tree/master/ontology-concepts#ontology-specific-notes-and-recommendations.

# Evaluation Metric


# File Formats


# Baseline System Description


# Gauging your development progress
At least 3 options:
Evaluate your progress on the training data (or a portion thereof) using the CRAFT-ST Evaluation Docker container
Submit results to the leaderboard - this will test your method on a small subset of the test data
Submit your results to PubAnnotation - evaluation against the CRAFT training set can be performed there - results viewed within PubAnnotation or by using the INCePTION text annotation tool.

# System metadata that will be collected during final result submission

# Contact Information
Task email list
File bug reports to relevant GitHub repos