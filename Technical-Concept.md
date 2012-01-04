# Technical Concept
This paper describes the goals, architecture and implementation of iQvoc - the web based open source vocabulary management framework.

## 1. Introduction & Goals
iQvoc is a web-based vocabulary management framework which provides both an
intuitive user interface and Semantic Web interoperability.

iQvoc supports vocabularies that are common to many knowledge organization
systems, such as:

* Thesauri
* Taxonomies
* Classification schemes
* Subject heading systems

iQvoc provides comprehensive functionality for all aspects of managing such
vocabularies:

* multilingual display and navigation in any web browser
* editorial control for approved versions
* publishing the vocabulary in the Semantic Web
* easy customization according to users' needs
* import of existing vocabularies from a SKOS representation

## 2. Constraints
The only hard constraints for the (continuous) development of iQvoc were:

* Runnable on the JVM
* Deployable in Apache Tomcat >= 6.0
* Using a relational Oracle database

These constraints largely are a result of the amount of projects iQvoc is being used in by a specific customer.

## 3. Context
iQvoc is actively being developed by innoQ Deutschland GmbH and is being employed in a variety of diverse projects.

A the moment iQvoc is being actively used by several projects. The German Federal Environment Agency (Umweltbundesamt) employs iQvoc in the public thesaurus [UMTHES][UMTHES].

[UMTHES]: http://data.uba.de/umt "Umweltthesaurus"

## 4. History & Approach
This chapter describes the history of iQvoc and it's iterative apprach towards being refactored into a generic framework.

There was a tiny amount of technical constraints we had to respect when building iQvoc, these are outlined in chapter 2. Based on our expertise with Ruby and Rails we chose Ruby on Rails as the framework of choice. JRuby allowed us to develop the application and tied projects in our environment of choice whilst paying respect to the production environment (listed in chapter 2).

Version 1.0 has been closely tailored to the requirements of UMTHES (Umweltthesaurus). In fact the UMTHES system was a single application strongly lacking generalisation and modularization - at this point it was impossible to reuse generic logic and components for other vocabulary implementations in a practical manner.

This situation lead us to a consolidation phase wherein we extracted and refactored the iQvoc core logic into a separate component. While establishing a clean split between core logic and customer extensions we made large parts of the core configurable. By providing a central configuration we were able to avoid hacks that otherwise would have been necessary to overload specific core functionality within a special customer extension. The result of these activities was iQvoc 2.0.

Before open sourcing iQvoc we introduced some major API changes and feature extensions which lead us to a version bump to 3.0 for the initial public release. These changes majorly consisted of:

* Extraction of SKOSXL support into a separate component<br>
  [SKOSXL] (SKOS Extension for Labels) support was tied to the iQvoc core from the beginning because
  UMTHES required it. Technically speaking SKOSXL bumps up labels as first level entities similar to concepts.
  SKOXL labels can have their own relations between each other and therefore their own URIs.
  We decided that SKOSXL should not be a core functionality; that lead to the extraction of iqvoc_skosxl
  into a separate library.
* SKOS importer<br>
  iQvoc is able to import standard and valid SKOS data.

[SKOSXL]: http://www.w3.org/TR/skos-reference/skos-xl.html

## 5. Architecture
In this chapter we document the important architecture choices that enabled us to release and maintain iQvoc as a generic framework.

The core schema is closely tailored to the [SKOS (Simple Knowledge Organization System)][SKOS] standard. Vocabulary items can be created as *concepts*. Concepts can be given different names by using so called *labels*, practically spoken they are *labeled*. Concepts can be attached with *notes* of different types e.g. a definition of what the concept is about. Concepts (as well as *collections*) can be grouped in *collections*.

iQvoc employs SKOS in a relational model design. It's in the very nature of the semantic web to associate and connect concepts in a vast amount of ways. In order to support that we developed configurable relation types.

Example: If one wants to extend iQvoc's standard SKOS concept relations, a new relation class inheriting from the base Concept::Relation class can be implemented and configured. The core configuration provides hooks for every existing relation.

