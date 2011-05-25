## Linked Environment Data

Since 2010 several projects of the German Federal Environment Agency (FEA) have been contributing to the creation of a public data network based on [[Linked Data]]. This effort was started with the [Environmental Specimen Bank (ESB)](http://innoq.com/de/referenzen/upbweb) (UPB) and the [Semantic Network Service](http://innoq.com/de/referenzen/sns) (SNS), with further information systems being considered for inclusion. It is part of an international collaboration effort with the [Ecoinformatics Initiative](http://www.eea.europa.eu/cooperations/eco-informatics). innoQ is instrumental in enabling the implementation using the Linked Data approach.

### Linked Data and Environmental Informationen

Linking environmental data and terminology has been of interest to the FEA since the 90s, with several projects having been conducted in this area (UMPLIS, UDK, GEIN, SNS, PortalU). However, the existing implementations share two shortcomings:

* Only data containers (databases, information systems, complex web pages) have been linked rather than individual records.
* There is no common access to a shared data structure so references were only meaningful in the context of the host system.

It is these shortcomings that the [[Linked Data]] data approach is meant to overcome.

### Interlinking the Umweltprobenbank

The [Environmental Specimen Bank](http://innoq.com/de/referenzen/upbweb) records the accumulation of (harmful) substances in test subjects at certain locations and times. However the UPB itself is not responsible for the comprehensive description of all relevant elements, so specialized information should be referenced instead. For substances such data is provided by [GSBL](http://www.gsbl.de/), for species there is [EUNIS](http://eunis.eea.europa.eu/), for locations and times [SNS](/de/referenzen/sns)'s geo thesaurus and environmental chronicle, respectively. The environmental thesaurus (UMTHES) provides an overarching envelope which is in turn linked with the international [GEMET](http://www.eionet.europa.eu/gemet).

Each record in the UPB can link directly to the information from those specialized systems. Ideally those provide a backreference, enabling two-way navigation.

In addition to the information systems mentioned so far, there are numerous specialized systems operated independently from governmental agencies, e.g. Chemical Entities of Biological Interest [ChEBI](http://www.ebi.ac.uk/chebi/) or [GeoNames](http://www.geonames.org/). Whether those should be referenced is merely a matter of policy - the technical opportunity exists.

### RDF Models

A data representation in [Resource Description Framework (RDF)](http://www.w3.org/RDF/) format is required in each participating system for cross-linking references. Based on this, individual models (RDF schema or "vocabulary") are described and applied which are roughly comparable to object-relational models, but exceed those in expressiveness. There is already a large number of established RDF vocabularies, which can - and should - be used, combined and extended.

* UBP's data model can be represented using the [Data Cubes](http://publishing-statistical-data.googlecode.com/svn/trunk/specs/src/main/html/cube.html) vocabulary (previously SCOVO). Some extensions are required to represent the domain-specific dimensions (sample type, analyte, location).
* UMTHES's RDF model is an application of the [Simple Knowledge Organisation System (SKOS)](http://www.w3.org/2004/02/skos/).
* The environmental chronicle's RDF model is an extension of the [Event Ontology](http://motools.sourceforge.net/event/event.html).
* The geo thesaurus's RDF model is based on the [Geonames Ontology](http://www.geonames.org/ontology/) and the [WGS84 Geo Positioning](http://www.w3.org/2003/01/geo/wgs84_pos).


### Technical Architecture

It does not appear efficient for each participating information system to implement Linked Data mechanisms on its own. Instead the FEA will implement a dedicated Linked Data server as shared proxy which dereferences all URIs, redirects to the individual systems' HTML representation if necessary and also provides a SPARQL endpoint.

Each participating system then only has to provide the respective RDF representation of its own data sets, and notify the Linked Data server of any modifications.

Based on this, further visualization services can be implemented, e.g. as is being tested in the US government's [Data-gov](http://data-gov.tw.rpi.edu/wiki/Demos) project.

### innoQ's Contribution

* innoQ designs und implements Linked Data technologies for both the [Semantic Network Service (SNS)](sns) and [Environmental Specimen Bank](http://innoq.com/de/referenzen/upbweb).
* We maintain und coordinate development of the [iQvoc](about-iQvoc) open source framework.
* We contribute to the coordination and expansion of the Linked Data initiative through active participation in the [W3C eGov Interest Group](http://www.w3.org/egov/wiki/Linked_Environment_Data), the [Ecoinformatics Initiative](http://www.eea.europa.eu/cooperations/eco-informatics) as well as via numerous workshops und conferences.