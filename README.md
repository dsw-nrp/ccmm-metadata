# Czech Core Metadata Model 

*The template is based on the [Czech Core Metadata Model (CCMM)](https://github.com/techlib/CCMM) designed for use in Data Stewardship Wizard with DSW Knowledge Model tailored to needs and specifics of Czech National Repository Platform for Research Data.*

## Issues and Contributing

This document template for DSW is available as open-source via GitHub Repository [dsw-nrp/ccmm-metadata](https://github.com/dsw-nrp/ccmm-metadata), you can [report issues](https://github.com/dsw-nrp/ccmm-metadata/issues) there and fork it for customizations or contributions.

## Maintainers

Responsible for the overall management and development of the document template, ensuring its continuous improvement, and overseeing contributions to maintain its integrity and relevance.

* **Jana Martínková** 
  * [jana.martinkova@cvut.cz](mailto:jana.martinkova@cvut.cz)
  * ORCID: [0000-0001-8575-6533](https://orcid.org/0000-0001-8575-6533)
  * *Czech Technical University in Prague*

## Contributors

Contribute to the document template by adding new information, refining existing content, or providing insights to improve its quality and applicability.

* **Marek Suchánek**, ORCID: [0000-0001-7525-9218](https://orcid.org/0000-0001-7525-9218), *Czech Technical University in Prague*

## Acknowledgements

| ![](https://dmp.eosc.cz/static/eu-msmt.svg) | This work is supported by the project National Repository Platform for Research Data no. [CZ.02.01.01/00/23_014/0008787](https://www.eosc.cz/en/projects/national-repository-platform-for-research-data-os-i-nrp/national-repository-platform). |
|-------------------------------------|---|

We use AI tools to develop and test this document template.

## Changelog

### 2.0.1

*Released*: 2026-11-28

* Fix empty or incomplete RDF documents when identifiers are not web addresses or other IRIs: such entries now have a UUID-based or blank node identifier, and the typed value stays as the identifier value
* Leave out the access URL of a distribution when there is none

### 2.0.0

*Released*: 2026-11-28

* Migrate to Wizard 5.0 (document template metamodel 19.0); version 1.x remains the one for Wizard 4.x
* Change the template ID to `dmp.eosc.cz.ccmm-metadata`
* Fix the knowledge model ID missing in the metadata description

### 1.0.2

*Released*: 2026-11-06

* Fix rendering projects with selected question tags, where the questions without these tags are missing
* Fix rendering a license entered manually instead of selected from License Selector tool
* Fix rendering a tool without an access link
* Fix rendering an organization selected from an older ROR record

### 1.0.1

*Released*: 2026-07-13

* Fix rendering license from License Selector tool

### 1.0.0

*Released*: 2026-06-11

* Initial version for testing and further development