## Linked Data

In recent years, <a href="http://lod-cloud.net" target="_blank"><em>Linked Data</em></a> has evolved into a growing global network of interlinked information which is being maintained by a variety of diverse organizations. Thus the <a href="http://www.w3.org/2001/sw/" target="_blank">Semantic Web</a>, which was previously considered a largely academic concern, has become a reality. Among the Linked Data participants are the BBC, The New York Times, Wikipedia, MusicBrainz, the German National Library, as well as numerous scientific institutions and governmental bodies. Have times changed? We believe so. It's time for you to join this future - supported by our extensive knowledge and experience regarding semantics and information processing, combined with our REST and Web expertise.

## Basic Principles

According to Tim Berners-Lee, inventor of the Web and director of the World Wide Web Consortium (W3C), the Linked Data concept is based on <a href="http://www.w3.org/DesignIssues/LinkedData.html" target="_blank">four simple principles</a>:

* Use URIs as names for things.
* Use HTTP URIs so that people can look up those names.
* When someone looks up a URI, provide useful information, using the standards (RDF, SPARQL).
* Include links to other URIs so that they can discover more things.

This allows both humans and machines to browse and sytematically process interlinked information. Well-designed web applications already provide this opportunity for humans. The <a href="http://www.w3.org/RDF/" target="_blank">RDF</a> and <a href="http://www.w3.org/TR/rdf-sparql-query/" target="_blank">SPARQL</a> standards enable machine-readability, schema-based structure and attribute-specific search.

### From the Database Into the Linked Data Network

A simple path into the network of Linked Data is based on your existing (relational) database. The RDB-to-RDF Mapping Language <a href="http://www.w3.org/TR/r2rml/" target="_blank">R2RML</a> is used to describe how existing tables, rows and columns are to be represented in RDF. Open source tools like <a href="http://www4.wiwiss.fu-berlin.de/bizer/d2r-server/" target="_blank">D2R Server</a> take care of the rest; your data becomes available in RDF format and searchable through SPARQL.

### The Integrated Web Application

A more elegant way is a web application which combines a human-readable HTML representation of "things" with Linked Data. This requires that the web application is structured like a semantic network. Then all that is required is support for representations matching the capabilities of the client (content negotiation). innoQ's [Umweltprobenbank](http://innoq.com/de/referenzen/upbweb), developed for the German Federal Environment Agency, is one example of such an application. Of course we are happy to develop a similar integrated web application for your needs as well.

### RDF Vocabularies

Interoperability of data in the global Linked Data network is greatly simplified if common vocabularies are used for the schema. These include <a href="http://www.w3.org/2004/02/skos/" target="_blank">SKOS</a>, <a href="http://dublincore.org/documents/dcmi-terms/" target="_blank">Dublin Core</a>, <a href="http://publishing-statistical-data.googlecode.com/svn/trunk/specs/src/main/html/cube.html" target="_blank">Data Cubes</a> (previously SCOVO), <a href="http://www.geonames.org/ontology/" target="_blank">Geonames</a> or <a href="http://rs.tdwg.org/dwc/terms/" target="_blank">Darwin Core</a>. While these do not always define everything just like one might like, RDF's extensibility via sub-classes and sub-properties provides the option to add domain-specific extensions to existing vocabularies. We at innoQ know the standard vocabularies suitable to your needs and formulate extensions as necessary.

### Your Corporate Vocabulary

Each enterprise has its own language, which represents the respective subject matter and constitutes an expression of the corporate culture. We can advise you on the formalization of your corporate vocabulary, based on existing glossaries and by analyzing key publications and interviews. This provides you with an RDF schema and a corporate thesaurus which you can maintain and make available on the web, e.g. with our open source solution [[iQvoc]]. Examples of this include the German Federal Environment Agency's [Semantic Network Service (SNS)](http://innoq.com/de/referenzen/sns), which was co-developed by innoQ and is currently being migrated to use iQvoc, as well as Deutschen Bank's [SURF](http://innoq.com/de/referenzen/surf) project.

### Interlinking

With this approach your existing data should already be interconnected internally. What is missing is the link to external data sets like Wikipedia, Geonames or domain-specific databases. Potential partners for interlinking data can be found in the <a href="http://ckan.net/group/lodcloud" target="_blank">Linked Data catalog</a>.

Here, too, open source is a great asset: We use <a href="http://www4.wiwiss.fu-berlin.de/bizer/silk/" target="_blank">Silk</a> - "A Link Discovery Framework for the Web of Data" - to semi-automatically create these data links. One example of this is the current [Linked Environment Data](/de/themen/linked-data/led) project.

Become a part of the global Linked Data network and benefit from the improved visibility of your enterprise. Discover new clients and potential partners, and be discovered in the new world of the Semantic Web!

### Further Reading

* Open Source Vocabulary Management System [iQvoc](https://github.com/innoq/iqvoc/wiki/Home)
* [Semantic Network Service (SNS)](http://innoq.com/de/referenzen/sns)
* [[Linked Environment Data]]
* [Umweltprobenbank](http://innoq.com/de/referenzen/upbweb) of the German Federal Environment Agency
* Semantic Understanding of Relationships and Facts ([SURF](http://innoq.com/de/referenzen/surf)) at Deutsche Bank