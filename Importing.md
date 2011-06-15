iQvoc supports importing SKOS vocabularies out of the box:

    rake iqvoc:import:url URL=<filename> NAMESPACE='<URI>'

For example, to import the default sample data (list of hobbies; [RDF/XML](https://github.com/innoq/iqvoc/blob/master/hobbies.nt), [Turtle](https://github.com/innoq/iqvoc/blob/master/hobbies.nt)), execute the following command from the repository's root directory:

    rake iqvoc:import:url URL=hobbies.nt NAMESPACE='http://hobbies.com#'

(those sample files also serve as an example of the expected format and structure)