[SKOS]: http://www.w3.org/2004/02/skos/

### 5.1 Goals
The main goals we wanted to achieve by designing the architecture outlined in this main chapter were:

* **iQvoc as a framework**<br>
  We wanted to be able to reuse a specific amount of code over and over again - the typical case of a framework.
  Copying parts or the whole core logic were definitely not an option in regards to several thesauri and
  vocabulary projects for customers. Vocabulary applications embedding iQvoc should still remain customizable.
  Because of the inherent complexity of abstraction and generalization that comes along with creating a software 
  framework this goal was also the one on the list that had the biggest impact on our architectural design 
  decisions.
* **iQvoc as a standalone application**<br>
  Besides the need to reuse iQvoc as a framework for applications employing vendor-specific customizations
  we wanted the software to be runnable as a standalone application for cases that do not require modifications 
  or extensions of core functionality. This may be also convenient for quick production- or demo-installations as 
  well as tryouts.
* **Deep integration into the Semantic Web**<br>
  Supporting [SKOS] incorporates support for concept representations in different [RDF][] (Resource Description 
  Framework) formats. We wanted to be able to implement the various RDF views in a concise and DRY (Don't Repeat
  Yourself) way. Along with that came the requirement to support the import of standard SKOS data in different RDF 
  formats into an iQvoc instance.

[RDF]: http://www.w3.org/RDF/

### 5.2 Diagrams

#### 5.2.1 Class diagram
Because of the many typed relations between models the diagram only shows a simplified schema of the iQvoc's model classes.

![Class diagram](class_diagram.png)

**Remarks**:

* Matches are currently implemented as a 1..n association for concepts. A Match instance provides a string attribute that can point to another concept URI in the web.
* Collections can contain both concepts as well as collections - thus concepts can be organized in a hierarchical way.

#### 5.2.2 Standard SKOS diagram

![Standard SKOS class diagram](class_diagram_skos.png)

**Comparison to iQvoc's model schema**:

* There is no thesaurus class. An iQvoc installation is self contained and represents a thesaurus instance. 
  Multiple thesauri can be managed by installing multiple iQvoc instances. Connecting concepts can be done with *matches*.
* Concept groups and schemes can be implemented by using collections.

### 5.3 Infrastructure
iQvoc employs two engineered layers of infrastructure, the server- and the client side.

#### 5.3.1 Server-side
On the server side iQvoc is based on Ruby on Rails 3 - it's compatible with a variety of SQL databases. Because of it's relational database schema it's not compatible with NoSQL databases or key-value stores.

The model layer is implemented using Rails' standard ActiveRecord. Many model classes make heavy use of Single Table Inheritance (STI).

As an authentication library we chose Authlogic because of its unintrusive approach. Authorization is implemented using the [CanCan] library.

HTML-Rendering is done via standard Rails ERb templates. Additionally we implemented RDF rendering in either Turtle as well as RDF-XML in the form of a DSL and extracted it as the open source project [IqRdf].

As iQvoc provides RDF rendering in multiple formats it can be easily connected to Triple Stores like Virtuozo.

[CanCan]: http://github.com/ryanb/cancan
[IqRdf]: http://github.com/innoq/iq_rdf

#### 5.3.2 Client-side

iQvoc's user interface employs progressive enhancement by making use of jQuery, providing a variety of
JavaScript widgets to simplify navigation and data entry:

* treeview
  provides a dynamic tree navigation of hierarchical constructs
* datepicker
  simplifies entry of dates
* autocomplete
  provides in-place suggestions when entering references
* jit-rgraph
  used to visualize concept and label relations

### 5.4 Modularization
Strong use of modularization enables us to develop and maintain a full-featured core software whilst being able to extend it easily with new features or replace core logic. This chapter outlines some of the important modularization techniques we used.

#### 5.4.1 Rails Engines
Rails 2.3 introduced a very mighty new feature called "Rails Engines". By using engines one can hook up Rails applications into another. The whole iQvoc architecture is based on this technique. Rails 3 bumped the engine feature to a more advanced level and enabled complete "mountable apps".

