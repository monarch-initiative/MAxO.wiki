# General DOSDP notes

These are notes for how to create DOSDP patterns from scratch, but these notes also have information about how to add new terms to previously made patterns.  The information is specific to the MAXO repo, but could be applied to other repos.

# Creation of the DOSDP pattern/YAML file
Open a text editor and call the file 'name_of_pattern.yaml'

## Anatomy of a yaml file
### Introduction
- pattern name
- pattern iri
- description
- contributors

* Pattern name:
This is a simple name that gives a reasonable description of what the pattern is for. Note: Using 'location' in MAxO's context is the 'location on the body' and thus UBERON ontology is used for building terms and logical statements.

> pattern_name: specimen_collection_by_location. 

* Pattern IRI:
This is where the file can be found.

> pattern_iri: http://purl.obolibrary.org/obo/maxo/patterns/specimen_collection_by_location.yaml   

* Pattern description:
A brief synopsis about what the pattern is trying to do.

> description: "Collection of biological material, particularly fluids for clinical use". 

* Pattern contributors:
List of contributors orcid IDs for reference and for being able to identify who to speak with about a problem. If you update or add to a pattern, please add your orcid ID.

> contributors:   

  - https://orcid.org/0000-0001-7941-2961
  - https://orcid.org/0000-0002-7356-1779

* Classes: List of classes used in logical definitions. This is usually where you want to insert the terms in MAxO and the top of the branch in the other ontology
> classes:

  > collection: MAXO:0000547

  > location: owl:Thing

* Relations: these are the ontology terms for relations ontology (RO) used in creating the logical definitions

>relations:
  
  > has_input: RO:0002233
 
  > part_of: BFO:0000050

* Annotation properties:  These are all the properties that are potentially used to build annotations

> annotationProperties:

  > exact_synonym: oio:hasExactSynonym 

   > created_by: oio:created_by

   > date: dc:date

   > comment: rdfs:comment

   > xref: oio:hasDbXref
  


