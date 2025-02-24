# Style Guide

Classes
  - local names should be Camel Cased `uchicago:LanguageFunction` not `ex:languageFunction`
  - Title Cased labels `skos:prefLabel "Language Function"`
  - Logically defined when possible
  - Must have `skos:prefLabel` and `skos:definition`
  - should include `skos:scopeNote` to show how the Class is intended to be used.
  - When adding classes with logical definitions, include an example in the `./tests` directory.

Properties
  - Object properties should be verbal "is about" rather than "about"
  - Properties should be lower cased in labels, but Pascal Case in local names `uchicago:isAbout` not `ex:IsAbout` and not `ex:isabout`
  - Must have `skos:prefLabel` and `skos:definition`
  - Should include `skos:scopeNote` to show how the property is intended to be used.
  - Should avoid `rdf:domain` and `rdf:range` unless they are logical entailments. Prefer `dcam:domainIncludes` and `dcam:rangeIncludes` to guide usage.

Format
  - RDF files are serialized in Turtle.
  - Use [rdf-toolkit](https://github.com/edmcouncil/rdf-toolkit) to normalize the serialization. 
  - The command to normalize the serialization is `java -jar /path/to/df-toolkit.jar -i "  " -ibn`
  - Preferably add [ninox](https://github.com/svirgilgood/ninox) to the repo and use the git commit hook that comes with this package