There are two ways the iQvoc core system can be used:

* **Standalone**<br>
   The iQvoc source code can be cloned in order to setup a vocabulary instance.
* **As an engine**<br>
  If a vocabulary requires deeper customizations and/or extensions, 
  iQvoc can be mounted into a separate vocabulary application. 
  Every model, controller, view or route that the iQvoc core system provides is now available within the 
  standalone vocabulary application.

In order to be able to run iQvoc either as a standalone application as well as a mountable engine, we had to use a small hack:

    # lib/iqvoc.rb
    unless Iqvoc.const_defined?(:Application)
      require File.join(File.dirname(__FILE__), '../config/engine')
    end

This works since the constant `Iqvoc::Application` is only available when iQvoc is booted as a standalone Rails application.

### 5.5 Configuration
The core configuration is implemented with a standard Ruby module. Independent of the given iQvoc setup (standalone or engine, see 5.3.1) it is encouraged to leave the standard configuration module `lib/iqvoc.rb` as is. Default configuration options are implemented with standard module attributes and can be overwritten.

**Example**

    # config/initializers/iqvoc.rb
    require "iqvoc"
    Iqvoc::Concept.base_class_name = "Concept::MyNamespace::Base"

### 5.6 Dependency Management
Dependencies are managed with [Bundler].

[Bundler]: http://gembundler.com/

### 5.7 SCM
Software configuration management is done with [git]. The open source [code] is hosted on [github].

[git]: http://gitscm.org/
[github]: http://github.com/
[code]: http://github.com/innoq/iqvoc

### 5.8 Release
Every release gets its own git tag according to the project's versioning guidelines referenced in 5.8. Every release gets pushed to Rubygems as well so iQvoc can be installed via the standard Ruby package management system: `gem install iqvoc`.

### 5.9 Versioning
Whilst building iQvoc we made use of [Semantic Versioning][semver] in order to deliver a consistent and understandable versioning schema of the open source code.

[semver]: http://semver.org/ "Semantic Versioning"

## 6. Quality Assurance
iQvoc provides a test suite consisting of:

* Unit tests<br>
  Ensure business logic implemented in the model layer does what it is expected to do.
* Integration tests<br>
  We make use of integration tests in which the site gets browsed within a headless Webkit browser.
  This ensures full stack testing from the outside in by replaying important user workflows in an automated way.

The resolving of dependencies as well as the execution of the test suite and the migration of the database schema are part of a continuous integration process that runs on the open source distributed build platform [Travis CI].

[Travis CI]: http://www.travis-ci.org/innoq/iqvoc

## 7. Risks & Complexities

### 7.1 Configuration
Because of iQvoc being a generic framework it can suffer from the typical problems for this case

* Convention or configuration?
* How much configuration options are provided?

The flexible configuration is definitely one of the most complex things in the iQvoc core. Configurable model associations make class definition code rather complex and hard to read. Additionally, model references all over become rather implicit.

These things *could* be a potential risk for code maintainability.

### 7.2 Editing Workflow
iQvoc features a full fledged editing and publishing workflow for concepts based on roles and permissions. As described in chapter 5.2.1 we use [CanCan] to define permissions for roles. We chose a very pragmatic approach for roles: Each user can have one role, the role is stored hardcoded in the user record. The permissions are defined with a DSL that [CanCan] provides in a so called ability file.

* When viewing an individual concept or label, editors can choose to edit the
  respective entry by creating a new version - alternatively, new entries can
  be created via the user's dashboard
* Creating a new version creates a private revision and locks the entry,
  preventing simultaneous edits by other users
* After editing an entry, the editor can propose the changes for publication
* Proposed changes appear in publishers' dashboard, where they can be reviewed
  and publication can be approved
* Upon publication, the updated version replaces the public version

Creating versioning logic and state machines is not trivial and can lead to bugs. We tried to ensure the software contains as little amounts of bugs as possible in the integration of the editing workflow by extending the test suite covering these sections.