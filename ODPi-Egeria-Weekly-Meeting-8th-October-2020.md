# ODPi Egeria Weekly Meeting - 8th October 2020

## Attendees
* Mandy Chessell
* Chris Replogle
* Nigel Jones
* Ernie Ostic
* Lena Woolf
* Billy Bittles
* Graham Wallis
* David Radley

## Agenda
* Integration Daemon and Integration Services status
   * Waiting in pull request [#3707](https://github.com/odpi/egeria/pull/3707)
   * Plan to merge 9th or 10th October
      * Waiting on fixed to Lab Notebooks and regression test for Open Lineage.
   * What is delivered:
      * Integration Daemon OMAG Server (admin services, runtime services)
      * Integration Service (OMIS) implementations for
         * Database Integrator
         * Files Integrator
         * Catalog Integrator (Stub only)
         * Organization Integrator (Stub only)
      * Integration services defined the interface for their integration connector and the implementation of the abstract classes to plug it into the Integration Daemon
   * What is next ...
      * Fix to the event clients to use own consumer group identifier with Kafka (See [#3702](https://github.com/odpi/egeria/issues/3702))
      * Add support for Asset Manager OMAS
      * Fill out stub content in Catalog Integrator OMIS to support Asset MAnager OMAS API.
   * Initial priority ordering of supported open metadata types for Asset Manager OMAS/Catalog Integrator (will add iteratively)
      1. Asset (plus subtypes)
      1. Connection (plus Endpoint/ConnectorType and relationships between) and relationship to asset
      1. Software Server Capability
      1. SchemaElement (plus sub types) and relationship to asset
      1. Glossary, GlossaryCategory, GlossaryTerm, relationships between them plus term relationships and semantic assignment relationship.  (Open question as to whether Area 3 classifications are needed.)
      1. Lineage relationships
      1. Governance Classifications
      1. Policies and Rules
      1. Reference Data and Valid Values
      1. Annotations
      1. Collaboration
      * *What else*?
   * Plan for supported integration connectors 
      1. PostgreSQL and other open source relational DBs
      1. File system
      1. IBM Watson Knowledge Catalog
      1. Hive
      1. HDFS
      1. Atlas
      1. LFAI Amundsen
      1. SAS V9 Technologies
      * *What else*?
      
         
* AOB

## Notes