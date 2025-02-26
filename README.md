# UChicagoDM - UChicago Data Model

The UChicagoDM is the basic vocabulary added to EDM, Dublin Core, and other Open
Linked Data Standards.

The UChicagoDM is to preserve some of the additional metadata that isn't covered
in detail in the existing linked open data schemas. 


## About the Repository Standards

The repository is verified with [ninox](https://github.com/svirgilgood/ninox).
Ninox provides deterministic formatting and automated testing for the creation
of ontologies. 

To install ninox, create a python virtual environment with python>=3.11, and
install the ninox package with `pip` after the virtual environment has been
created. `pip install /path/to/cloned/ninox/repo`. Then run `ninox init` to
initialize the repository. This will provide an option to overwrite the
pre-commit git hook that will run the ninox checks on the ontologies. 

For general style guides, please see [STYLE.md](./STYLE.md).

## Contents of the Repository 

The repository contains two ontology files. One is the UChicago namespaced
ontology terms. The second is the accepted terms and vocabularies that we are
currently using in Node. 

The shapes directory contains shacl shapes that constrain the data model, and
also a shapes for constraining the model itself and enforcing aspects of the
style guide. 

The third directory "tests" contains both test queries that validate the data
and test instances that can be used to verify the consistency of the model.

