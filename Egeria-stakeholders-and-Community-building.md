# Egeria stakeholders and Community building

This is a planning/discussion document as part of a follow up from the Open Source Summit in Vancouver
(August 2018) where we discussed how to grow the community.

## Egeria Stakeholders

### Metadata repository vendors

Metadata repository vendors will integrate with Egeria through the OMRS.  Typically a vendor needs to implement the OMRS Repository Connector and OMRS Event Mapper Connector to map their native repository APIs and events to open metadata formats.  These connectors plug into the OMRS.  The vendor then choses an integration pattern to to host OMRS and their connectors.  They may need to implement some of the other OMRS connectors.

The information needed by a metadata repository vendor is as follows:

* OMRS concepts such as cohort, metadata collection id, cohort registry, connector framework (OCF)
* The open metadata types so they can build a mapping to the types in their repository.
* The way the types are represented in Entity, Relationship and Classification objects used by the connectors.
* Implementation notes for each type of connector.
* Integration pattern choices and how to implement them.
* Supporting the admin interface
* Running the compliance suite.

Current engagement with metadata repository vendors:
* IBM Information Governance Catalog
* IBM Watson Knownledge Catalog
* SAS


